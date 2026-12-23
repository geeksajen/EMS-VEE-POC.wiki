[🏠 Home](Home) › **02 · VEE 流程與架構**

# 02 · VEE 流程與架構

> **本章目標**：理解 VEE（Validation, Estimation, Editing）的標準流程與每個階段的責任；看懂本專案的資料庫 Schema；理解為什麼原始資料必須不可變，以及 `telemetry_effective`（Golden Record）分層設計的價值。
>
> **對應程式碼**：[`models.py`][src-models]、[`ledger.py`][src-ledger]、[`validation.py`][src-validation]、[`estimation.py`][src-estimation]、[`editing.py`][src-editing]、[`main.py`][src-main]、[`schema_postgres.sql`][src-pg]

---

## 1. VEE 是什麼？

VEE 源自電力公司的**電錶資料管理系統（MDM, Meter Data Management）**。因為電費帳單必須建立在「可信、完整、可追溯」的資料上，業界發展出一套三階段流程：

| 階段 | 回答的問題 | 輸入 | 輸出 | 本專案實作 |
|---|---|---|---|---|
| **V**alidation 驗證 | 這筆資料可信嗎？ | 原始讀值 | 每點的品質旗標 | `validation.py`：`evaluate()`、`run_validation()` |
| **E**stimation 推估 | 不可信或缺少的資料，最合理的替代值是多少？ | 未通過驗證的區段 | 推估值 + 推估方法 | `estimation.py`：`run_auto_estimation()` |
| **E**diting 編輯 | 人工判斷後，最終要採用哪個值？ | 覆核人員的決策 | 編輯後的值 + 理由 | `editing.py`：`apply_edit()` |

VEE 的關鍵不在於「把資料修好」，而在於**每一個被修改的數字，都能回答「原本是什麼、為什麼改、用什麼方法改、誰改的、什麼時候改的」**。

---

## 2. 本專案的 VEE 流程

```mermaid
flowchart TD
    RAW[("telemetry_raw")] --> DRS["derive_raw_series()<br/>攤到 15 分鐘網格<br/>kWh 暫存器 → 區間電量"]
    DRS --> EV["evaluate()<br/>純函式，回傳每點 quality_code"]
    EV --> Q{"quality_code = 0？"}
    Q -->|"是"| OK["RAW_VALID<br/>value = 原始值"]
    Q -->|"否"| BAD["FAILED_UNRESOLVED<br/>value = NULL"]
    OK --> EFF[("telemetry_effective<br/>version = 1")]
    BAD --> EFF

    EFF --> AUTO["run_auto_estimation()<br/>kWh 斷線：依電錶總量分攤<br/>短段：線性內插<br/>長段：同類日平均"]
    EFF --> HUMAN["覆核人員（前端）<br/>ACCEPT_RAW · ESTIMATE_LINEAR<br/>ESTIMATE_LIKE_DAY · ESTIMATE_ALLOCATE<br/>MANUAL_OVERRIDE"]
    HUMAN --> EDIT["apply_edit()"]

    AUTO --> LED["ledger.apply_change()"]
    EDIT --> LED
    LED -->|"UPDATE value / vee_status / quality_code<br/>version + 1"| EFF
    LED -->|"INSERT"| AUD[("telemetry_audit_log")]
```

幾個值得注意的設計決策：

| 決策 | 說明 | 程式碼位置 |
|---|---|---|
| 驗證是**純函式** | `evaluate(points, metric_type, rules)` 不碰資料庫，只回傳 `list[int]`，容易單元測試 | `validation.py` |
| 驗證是**增量且冪等**的 | 只為還沒有 effective 列的區間建立資料；重跑不會覆蓋人工編輯 | `_insert_new()` 的 `existing` 集合 |
| 驗證失敗 → `value = NULL` | 可疑值絕不冒充可用資料 | `value=None if code else p.value` |
| 推估與編輯共用同一個寫入點 | 兩者都呼叫 `ledger.apply_change()`，稽核行為一致 | `ledger.py` |
| 推估值仍留在異常佇列 | `ESTIMATED` 也是佇列狀態之一，等待人工確認 | `reporting.py` 的 `QUEUE_STATUSES` |

`run_validation()` 對每條序列呼叫 `_insert_new()`，可以清楚看到「增量」與「NULL 化」兩個設計：

```python
    frozen = frozen_months(db)
    existing = set(
        db.scalars(
            select(TelemetryEffective.time).where(
                TelemetryEffective.meter_id == meter_id,
                TelemetryEffective.metric_type == metric_type,
            )
        )
    )
    now = utcnow()
    rows = [
        dict(
            time=p.time,
            meter_id=meter_id,
            metric_type=metric_type,
            value=None if code else p.value,
            vee_status=(VeeStatus.FAILED_UNRESOLVED if code else VeeStatus.RAW_VALID).value,
            quality_code=int(code),
            version=1,
            updated_at=now,
        )
        for p, code in zip(points, codes)
        if p.time not in existing and not frozen.covers(p.time)
    ]
    if rows:
        db.execute(insert(TelemetryEffective), rows)
    return len(rows), sum(1 for r in rows if r["quality_code"])
```

`frozen` 是已送審或已月結的月份，這些月份不會新增區間（見 [07 · 月結鎖定](07-Reports-Closing-and-Billing)）。

> [!IMPORTANT]
> **已存在的區間什麼時候會重新判斷？** 「執行驗證」只處理新區間。另外有兩個時機會重新判斷既有區間：
> - **匯入資料**：`validate_imported_series()` 重新評估檔案涵蓋的序列，用來處理補傳（見 [06](06-Import-and-Backfill)）。
> - **修改電錶規則**：`revalidate()` 用新的門檻重新判斷該電錶（見 [08 · 各電錶的規則](08-Platform-and-Operations)）。
>
> 兩者都不會覆蓋人工決定，也不會改變已月結的月份。如果直接修改 `config.py` 的預設值，既有資料不會自動重新判斷。

---

## 3. `vee_status` 狀態機

生效表的每一列都處於四種狀態之一（`quality.py` 的 `VeeStatus`）：

| 狀態 | 意義 | `value` | 前端顏色 / 圖示 |
|---|---|---|---|
| `RAW_VALID` | 原始值通過驗證，或經人工核准 | 原始值 | 藍 ● |
| `ESTIMATED` | 由演算法推估（自動或人工指定方法） | 推估值 | 橘 ◆ |
| `EDITED` | 人工指定數值或乘上係數 | 編輯值 | 紫 ✎ |
| `FAILED_UNRESOLVED` | 驗證失敗，尚未處理 | **NULL** | 紅 ▲ |

狀態之間的轉換如下：

```mermaid
stateDiagram-v2
    direction LR
    [*] --> RAW_VALID : run_validation，quality_code 為 0
    [*] --> FAILED_UNRESOLVED : run_validation，有任一異常位元
    FAILED_UNRESOLVED --> ESTIMATED : 自動推估 或 ESTIMATE_LINEAR / LIKE_DAY
    FAILED_UNRESOLVED --> RAW_VALID : ACCEPT_RAW（需有原始值）
    FAILED_UNRESOLVED --> EDITED : MANUAL_OVERRIDE
    ESTIMATED --> RAW_VALID : ACCEPT_RAW
    ESTIMATED --> EDITED : MANUAL_OVERRIDE
    RAW_VALID --> EDITED : MANUAL_OVERRIDE（如 CT 倍率修正）
    RAW_VALID --> ESTIMATED : 人工 ESTIMATE_LINEAR / LIKE_DAY
    EDITED --> RAW_VALID : ACCEPT_RAW
    EDITED --> ESTIMATED : 人工 ESTIMATE_LINEAR / LIKE_DAY
    ESTIMATED --> RAW_VALID : 補傳或規則變更後，讀值通過驗證
    FAILED_UNRESOLVED --> RAW_VALID : 補傳或規則變更後，讀值通過驗證
    RAW_VALID --> FAILED_UNRESOLVED : 規則變更後，讀值變成可疑
    ESTIMATED --> FAILED_UNRESOLVED : 補傳改變斷線範圍，需重新分攤
```

圖中的 `ESTIMATE_LINEAR / LIKE_DAY` 也包含 kWh 斷線專用的 `ESTIMATE_ALLOCATE`。採用補傳資料（「補傳比對」）時，不論原本是什麼狀態，都會變成 `RAW_VALID`。

> [!NOTE]
> **人員無法把區間「撤銷成未處理」。** 只有系統會在兩種情況下重新開放：規則變更讓原本正常的讀值變成可疑，或補傳資料改變了斷線範圍，原本分攤的值不再正確。人工決定過的區間都不會被重新開放。系統沒有 Undo 功能；要回到某個舊值，必須再做一次編輯，而那次編輯同樣會留下稽核紀錄。

---

## 4. 後端模組架構

VEE 引擎集中在 `backend/app/vee/`，其他功能各自一個模組，都透過引擎讀寫資料：

```mermaid
flowchart TD
    MAIN["main.py<br/>FastAPI app + lifespan"] --> API["api.py<br/>覆核用的 REST 端點"]
    MAIN --> FEAT["healthcheck/ · conflicts.py · balance.py<br/>reports/ · billing/ · settings.py · setup.py"]
    MAIN --> AUTH["auth/<br/>登入與角色"]
    MAIN --> AUTO["automation/<br/>監看資料夾、寄信"]
    AUTO --> IMP["healthcheck/importer.py"]
    FEAT --> IMP
    IMP --> VAL["vee/validation.py"]
    API --> VAL
    API --> EST["vee/estimation.py"]
    API --> EDT["vee/editing.py"]
    API --> REP["vee/reporting.py"]
    EDT --> EST
    EST --> ALLOC["vee/allocation.py"]
    EDT --> ALLOC
    EST --> LED["vee/ledger.py"]
    EDT --> LED
    VAL --> LED
    LED --> FRZ["vee/freeze.py<br/>月結鎖定"]
    VAL --> RUL["vee/rules.py<br/>各電錶門檻"]
    EST --> RUL
    EST --> DAY["vee/day_types.py<br/>假日行事曆"]
    VAL --> SER["vee/series.py"]
    EST --> SER
```

- `editing.py` 會重用 `estimation.py` 的 `linear_values()`、`like_day_value()`、`estimate_quality()`，所以**人工套用推估與自動推估的計算結果完全一致**。
- `series.py` 是共用的「資料讀取 + 網格化」層；`ledger.py` 是共用的「寫入」層。
- 除了 `/api/health` 與登入相關端點，每個端點都需要登入；會寫入資料的端點另外檢查角色（見 [08](08-Platform-and-Operations)）。
- 每次啟動時，`main.py` 的 `lifespan()` 會先升級資料庫結構；首次啟動還會建立管理員帳號、產生模擬資料並驗證，讓前端一打開就有東西可以看：

```mermaid
sequenceDiagram
    participant U as uvicorn
    participant M as main.lifespan()
    participant DB as 資料庫
    participant S as seed_data.seed()
    participant V as run_validation()

    U->>M: 啟動
    M->>DB: migrate()：升級到目前的結構（含不可變 trigger）
    M->>DB: bootstrap_admin()：沒有帳號時建立 admin
    M->>DB: SELECT meters LIMIT 1
    alt 資料庫是空的
        M->>S: seed(db)
        S->>DB: INSERT meters、telemetry_raw
        M->>V: run_validation(db)
        V->>DB: INSERT telemetry_effective（4,032 列）
    end
    M->>M: Watcher().start()：開始監看匯入資料夾
    M-->>U: yield，開始接受請求
```

---

## 5. 資料庫 Schema

### 5.1 ER 圖

下圖是 VEE 核心的四張表，其他資料表列在 5.3。

```mermaid
erDiagram
    meters ||--o{ telemetry_raw : "回報原始讀值"
    meters ||--o{ telemetry_effective : "每 15 分鐘恰好一列"
    meters ||--o{ telemetry_audit_log : "變更紀錄"
    meters |o--o{ meters : "parent_meter_id 總表與分表"
    telemetry_effective ||--o{ telemetry_audit_log : "邏輯關聯 meter_id + metric_type + time"

    meters {
        string meter_id PK "例 MTR-MAIN-01"
        string name
        string site "預設 HQ"
        float max_rated_kw "額定容量；NULL = 未知，略過超限檢查"
        bool is_main_meter
        string parent_meter_id FK "自我參照：所屬總表"
        float ct_ratio "比流器倍率，例 800/5"
        datetime created_at
    }

    telemetry_raw {
        datetime time PK "UTC，區間終點"
        string meter_id PK,FK
        string metric_type PK "kWh_import 或 kW_demand"
        datetime ingested_at PK "重送 = 新的一列"
        float raw_value "可為 NULL；kWh 為累積暫存器"
    }

    telemetry_effective {
        datetime time PK "UTC，完整 15 分鐘網格"
        string meter_id PK,FK
        string metric_type PK
        float value "FAILED_UNRESOLVED 時為 NULL"
        string vee_status "四種狀態之一"
        int quality_code "位元遮罩"
        int version "每次變更 +1"
        datetime updated_at
    }

    telemetry_audit_log {
        bigint audit_id PK
        string meter_id FK
        string metric_type
        datetime target_time "被修改的區間"
        int version "修改後的版本號"
        string action_type "ESTIMATE_AUTO / MANUAL_EDIT / MANUAL_ACCEPT / BACKFILL / REVALIDATE"
        float old_value
        float new_value
        string old_status
        string new_status
        string reason_code
        text comment "至少 3 字"
        string actor_id "登入帳號或 system:vee-engine"
        string batch_id "同一次操作共用"
        datetime created_at
    }
```

### 5.2 逐表解說

| 表 | 性質 | 粒度（Grain） | 誰會寫入 | 關鍵設計 |
|---|---|---|---|---|
| `meters` | 主檔 | 一顆電錶一列 | `seed()`、匯入、「設定電錶」 | `max_rated_kw` 供驗證；`parent_meter_id` + `is_main_meter` 描述總分表階層，用於[總分錶平衡](07-Reports-Closing-and-Billing)、月報合計與電費試算 |
| `telemetry_raw` | **唯寫不可變** | 每次「收到」一列 | `seed()`、`import_readings()` | 主鍵含 `ingested_at`，重送不覆蓋；kWh 存原始暫存器讀值 |
| `telemetry_effective` | Golden Record，**遙測資料中唯一可變的表** | 每個 (電錶, 指標, 15 分鐘) 恰好一列 | 驗證與匯入時由 `_insert_new()` 建立；之後只有 `apply_change()` 能修改 | 包含沒收到資料的區間；kWh 存**區間電量**；`version` 遞增 |
| `telemetry_audit_log` | **唯寫不可變** | 每「點」每「次變更」一列 | 只有 `apply_change()` | `batch_id` 把一次操作的多個點串起來 |

**主鍵為什麼以 `time` 開頭？** 在 SQLAlchemy 模型中，`time` 是複合主鍵的第一個欄位，方便日後轉成以 `time` 分割的 TimescaleDB hypertable。`schema_postgres.sql` 示範了對應的 DDL：

```sql
SELECT create_hypertable('telemetry_raw', 'time', chunk_time_interval => INTERVAL '7 days');
ALTER TABLE telemetry_raw SET (timescaledb.compress, timescaledb.compress_segmentby = 'meter_id, metric_type');
SELECT add_compression_policy('telemetry_raw', INTERVAL '30 days');
```

**索引設計**呼應前端的查詢模式：

| 索引 | 欄位 | 服務的查詢 |
|---|---|---|
| `ix_raw_series_time` | `(meter_id, metric_type, time)` | `load_raw_latest()`：讀一條序列 |
| `ix_eff_series_time` | `(meter_id, metric_type, time)` | `/api/telemetry`：畫圖 |
| `ix_eff_status` | `(vee_status, meter_id)` | `/api/exceptions`：異常佇列 |
| `ix_audit_series_time` | `(meter_id, metric_type, target_time)` | 稽核抽屜「僅顯示選取區間」 |

> [!TIP]
> PostgreSQL 版把 `ix_eff_status` 寫成**部分索引**（partial index），只索引需要處理的列。因為 99% 的資料是 `RAW_VALID`，這能讓佇列查詢的索引非常小：
> ```sql
> CREATE INDEX ix_eff_status ON telemetry_effective (vee_status, meter_id, time DESC)
>     WHERE vee_status IN ('FAILED_UNRESOLVED', 'ESTIMATED');
> ```

> [!NOTE]
> `schema_postgres.sql` 是 TimescaleDB 版本的**設計參考**，只涵蓋核心與帳號相關的表，不會被程式執行，也沒有跟上所有後來新增的表與列舉值。實際使用 PostgreSQL 時，結構由 `migrations/` 的升級檔建立（見 [08](08-Platform-and-Operations)），目前不使用 hypertable。

### 5.3 其他資料表

| 表 | 用途 | 詳見 |
|---|---|---|
| `healthcheck_runs`、`healthcheck_sources` | 體檢結果，以及壓縮保存的上傳檔案 | [06](06-Import-and-Backfill) |
| `data_imports` | 每次匯入一列；沒有任何紀錄代表目前是模擬資料 | [06](06-Import-and-Backfill) |
| `backfill_conflicts` | 補傳資料與現有值不一致的區間，以及最後的決定 | [06](06-Import-and-Backfill) |
| `automation_settings`、`auto_import_files`、`alerts` | 自動匯入的設定、處理過的檔案與通知 | [06](06-Import-and-Backfill) |
| `month_closings` | 月結的每一次送審、核准與解鎖，含當時的月報 | [07](07-Reports-Closing-and-Billing) |
| `balance_notes` | 人員對總分錶不平衡的說明或新基準 | [07](07-Reports-Closing-and-Billing) |
| `billing_contracts` | 各總錶的台電契約 | [07](07-Reports-Closing-and-Billing) |
| `meter_rules`、`calendar_days` | 各電錶的門檻、假日行事曆 | [08](08-Platform-and-Operations) |
| `users`、`auth_sessions`、`security_log` | 帳號、登入狀態、唯寫不可變的安全紀錄 | [08](08-Platform-and-Operations) |
| `setup_skips` | 首次設定引導中略過的步驟 | [08](08-Platform-and-Operations) |

---

## 6. 為什麼需要「原始資料不可變」與 Golden Record 分層？

### 6.1 三層各司其職

| | `telemetry_raw` | `telemetry_effective` | `telemetry_audit_log` |
|---|---|---|---|
| 回答的問題 | 電錶**說了什麼**？ | 我們**相信什麼**？ | 我們**為什麼改變了想法**？ |
| 可變性 | 只能 INSERT | 只能經 `apply_change()` UPDATE | 只能 INSERT |
| kWh 的語意 | 累積暫存器讀數 | 區間電量 | 區間電量（舊值 / 新值） |
| 缺值 | 沒有那一列 | 有一列，`value = NULL` | — |
| 下游使用者 | 稽核、重新驗證 | 報表、計費、EnPI、碳盤查 | 稽核、查證、追溯 |

如果你熟悉資料工程的 **Medallion 架構**，可以把 `telemetry_raw` 對應到 Bronze（原樣保存）、`telemetry_effective` 對應到 Silver / Gold（清洗後可直接使用），而 `telemetry_audit_log` 則是把 Silver 每一次變動都記下來的「變更日誌」。

### 6.2 不可變的好處

1. **可重現性**：規則改了、補傳到了，隨時可以從原始資料重新判斷，得到可比較的結果。`revalidate()` 就是這樣運作的。
2. **法律與稽核證據**：原始讀值是「電錶當時說了什麼」的唯一證據。一旦被改過，就無法證明報表數字的來源。
3. **關注點分離**：「收資料」和「判斷資料」是兩件事。收集端只管忠實記錄，判斷交給 VEE。
4. **支援延遲與重送**：重送只是多一列，`load_raw_latest()` 決定誰生效，不需要 UPDATE。

### 6.3 在資料庫層強制不可變

只靠程式碼「約定不去改」是不夠的。`models.py` 為三張表（`telemetry_raw`、`telemetry_audit_log`、`security_log`）建立 trigger，擋下任何 UPDATE / DELETE。**SQLite** 版：

```python
def _sqlite_triggers(table: str) -> list[DDL]:
    return [
        DDL(
            f"CREATE TRIGGER IF NOT EXISTS trg_{table}_no_update BEFORE UPDATE ON {table} "
            f"BEGIN SELECT RAISE(ABORT, '{table} is append-only: UPDATE not allowed'); END;"
        ),
        DDL(
            f"CREATE TRIGGER IF NOT EXISTS trg_{table}_no_delete BEFORE DELETE ON {table} "
            f"BEGIN SELECT RAISE(ABORT, '{table} is append-only: DELETE not allowed'); END;"
        ),
    ]
```

**PostgreSQL** 版另外擋下 `TRUNCATE`：

```python
        DDL(
            f"CREATE TRIGGER trg_{table}_immutable BEFORE UPDATE OR DELETE OR TRUNCATE ON {table} "
            "FOR EACH STATEMENT EXECUTE FUNCTION forbid_mutation()"
        ),
```

如果改用權限較小的獨立資料庫帳號，可以再加上 `schema_postgres.sql` 示範的 `REVOKE UPDATE, DELETE`，形成雙重防護。目前的 Docker 部署沒有設定這一層。

`tests/test_vee.py` 的 `test_08_raw_and_audit_are_immutable` 會實際嘗試 `DELETE` / `UPDATE` 這兩張表，並確認資料庫拋出錯誤。

> [!WARNING]
> **重置資料（`POST /api/admin/reset`）是用 `drop_all()` + `create_all()` 整張表重建**，不是 DELETE，所以不受 trigger 阻擋。因此這個端點只有管理員能用；目前是匯入的資料時，還必須帶 `force=true`；每次重置都會寫入不會被清除的 `security_log`。第一次匯入真實資料取代模擬資料時，也是用同樣的方式重建。

### 6.4 唯一寫入路徑：`ledger.apply_change()`

生效表是唯一可變的表，所以「誰能改、怎麼改」必須收斂到一個地方。`ledger.py` 開宗明義：

```python
"""The single write path for telemetry_effective.

Every mutation of the golden record goes through `apply_change`, which bumps
the row version and appends exactly one telemetry_audit_log row in the same
transaction. Nothing else in the code base updates telemetry_effective.
"""
```

核心邏輯只有三步：**判斷是否為 no-op → 更新並遞增版本 → 寫一列稽核**。

```python
    if new_value is not None:
        new_value = round(new_value, 4)
    same_value = (
        (row.value is None and new_value is None)
        or (row.value is not None and new_value is not None and abs(row.value - new_value) < VALUE_EPS)
    )
    if same_value and row.vee_status == new_status.value and row.quality_code == quality_code:
        return None

    old_value, old_status = row.value, row.vee_status
    row.value = new_value
    row.vee_status = new_status.value
    row.quality_code = int(quality_code)
    row.version += 1
    row.updated_at = now

    audit = TelemetryAuditLog(
        meter_id=row.meter_id,
        metric_type=row.metric_type,
        target_time=row.time,
        version=row.version,
        action_type=action.value,
        old_value=old_value,
        new_value=new_value,
        old_status=old_status,
        new_status=new_status.value,
        ...
    )
    db.add(audit)
    return audit
```

> [!IMPORTANT]
> **單一寫入路徑帶來的長期好處**：後來加入的補傳、規則變更重新驗證、依總量分攤，都直接沿用 `apply_change()`，稽核行為自動一致。月結鎖定則更進一步：`vee/freeze.py` 掛在 SQLAlchemy 的 `before_flush` 事件上，任何對 `telemetry_effective` 的寫入（包含新增）碰到已鎖定的月份都會被拒絕，見 [07 · 月結鎖定](07-Reports-Closing-and-Billing)。

---

## 7. API 與 VEE 階段對照

| VEE 階段 | Method | Path | 後端函式 |
|---|---|---|---|
| Validation | POST | `/api/vee/validate` | `run_validation()` |
| Estimation | POST | `/api/vee/estimate` | `run_auto_estimation()` |
| Editing | POST | `/api/edits` | `apply_edit()` |
| 讀取：序列對照 | GET | `/api/telemetry` | `derive_raw_series()` + 查詢 `telemetry_effective` |
| 讀取：異常佇列 | GET | `/api/exceptions` | `build_events()` |
| 讀取：KPI | GET | `/api/kpi` | `compute_kpi()` |
| 讀取：稽核 | GET | `/api/audit` | 查詢 `telemetry_audit_log` |
| 規則與代碼 | GET | `/api/meta` | 回傳 `VeeStatus`、`REASON_CODES`、`Quality` 旗標、`config.py` 預設規則參數 |

其他功能的端點：

| 功能 | 路徑 | 模組 |
|---|---|---|
| 資料體檢、欄位對應、匯入 | `/api/healthcheck/…` | `healthcheck/` |
| 補傳比對 | `/api/conflicts` | `conflicts.py` |
| 自動匯入與通知 | `/api/automation` | `automation/` |
| 總分錶平衡 | `/api/balance` | `balance.py`、`vee/balance.py` |
| 月報與匯出 | `/api/reports/…`、`/api/export/telemetry.csv` | `reports/` |
| 月結 | `/api/closings` | `reports/closing.py` |
| 台電契約 | `/api/contracts` | `billing/` |
| 規則、行事曆 | `/api/rules`、`/api/calendar` | `settings.py` |
| 設定引導、電錶主檔 | `/api/setup`、`/api/meters` | `setup.py` |
| 登入、使用者、安全紀錄 | `/api/auth/…`、`/api/users`、`/api/security-log` | `auth/` |

完整清單可在後端啟動後開啟 `/docs`。

`/api/telemetry` 每一點同時回傳 `raw_value`、`raw_register`、`value`、`vee_status`、`flags`、`version`，讓前端可以把「原始」與「生效」疊在同一張圖上比較。

---

## 📌 重點回顧

1. **VEE = 驗證、推估、編輯**，核心價值是讓每個被修改的數字都可追溯。
2. **驗證是純函式、增量、冪等**；失敗的區間 `value = NULL`，絕不讓可疑值混入 Golden Record。
3. **四種狀態**：`RAW_VALID`、`ESTIMATED`、`EDITED`、`FAILED_UNRESOLVED`；人員無法把處理過的點退回未處理。
4. **三層分工**：raw（說了什麼）→ effective（相信什麼）→ audit（為什麼改變想法）。raw、audit 與 `security_log` 在資料庫層以 trigger 強制唯寫。
5. **唯一寫入路徑 `apply_change()`**：版本遞增 + 稽核在同一個交易中完成，也是日後擴充治理功能的單一切入點。

### 🧠 自我檢測

<details>
<summary>Q1：如果直接在 <code>telemetry_raw</code> 上把錯誤值 UPDATE 成正確值，會失去什麼？</summary>

會失去「電錶當時實際回報了什麼」的證據，無法重新驗證、無法向稽核人員證明數字來源，也無法分析錯誤的成因（例如 CT 倍率錯誤持續了多久）。本專案的 trigger 會直接擋下這個操作。
</details>

<details>
<summary>Q2：為什麼驗證失敗的區間要把 <code>value</code> 設成 NULL，而不是保留原始值、只標記狀態？</summary>

因為下游報表常常只看 `value`。若保留可疑值，任何忘記過濾 `vee_status` 的查詢都會把錯誤數字算進去（例如把 −483,709 kWh 加進月用電量）。NULL 讓錯誤「無法被默默使用」；原始值仍可從 `telemetry_raw` 取得。
</details>

<details>
<summary>Q3：<code>telemetry_audit_log</code> 為什麼不用外鍵指向 <code>telemetry_effective</code>？</summary>

稽核表是唯寫的歷史紀錄，它記錄的是「某時某刻某個區間被改了」。用 `(meter_id, metric_type, target_time)` 做邏輯關聯即可；不加外鍵也讓稽核表能獨立分割（PostgreSQL 版以 `created_at` 做 hypertable 分割）。
</details>

---

**⬅ 上一章** [01 · EMS 資料清洗基礎](01-EMS-Data-Cleaning-Basics) ｜ [🏠 Home](Home) ｜ **下一章 ➡** [03 · 異常型態與偵測](03-Anomaly-Patterns-and-Detection)

[src-models]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/models.py
[src-ledger]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/vee/ledger.py
[src-validation]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/vee/validation.py
[src-estimation]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/vee/estimation.py
[src-editing]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/vee/editing.py
[src-main]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/main.py
[src-pg]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/schema_postgres.sql
