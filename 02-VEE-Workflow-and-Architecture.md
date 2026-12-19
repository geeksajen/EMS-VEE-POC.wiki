[🏠 Home](Home.md) › **02 · VEE 流程與架構**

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

    EFF --> AUTO["run_auto_estimation()<br/>短段：線性內插<br/>長段：同類日平均"]
    EFF --> HUMAN["覆核人員（前端）<br/>ACCEPT_RAW · ESTIMATE_LINEAR<br/>ESTIMATE_LIKE_DAY · MANUAL_OVERRIDE"]
    HUMAN --> EDIT["apply_edit()"]

    AUTO --> LED["ledger.apply_change()"]
    EDIT --> LED
    LED -->|"UPDATE value / vee_status / quality_code<br/>version + 1"| EFF
    LED -->|"INSERT"| AUD[("telemetry_audit_log")]
```

幾個值得注意的設計決策：

| 決策 | 說明 | 程式碼位置 |
|---|---|---|
| 驗證是**純函式** | `evaluate(points, metric_type, rated_kw)` 不碰資料庫，只回傳 `list[int]`，容易單元測試 | `validation.py` |
| 驗證是**增量且冪等**的 | 只為還沒有 effective 列的區間建立資料；重跑不會覆蓋人工編輯 | `run_validation()` 的 `existing` 集合 |
| 驗證失敗 → `value = NULL` | 可疑值絕不冒充可用資料 | `value=None if bad else p.value` |
| 推估與編輯共用同一個寫入點 | 兩者都呼叫 `ledger.apply_change()`，稽核行為一致 | `ledger.py` |
| 推估值仍留在異常佇列 | `ESTIMATED` 也是佇列狀態之一，等待人工確認 | `reporting.py` 的 `QUEUE_STATUSES` |

`run_validation()` 的核心片段，可以清楚看到「增量」與「NULL 化」兩個設計：

```python
        existing = set(
            db.scalars(
                select(TelemetryEffective.time).where(
                    TelemetryEffective.meter_id == meter_id,
                    TelemetryEffective.metric_type == metric_type,
                )
            )
        )
        for p, code in zip(points, codes):
            if p.time in existing:
                continue
            bad = code != 0
            db.add(
                TelemetryEffective(
                    time=p.time,
                    meter_id=meter_id,
                    metric_type=metric_type,
                    value=None if bad else p.value,
                    vee_status=(VeeStatus.FAILED_UNRESOLVED if bad else VeeStatus.RAW_VALID).value,
                    quality_code=int(code),
                    version=1,
                    updated_at=now,
                )
            )
```

> [!WARNING]
> **增量驗證的代價**：因為已存在的區間會被跳過，修改 `config.py` 的規則門檻後，新規則**不會**套用到既有資料，必須先重置（`POST /api/admin/reset` 或 `python seed_data.py`）。README 的「POC 的已知簡化」也列出了這點。正式系統通常會記錄「規則版本」，並提供針對指定期間重新驗證的機制。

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
```

> [!NOTE]
> **沒有任何一條路徑能回到 `FAILED_UNRESOLVED`。** 一旦處理過，就只能「改成別的處理方式」，不能「撤銷成未處理」。這讓 KPI 的「待處理異常」只會減少（除非有新資料進來），但也代表 POC 沒有 Undo 功能；要回到某個舊值，必須再做一次編輯，而那次編輯同樣會留下稽核紀錄。

---

## 4. 後端模組架構

```mermaid
flowchart TD
    MAIN["main.py<br/>FastAPI app + lifespan"] --> API["api.py<br/>REST router /api"]
    API --> VAL["vee/validation.py"]
    API --> EST["vee/estimation.py"]
    API --> EDT["vee/editing.py"]
    API --> REP["vee/reporting.py"]
    EDT --> EST
    VAL --> SER["vee/series.py"]
    EST --> SER
    EDT --> SER
    EST --> LED["vee/ledger.py"]
    EDT --> LED
    SER --> MOD["models.py"]
    LED --> MOD
    REP --> MOD
    VAL --> CFG["config.py"]
    EST --> CFG
    VAL --> QLT["quality.py"]
    EST --> QLT
    EDT --> QLT
    REP --> QLT
    API --> SCH["schemas.py"]
```

- `editing.py` 會重用 `estimation.py` 的 `linear_values()`、`like_day_value()`、`estimate_quality()`，所以**人工套用推估與自動推估的計算結果完全一致**。
- `series.py` 是共用的「資料讀取 + 網格化」層；`ledger.py` 是共用的「寫入」層。
- 首次啟動時，`main.py` 的 `lifespan()` 會自動產生資料並驗證，讓前端一打開就有東西可以看：

```mermaid
sequenceDiagram
    participant U as uvicorn
    participant M as main.lifespan()
    participant DB as SQLite
    participant S as seed_data.seed()
    participant V as run_validation()

    U->>M: 啟動
    M->>DB: Base.metadata.create_all()（含不可變 trigger）
    M->>DB: SELECT meters LIMIT 1
    alt 資料庫是空的
        M->>S: seed(db)
        S->>DB: INSERT meters、telemetry_raw
        M->>V: run_validation(db)
        V->>DB: INSERT telemetry_effective（4,032 列）
    end
    M-->>U: yield，開始接受請求
```

---

## 5. 資料庫 Schema

### 5.1 ER 圖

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
        float max_rated_kw "額定容量，超限檢查依據"
        bool is_main_meter
        string parent_meter_id FK "自我參照：所屬總表"
        float ct_ratio "比流器倍率，例 800/5"
        datetime created_at
    }

    telemetry_raw {
        datetime time PK "UTC，區間起點"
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
        string action_type "ESTIMATE_AUTO / MANUAL_EDIT / MANUAL_ACCEPT"
        float old_value
        float new_value
        string old_status
        string new_status
        string reason_code
        text comment "至少 3 字"
        string actor_id "人員或 system:vee-engine"
        string batch_id "同一次操作共用"
        datetime created_at
    }
```

### 5.2 逐表解說

| 表 | 性質 | 粒度（Grain） | 誰會寫入 | 關鍵設計 |
|---|---|---|---|---|
| `meters` | 主檔 | 一顆電錶一列 | `seed()` | `max_rated_kw` 供驗證；`parent_meter_id` + `is_main_meter` 描述總分表階層（目前尚未用於驗證，見 [05 · Sum Check](05-UI-Design-and-Next-Steps.md)） |
| `telemetry_raw` | **唯寫不可變** | 每次「收到」一列 | `seed()`（正式系統為收集端） | 主鍵含 `ingested_at`，重送不覆蓋；kWh 存原始暫存器讀值 |
| `telemetry_effective` | Golden Record，**唯一可變的表** | 每個 (電錶, 指標, 15 分鐘) 恰好一列 | `run_validation()` 建立；之後只有 `apply_change()` 能修改 | 包含沒收到資料的區間；kWh 存**區間電量**；`version` 遞增 |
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

1. **可重現性**：規則改了、Bug 修了，隨時可以從原始資料重新跑一次 VEE，得到可比較的結果。
2. **法律與稽核證據**：原始讀值是「電錶當時說了什麼」的唯一證據。一旦被改過，就無法證明報表數字的來源。
3. **關注點分離**：「收資料」和「判斷資料」是兩件事。收集端只管忠實記錄，判斷交給 VEE。
4. **支援延遲與重送**：重送只是多一列，`load_raw_latest()` 決定誰生效，不需要 UPDATE。

### 6.3 在資料庫層強制不可變

只靠程式碼「約定不去改」是不夠的。本專案在 **SQLite** 用 trigger 強制擋下任何 UPDATE / DELETE（`models.py`）：

```python
def _immutable_triggers(table: str) -> list[DDL]:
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


for _model in (TelemetryRaw, TelemetryAuditLog):
    for _ddl in _immutable_triggers(_model.__tablename__):
        event.listen(_model.__table__, "after_create", _ddl.execute_if(dialect="sqlite"))
```

**PostgreSQL** 版則是 trigger + 權限雙重防護（`schema_postgres.sql`）：

```sql
CREATE OR REPLACE FUNCTION forbid_mutation() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
    RAISE EXCEPTION '% is append-only: % not allowed', TG_TABLE_NAME, TG_OP;
END $$;
CREATE TRIGGER trg_raw_immutable   BEFORE UPDATE OR DELETE ON telemetry_raw
    FOR EACH ROW EXECUTE FUNCTION forbid_mutation();
CREATE TRIGGER trg_audit_immutable BEFORE UPDATE OR DELETE ON telemetry_audit_log
    FOR EACH ROW EXECUTE FUNCTION forbid_mutation();
REVOKE UPDATE, DELETE ON telemetry_raw, telemetry_audit_log FROM ems_app;
```

`tests/test_vee.py` 的 `test_08_raw_and_audit_are_immutable` 會實際嘗試 `DELETE` / `UPDATE` 這兩張表，並確認資料庫拋出錯誤。

> [!WARNING]
> **重置資料（`POST /api/admin/reset`）是用 `drop_all()` + `create_all()` 整張表重建**，不是 DELETE，所以不受 trigger 阻擋。這在 POC 很方便，但正式環境必須移除或嚴格控管這個端點。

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
> **單一寫入路徑帶來的長期好處**：未來要加「關帳鎖定」「四眼原則審核」「變更通知」時，只要改 `apply_change()` 一個函式，所有推估與編輯就自動遵守。這是 [05 · Period Lock](05-UI-Design-and-Next-Steps.md) 能低成本實作的前提。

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
| 規則與代碼 | GET | `/api/meta` | 回傳 `VeeStatus`、`REASON_CODES`、`Quality` 旗標、`config.py` 規則參數 |

`/api/telemetry` 每一點同時回傳 `raw_value`、`raw_register`、`value`、`vee_status`、`flags`、`version`，讓前端可以把「原始」與「生效」疊在同一張圖上比較。

---

## 📌 重點回顧

1. **VEE = 驗證、推估、編輯**，核心價值是讓每個被修改的數字都可追溯。
2. **驗證是純函式、增量、冪等**；失敗的區間 `value = NULL`，絕不讓可疑值混入 Golden Record。
3. **四種狀態**：`RAW_VALID`、`ESTIMATED`、`EDITED`、`FAILED_UNRESOLVED`；處理過的點無法退回未處理。
4. **三層分工**：raw（說了什麼）→ effective（相信什麼）→ audit（為什麼改變想法）。raw 與 audit 在資料庫層以 trigger 強制唯寫。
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

**⬅ 上一章** [01 · EMS 資料清洗基礎](01-EMS-Data-Cleaning-Basics.md) ｜ [🏠 Home](Home.md) ｜ **下一章 ➡** [03 · 異常型態與偵測](03-Anomaly-Patterns-and-Detection.md)

[src-models]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/models.py
[src-ledger]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/vee/ledger.py
[src-validation]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/vee/validation.py
[src-estimation]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/vee/estimation.py
[src-editing]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/vee/editing.py
[src-main]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/main.py
[src-pg]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/schema_postgres.sql
