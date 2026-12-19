[🏠 Home](Home.md) › **04 · 推估與稽核軌跡**

# 04 · 推估與稽核軌跡

> **本章目標**：理解線性內插與同類日平均的原理、適用場景與本專案的實作；認識推估時最容易忽略的「能量守恆」問題；看懂人工編輯如何寫入 `telemetry_audit_log`，以及這套稽核軌跡在 ISO 50001 與碳盤查中的價值。
>
> **對應程式碼**：[`estimation.py`][src-estimation]、[`editing.py`][src-editing]、[`ledger.py`][src-ledger]、[`schemas.py`][src-schemas]、[`quality.py`][src-quality]、[`tests/test_vee.py`][src-test]

---

## 1. 自動推估的決策流程

`run_auto_estimation()` 對每條序列找出所有連續的 `FAILED_UNRESOLVED` 區段（`find_runs()`），再依區段長度與可用資料選擇方法：

```mermaid
flowchart TD
    A["run_auto_estimation()"] --> B["find_runs()<br/>找出連續 FAILED_UNRESOLVED 區段"]
    B --> C{"長度 ≤ MAX_LINEAR_INTERVALS（4 筆 = 1 小時）？"}
    C -->|"是"| D{"find_anchors()<br/>前後都有可用值？"}
    D -->|"是"| L["linear_values()<br/>整段線性內插"]
    D -->|"否"| P["逐點 like_day_value()"]
    C -->|"否"| P
    P --> Q{"這一點有同類日參考值？"}
    Q -->|"是"| LD["同類日平均"]
    Q -->|"否"| R{"整段有線性錨點？"}
    R -->|"是"| L2["退回線性內插"]
    R -->|"否"| S["skipped_points + 1<br/>維持 FAILED_UNRESOLVED"]
    L --> W["ledger.apply_change()<br/>ESTIMATED · version + 1 · 寫稽核"]
    LD --> W
    L2 --> W
```

對應的程式碼：

```python
        for i0, i1 in find_runs(rows):
            stats["runs"] += 1
            batch = str(uuid.uuid4())
            length = i1 - i0 + 1
            lin = linear_values(rows, i0, i1) if length <= MAX_LINEAR_INTERVALS else None
            if lin is not None:
                values, note = lin
                for k, v in values.items():
                    apply_change(
                        db, rows[k],
                        new_value=v, new_status=VeeStatus.ESTIMATED,
                        quality_code=estimate_quality(rows[k].quality_code, Quality.EST_LINEAR),
                        action=AuditAction.ESTIMATE_AUTO, reason_code="AUTO_LINEAR",
                        comment=f"自動線性內插（連續 {length} 筆）；{note}",
                        actor_id=SYSTEM_ACTOR, batch_id=batch, now=now,
                    )
                    stats["linear_points"] += 1
                continue
            # Long run (or no anchors): like-day per point, linear as fallback
            fallback = linear_values(rows, i0, i1)
            for k in range(i0, i1 + 1):
                ld = like_day_value(by_time, rows[k].time)
                ...
```

本專案 7 個異常事件的實際推估結果：

| 事件 | 長度 | 方法 | 理由 |
|---|---|---|---|
| A · HVAC kWh 換表 | 1 | 線性內插 | ≤ 4 且有錨點 |
| D · HVAC kW 超額定 | 4 | 線性內插 | ≤ 4 且有錨點 |
| E · 照明 kW 斷線 | 2 | 線性內插 | ≤ 4 且有錨點 |
| E · 照明 kWh 斷線 | 3 | 線性內插 | ≤ 4 且有錨點 |
| B · 總表 kW 斷線 | 9 | 同類日平均 | > 4 |
| B · 總表 kWh 斷線 | 9 | 同類日平均 | > 4 |
| C · 照明 kW 凍結 | 24 | 同類日平均 | > 4 |

合計 `{'runs': 7, 'linear_points': 10, 'like_day_points': 42, 'skipped_points': 0}`。

---

## 2. 線性內插（Linear Interpolation）

### 2.1 原理

用缺口**前一個**與**後一個**可用值當錨點，依時間比例畫一條直線：

$$
v(t) = v_a + (v_b - v_a) \times \frac{t - t_a}{t_b - t_a}
$$

### 2.2 本專案實作

先用 `find_anchors()` 找出區段外最近的可用點，再由 `linear_values()` 計算：

```python
def find_anchors(rows: list[TelemetryEffective], i0: int, i1: int) -> tuple[int, int] | None:
    """Nearest usable rows strictly outside [i0, i1]."""
    a = next((k for k in range(i0 - 1, -1, -1) if _usable(rows[k])), None)
    b = next((k for k in range(i1 + 1, len(rows)) if _usable(rows[k])), None)
    if a is None or b is None:
        return None
    return a, b


def linear_values(rows: list[TelemetryEffective], i0: int, i1: int) -> tuple[dict[int, float], str] | None:
    anchors = find_anchors(rows, i0, i1)
    if anchors is None:
        return None
    a, b = anchors
    ra, rb = rows[a], rows[b]
    span = (rb.time - ra.time).total_seconds()
    out = {}
    for k in range(i0, i1 + 1):
        frac = (rows[k].time - ra.time).total_seconds() / span
        out[k] = ra.value + (rb.value - ra.value) * frac
    note = f"錨點 {ra.time:%m-%d %H:%MZ}={ra.value:.3f} → {rb.time:%m-%d %H:%MZ}={rb.value:.3f}"
    return out, note
```

注意 `frac` 是用**實際時間差**計算，而不是陣列索引差。即使錨點之間還隔著其他未解決的點，比例仍然正確。

### 2.3 實際案例：HVAC 超額定（事件 D）

| 時間（UTC） | 原始 kW | 線性內插結果 | 參考：kWh × 4 |
|---|---|---|---|
| 05:45（錨點 a） | 209.389 | — | 209.4 |
| 06:00 | 305.2 | **207.0186** | 214.0 |
| 06:15 | 338.7 | **204.6482** | 209.1 |
| 06:30 | 322.4 | **202.2778** | 204.5 |
| 06:45 | 296.1 | **199.9074** | 194.9 |
| 07:00（錨點 b） | 197.537 | — | 197.5 |

稽核紀錄的 comment 會寫下錨點：`自動線性內插（連續 4 筆）；錨點 12-16 05:45Z=209.389 → 12-16 07:00Z=197.537`。內插結果與 kWh 隱含的平均功率非常接近，說明在**短缺口、平緩變化**的情況下，線性內插是又簡單又準的方法。

> [!WARNING]
> **線性內插會把峰谷「拉直」。** 如果缺口剛好落在午間尖峰，內插值會低估真實負載；缺口越長，誤差越大。這就是本專案把線性內插限制在 4 筆（1 小時）以內的原因。

---

## 3. 同類日平均（Like-Day Average）

### 3.1 原理

建築物的用電有很強的**週期性**：平日早上 8 點開始爬升、下午 2 點空調最高、晚上下降；假日則平緩得多。所以「缺口那段時間應該是多少」，最好的參考是**其他相同類型日子的相同時段**。

### 3.2 本專案實作

```python
LIKE_DAY_SOURCE_STATUSES = {VeeStatus.RAW_VALID.value, VeeStatus.EDITED.value}

def like_day_value(by_time: dict[datetime, TelemetryEffective], t: datetime) -> LikeDayResult | None:
    weekend = is_weekend(t)
    same, other = [], []
    for k in range(1, 29):
        for sign in (-1, 1):
            t2 = t + sign * timedelta(days=k)
            r = by_time.get(t2)
            if r is None or r.vee_status not in LIKE_DAY_SOURCE_STATUSES or r.value is None:
                continue
            (same if is_weekend(t2) == weekend else other).append((k, t2, r.value))
    pool = same or other
    if not pool:
        return None
    pool.sort(key=lambda x: x[0])
    picked = pool[:LIKE_DAY_MAX_DAYS]
    return LikeDayResult(
        value=sum(v for _, _, v in picked) / len(picked),
        dates=[str(local_date(t2)) for _, t2, _ in picked],
    )
```

演算法拆解：

| 步驟 | 程式碼 | 說明 |
|---|---|---|
| 1. 判斷日型 | `is_weekend(t)` | 以**當地時間**判斷平日 / 假日 |
| 2. 前後搜尋 | `range(1, 29)` × `sign in (-1, 1)` | 往前、往後各最多 28 天，同一時刻（UTC 相差整數天 = 當地同一時刻） |
| 3. 篩選可信值 | `LIKE_DAY_SOURCE_STATUSES` | **只取 `RAW_VALID` / `EDITED`**，不拿推估值當參考 |
| 4. 分組 | `same` / `other` | 同日型優先，沒有才用不同日型 |
| 5. 取最近 N 天 | `pool.sort(...)`、`[:LIKE_DAY_MAX_DAYS]` | 依距離排序，最多 5 天 |
| 6. 平均 | `sum(...) / len(picked)` | 簡單算術平均 |

**實際案例**：Mock 視窗是當地 12/12（六）到 12/18（五）。

| 事件 | 目標日 | 實際採用的參考日 | 說明 |
|---|---|---|---|
| B · 總表斷線 | 12/15（二） | 12/14、12/16、12/17、12/18 | 只有 4 個平日可用（少於上限 5） |
| C · 照明凍結 | 12/14（一） | 12/15、12/16、12/17、12/18 | 參考日全部在**未來** |

> [!IMPORTANT]
> **為什麼不拿推估值當參考？** 若允許用推估值再去推估，誤差會一層一層累積，而且稽核時無法說明「這個數字到底根據哪些真實量測」。`LIKE_DAY_SOURCE_STATUSES` 刻意排除 `ESTIMATED`。
>
> 但請注意：線性內插的錨點使用 `USABLE_STATUSES`（`RAW_VALID` / `EDITED` / `ESTIMATED`），**允許**錨在推估值上。兩種方法的參考來源規則並不相同。

> [!WARNING]
> **同類日平均的常見陷阱**
> - **使用未來資料**：本專案往前、往後都會搜尋。批次重算時沒問題，但在即時系統中，「未來」的資料還不存在，結果會隨時間改變。
> - **國定假日**：沒有假日行事曆時，週三的國定假日會被當成平日，拿一般平日的上班負載去推估（README 已列為已知簡化）。
> - **天氣敏感負載**：空調用電和氣溫高度相關，熱浪當天用涼爽日的平均去推估會嚴重低估。
> - **參考日本身有異常**：例如某參考日剛好停電半天。取中位數或排除離群值會更穩健。

### 3.3 兩種方法比較

| 面向 | 線性內插 | 同類日平均 |
|---|---|---|
| **原理** | 缺口前後兩點畫直線 | 其他同類型日、同時段的平均 |
| **需要的資料** | 缺口前後各一個可用點 | 其他日子同時段的可信值 |
| **優點** | 簡單、只依賴局部資料、短缺口很準 | 能重現日負載型態（爬升、尖峰） |
| **缺點** | 無法重現缺口內的峰谷 | 受天氣、假日、特殊事件影響；需要歷史資料 |
| **適用場景** | 短缺口（≤ 1 小時）、變化平緩 | 長缺口、具週期性的負載 |
| **本專案觸發條件** | 連續 ≤ 4 筆且有前後錨點 | 超過 4 筆，或缺少錨點 |
| **參考值狀態** | `RAW_VALID` / `EDITED` / `ESTIMATED` | 只有 `RAW_VALID` / `EDITED` |
| **quality 位元** | `EST_LINEAR`（`0x0100`） | `EST_LIKE_DAY`（`0x0200`） |
| **自動推估 reason_code** | `AUTO_LINEAR` | `AUTO_LIKE_DAY` |
| **本專案筆數** | 10 | 42 |

業界還有其他常見方法，本專案尚未實作：

| 方法 | 概念 | 適用 |
|---|---|---|
| 比例調整同類日 | 同類日曲線 × (缺口前後實際值 / 同類日同時段值) | 負載水準和參考日不同時 |
| 天氣正規化迴歸 | 以氣溫（CDD / HDD）為自變數的迴歸模型 | 空調等天氣敏感負載 |
| 能量守恆分攤 | 用暫存器差分校正推估總量（見下一節） | 有可信累積讀值的 kWh |
| 機器學習 | 梯度提升樹、序列模型 | 資料量大；但可解釋性較差，稽核時較難說明 |

---

## 4. 推估的能量守恆陷阱

這是 kWh 推估最容易被忽略、但在計費與碳盤查上影響最大的問題。

回顧總表斷線（事件 B）：恢復後第一筆 kWh 差分是 **756.876 kWh**，這是**真實量測到**的 9 個區間總用電量（8 個缺值區間 + 恢復當下的區間）。自動推估用同類日平均逐點估算這 9 個區間，結果：

| 項目 | kWh |
|---|---|
| 暫存器差分（真實總量） | **756.876** |
| 9 個區間的同類日推估值總和 | **743.300** |
| 差異 | **−13.576（−1.79%）** |

```mermaid
flowchart LR
    R["暫存器讀值<br/>斷線前 → 恢復後<br/>差 756.876 kWh"] -->|"真實總量"| T{"推估總和<br/>是否等於真實總量？"}
    E["同類日推估<br/>9 個區間各自估算<br/>總和 743.3 kWh"] --> T
    T -->|"否（本專案現況）"| X["日用電量少算 13.6 kWh<br/>電費分攤、碳排都會偏差"]
    T -->|"按比例縮放"| OK["保留同類日的「形狀」<br/>總量等於暫存器差分"]
```

**解法：能量守恆分攤（Pro-rata）。** 保留同類日推估的「曲線形狀」，但把總量縮放到等於暫存器差分：

$$
e_i' = e_i \times \frac{\Delta_{register}}{\sum_j e_j}
$$

以本例而言，縮放係數 = 756.876 / 743.3 ≈ 1.0183。一個可能的實作方向（**構想，非現有程式碼**）：

```python
def prorate_to_register(estimates: dict[int, float], register_delta: float) -> dict[int, float]:
    """把推估值等比例縮放，使總和等於暫存器差分（能量守恆）。"""
    total = sum(estimates.values())
    if total <= 0:
        share = register_delta / len(estimates)
        return {k: share for k in estimates}
    factor = register_delta / total
    return {k: v * factor for k, v in estimates.items()}
```

> [!CAUTION]
> 只有在**暫存器差分本身可信**時才能這樣做。如果斷線期間剛好換表（差分為負）、或暫存器溢位，差分就不能當作真實總量。這也是 README 把「推估斷線區間不做能量守恆分攤」列為 POC 已知簡化的原因。

---

## 5. 人工編輯（Editing）

自動推估只是「建議」。推估值仍會以橘色 `ESTIMATED` 事件留在異常佇列中，等待覆核人員確認或改用其他方法。

### 5.1 四種動作

前端 `EditToolbar.tsx` 提供四個按鈕，對應 `quality.py` 的 `EditAction`：

| UI 按鈕 | `EditAction` | 寫入稽核的 `action_type` | 新狀態 | 新 `quality_code` | 數值來源 | 何時略過 |
|---|---|---|---|---|---|---|
| ✓ 核准原始值 | `ACCEPT_RAW` | `MANUAL_ACCEPT` | `RAW_VALID` | 異常位元 \| `MANUAL_ACCEPT` | `derive_raw_series()` 的原始值 | 該區間沒有原始讀值 |
| ⟋ 套用線性內插 | `ESTIMATE_LINEAR` | `MANUAL_EDIT` | `ESTIMATED` | 異常位元 \| `EST_LINEAR` | `linear_values()` | 選取範圍前後沒有錨點 → **整批 422** |
| ↻ 套用同類日平均 | `ESTIMATE_LIKE_DAY` | `MANUAL_EDIT` | `ESTIMATED` | 異常位元 \| `EST_LIKE_DAY` | `like_day_value()` | 該點沒有同類日參考 |
| ✎ 手動修改數值（指定數值） | `MANUAL_OVERRIDE` + `value` | `MANUAL_EDIT` | `EDITED` | 異常位元 \| `MANUAL_OVERRIDE` | `req.value` | — |
| ✎ 手動修改數值（乘上係數） | `MANUAL_OVERRIDE` + `scale_factor` | `MANUAL_EDIT` | `EDITED` | 異常位元 \| `MANUAL_OVERRIDE` \| `MANUAL_SCALED` | 原始值或目前生效值 × 係數 | 基準值為 NULL |

所有動作還有一個共同的略過條件：新值、新狀態、新 `quality_code` 都與現在相同時，`apply_change()` 回傳 `None`，不寫任何東西，並回報 `no change`。

以「乘上係數」為例，`editing.py` 的實作：

```python
    elif req.action == EditAction.MANUAL_OVERRIDE:
        for k in idx:
            row = rows[k]
            if req.value is not None:
                new, tag, extra = req.value, "[手動覆寫]", Quality.MANUAL_OVERRIDE
            else:
                base = raw.get(row.time) if req.scale_base == "RAW" else row.value
                if base is None:
                    skipped.append(SkippedPoint(
                        time=row.time,
                        reason=f"no {'raw' if req.scale_base == 'RAW' else 'current'} value to scale"))
                    continue
                new = base * req.scale_factor
                tag = f"[係數 x{req.scale_factor:g} on {req.scale_base}]"
                extra = Quality.MANUAL_OVERRIDE | Quality.MANUAL_SCALED
            code = (row.quality_code & ANOMALY_MASK) | extra
            write(k, new, VeeStatus.EDITED, code, AuditAction.MANUAL_EDIT, f"{tag} {req.comment}")
```

> [!TIP]
> **係數要乘在哪個基準上？** `scale_base = "RAW"`（預設）表示「原始值 × 係數」，適合修正 CT 倍率錯誤這種「原始資料系統性偏差」；`"CURRENT"` 表示「目前生效值 × 係數」，適合在既有推估結果上再做調整。選錯基準，連續套用兩次係數就會「疊乘」。

> [!NOTE]
> 人工的「套用線性內插」會把**整個選取範圍**當成一段，不受 `MAX_LINEAR_INTERVALS` 限制。覆核人員可以刻意選取 2 小時的範圍做線性內插，系統尊重人的判斷，但會在稽核紀錄中留下 `[線性內插]` 標籤與錨點。

### 5.2 輸入驗證：沒有理由就不能改

`schemas.py` 的 `EditRequest` 在 API 層把關，任何一條不符合都會回傳 422：

```python
    @field_validator("comment")
    @classmethod
    def _comment(cls, v: str) -> str:
        v = v.strip()
        if len(v) < 3:
            raise ValueError("comment is mandatory (at least 3 characters)")
        return v

    @field_validator("reason_code")
    @classmethod
    def _reason(cls, v: str) -> str:
        if v not in REASON_CODES:
            raise ValueError(f"reason_code must be one of {sorted(REASON_CODES)}")
        return v

    @model_validator(mode="after")
    def _check(self) -> "EditRequest":
        if self.end_time is None:
            self.end_time = self.start_time
        if self.end_time < self.start_time:
            raise ValueError("end_time must be >= start_time")
        if self.action == EditAction.MANUAL_OVERRIDE:
            if (self.value is None) == (self.scale_factor is None):
                raise ValueError("MANUAL_OVERRIDE needs exactly one of value or scale_factor")
        return self
```

`reason_code` 分成兩組（`quality.py`）。人員只能選 `REASON_CODES`；`AUTO_*` 屬於 `SYSTEM_REASON_CODES`，只有推估引擎會用，**前端無法偽造「這是系統自動做的」**：

| 人工可選（`REASON_CODES`） | 說明 | 前端建議對應的異常（`SUGGESTED_REASON`） |
|---|---|---|
| `METER_EXCHANGE` | 換表 / 電度歸零 | `NEGATIVE_DELTA` |
| `COMM_FAILURE` | 通訊中斷 | `MISSING`、`SPIKE` |
| `DEVICE_MALFUNCTION` | 設備故障 / 數值凍結 | `FLATLINE` |
| `CT_RATIO_ERROR` | 比流器（CT）倍率錯誤 | `OUT_OF_RANGE` |
| `VERIFIED_FIELD_CHECK` | 現場確認為真實值 | 核准原始值時的預設建議 |
| `INRUSH_EVENT` | 啟動湧流（真實事件） | 對 `OUT_OF_RANGE` 核准原始值時的建議 |
| `BILLING_ADJUSTMENT` | 計費調整 | — |
| `OTHER` | 其他 | — |
| *`AUTO_LINEAR`*（系統） | 系統自動：線性內插 | 僅 `run_auto_estimation()` |
| *`AUTO_LIKE_DAY`*（系統） | 系統自動：同類日平均 | 僅 `run_auto_estimation()` |

### 5.3 一次編輯的完整流程

```mermaid
sequenceDiagram
    autonumber
    actor OP as 覆核人員
    participant DLG as EditDialog.tsx
    participant R as api.py edit()
    participant SCH as schemas.EditRequest
    participant EDT as editing.apply_edit()
    participant LED as ledger.apply_change()
    participant DB as SQLite

    OP->>DLG: 選 reason_code、填 comment 與 actor_id
    DLG->>DLG: canSubmit 檢查（comment 至少 3 字）
    DLG->>R: POST /api/edits
    R->>SCH: Pydantic 驗證
    alt reason_code 不合法、comment 太短、value 與 scale_factor 同時給或都沒給
        SCH-->>DLG: 422，錯誤訊息顯示在對話框
    else 驗證通過
        R->>EDT: apply_edit(db, req)
        EDT->>DB: load_effective() 與 derive_raw_series()
        loop 選取範圍內的每一個點
            EDT->>LED: new_value、new_status、quality_code
            alt 與現值完全相同
                LED-->>EDT: None，記為 skipped「no change」
            else 有變更
                LED->>DB: UPDATE telemetry_effective，version + 1
                LED->>DB: INSERT telemetry_audit_log（同一 batch_id）
            end
        end
        EDT-->>R: EditResult（selected、updated、skipped）
        R->>DB: commit（發生例外則 rollback）
        R-->>DLG: 200 OK
        DLG-->>OP: Toast「已更新 n / m 筆」，重新載入圖表與佇列
    end
```

> [!IMPORTANT]
> **原子性**：一次編輯的所有點在同一個交易中完成，`api.py` 的 `edit()` 在任何例外時呼叫 `db.rollback()`。不會出現「改了一半」的狀態，也不會有「生效表改了、稽核沒寫」的情況。

---

## 6. 稽核軌跡 `telemetry_audit_log`

### 6.1 每個欄位回答一個稽核問題

| 稽核問題 | 欄位 |
|---|---|
| 改了**哪個數字**？ | `meter_id`、`metric_type`、`target_time` |
| 這是第幾次修改？ | `version`（修改**後**的版本號） |
| 從什麼改成什麼？ | `old_value` → `new_value`、`old_status` → `new_status` |
| 用什麼方式改？ | `action_type`（`ESTIMATE_AUTO` / `MANUAL_EDIT` / `MANUAL_ACCEPT`） |
| 為什麼改？ | `reason_code`（標準化）+ `comment`（自由文字，含系統自動加上的方法標籤與錨點 / 參考日） |
| 誰改的？ | `actor_id`（人員帳號，或 `system:vee-engine`） |
| 什麼時候改的？ | `created_at` |
| 和哪些修改是同一次操作？ | `batch_id`（UUID） |

### 6.2 實際案例：一個點的完整版本鏈

以下是 `test_06_manual_edits` 的情境，在本機實際執行的結果。對象是 HVAC kW 超額定事件的第一個點（UTC 06:00）：

| version | `action_type` | 舊值 → 新值 | 舊狀態 → 新狀態 | `reason_code` | `actor_id` | comment |
|---|---|---|---|---|---|---|
| 1 | *（驗證建立，不寫稽核）* | — → NULL | — → `FAILED_UNRESOLVED` | — | — | — |
| 2 | `ESTIMATE_AUTO` | NULL → 207.0186 | `FAILED_UNRESOLVED` → `ESTIMATED` | `AUTO_LINEAR` | `system:vee-engine` | 自動線性內插（連續 4 筆）；錨點 … |
| 3 | `MANUAL_ACCEPT` | 207.0186 → 305.2 | `ESTIMATED` → `RAW_VALID` | `INRUSH_EVENT` | `tester` | [核准原始值] field check ok |
| 4 | `MANUAL_EDIT` | 305.2 → 152.6 | `RAW_VALID` → `EDITED` | `CT_RATIO_ERROR` | `tester` | [係數 x0.5 on RAW] CT ratio fix |

最終 `telemetry_effective` 這一列：`value = 152.6`、`vee_status = EDITED`、`quality_code = 0x1410`（`OUT_OF_RANGE` | `MANUAL_OVERRIDE` | `MANUAL_SCALED`）、`version = 4`。

> [!NOTE]
> **為什麼 v1 沒有稽核紀錄？** 驗證建立的初始狀態可以完全由「原始資料 + 驗證規則」重現，而且第一筆稽核紀錄（v2）的 `old_value` / `old_status` 就記錄了 v1 的狀態。`test_05_auto_estimation` 也驗證了這個關係：自動推估後稽核筆數**剛好等於** 52（每個被推估的點一筆）。正式系統可以考慮再記錄「驗證規則版本」，讓 v1 的來源也可追溯。

### 6.3 時光回溯：任一時間點的生效值

因為稽核表完整記錄了每次變更，可以回答「**上個月出報表時，這個區間的值是多少？**」（PostgreSQL 寫法）：

```sql
-- 某區間在 :as_of 當下的生效值
SELECT new_value, new_status, version
FROM telemetry_audit_log
WHERE meter_id = 'MTR-HVAC-02'
  AND metric_type = 'kW_demand'
  AND target_time = TIMESTAMPTZ '2026-12-16 06:00:00Z'
  AND created_at <= :as_of
ORDER BY version DESC
LIMIT 1;
-- 查無資料 → 代表 :as_of 時仍是 v1（驗證結果），可由第一筆稽核的 old_value 或 telemetry_raw 得知
```

### 6.4 在 ISO 50001 與碳盤查中的價值

**ISO 50001（能源管理系統）** 要求組織以可靠的數據建立能源基線（EnB）、計算能源績效指標（EnPI），並規劃能源數據的收集（ISO 50001:2018 第 6.4 ~ 6.6 節）、監督量測與分析評估（第 9.1 節），且相關紀錄要以文件化資訊保存（第 7.5 節）。當 EnPI 顯示「今年節能 8%」，稽核員會追問：這個數字用了多少推估值？推估方法是否一致？有沒有人為調整？

**溫室氣體盤查**（ISO 14064-1、GHG Protocol）中，範疇二排放 = **活動數據（kWh）× 排放係數**。第三方查證（ISO 14064-3）會抽樣追溯：報告總量 → 月 → 日 → 15 分鐘區間 → 原始讀值與每一次調整。

| 稽核 / 查證要求 | 本專案的對應機制 |
|---|---|
| 原始證據完整保存、不可竄改 | `telemetry_raw` 唯寫，trigger 擋下 UPDATE / DELETE |
| 每次調整可追溯：誰、何時、為何 | `actor_id`、`created_at`、`reason_code`、`comment` |
| 調整前後的數值 | `old_value` / `new_value`、`old_status` / `new_status` |
| 稽核紀錄本身不可竄改 | `telemetry_audit_log` 同樣唯寫 |
| 方法一致、可說明 | 規則參數集中在 `config.py`；推估方法寫入 `quality_code` 與 comment（錨點、參考日） |
| 數據品質揭露（推估比例） | `compute_kpi()` 的 `estimated_pct`、`edited_pct`；`MISSING` 位元保留讓「原始到達率」永遠可算 |
| 區分系統行為與人為判斷 | `SYSTEM_ACTOR` 與 `SYSTEM_REASON_CODES` 只有引擎能用 |
| 可以重現任一時點的報表 | 稽核表 + 時光回溯查詢 |

> [!TIP]
> **用數字感受影響。** 以假設的排放係數 0.5 kgCO₂e/kWh 計算，第 4 節能量守恆的 13.576 kWh 差異約等於 6.8 kgCO₂e。單一事件不大，但數百顆電錶、一整年累積下來，加上「說不出這個數字怎麼來的」的查證風險，就是稽核軌跡存在的理由。實際申報時請使用主管機關公告的當年度電力排放係數。

> [!WARNING]
> **POC 與正式系統的差距**：本專案沒有登入機制，`actor_id` 由前端輸入並存在 localStorage（`EditDialog.tsx` 的 `ACTOR_KEY`），任何人都能填任何名字。正式系統必須由身分驗證決定 `actor_id`，並考慮「四眼原則」（重大修改需第二人核准）。

---

## 📌 重點回顧

1. **自動推估**：連續 ≤ 4 筆且有錨點 → 線性內插；否則逐點同類日平均，找不到再退回線性內插。本專案 10 筆線性、42 筆同類日。
2. **線性內插**用時間比例計算，短缺口很準，但會拉直峰谷；**同類日平均**能重現負載型態，但受假日、天氣影響，且只用 `RAW_VALID` / `EDITED` 當參考。
3. **能量守恆**：kWh 斷線後的暫存器差分是真實總量。本專案的推估總和少了 13.576 kWh（−1.79%），可用 pro-rata 縮放修正。
4. **人工編輯四種動作**都必須附 `reason_code` 與至少 3 字的 `comment`；系統 reason code 前端無法使用。
5. **稽核軌跡**：每點每次變更一列，記錄舊值 / 新值、狀態、理由、人員、批次；同一交易內完成，可回溯任一時點的數值，是 ISO 50001 與碳盤查查證的基礎。

### 🧠 自我檢測

<details>
<summary>Q1：照明 kW 凍結了 24 筆，為什麼不用線性內插？如果硬要用，會發生什麼事？</summary>

24 筆超過 `MAX_LINEAR_INTERVALS`（4），自動推估會改用同類日平均。若人工硬套線性內插，會在 08:00 前（約 50 多 kW）與 14:00（約 72 kW）之間畫一條直線，完全失去早上快速爬升的形狀，上午幾個小時都會被低估。
</details>

<details>
<summary>Q2：同一個點先「核准原始值」、再「乘上係數 0.5（基準 RAW）」，最後的值是多少？如果基準選 CURRENT 呢？</summary>

基準 RAW：305.2 × 0.5 = 152.6（`test_06` 的結果）。基準 CURRENT：目前生效值剛好也是 305.2（剛核准過），所以同樣是 152.6；但若再按一次 CURRENT × 0.5，就會變成 76.3（疊乘），而 RAW × 0.5 永遠是 152.6，且因為與現值相同會被判定為 no-op。
</details>

<details>
<summary>Q3：查證人員問「12/15 總表的用電量有多少是推估的？推估方法是什麼？」你會怎麼查？</summary>

查 `telemetry_effective` 中當地 12/15 範圍（UTC 12/14 16:00 ~ 12/15 16:00）、`meter_id = 'MTR-MAIN-01'`、`metric_type = 'kWh_import'` 且 `vee_status = 'ESTIMATED'` 的列，加總 `value` 並除以當日總量；方法看 `quality_code` 的 `EST_*` 位元，細節（參考日）看對應 `telemetry_audit_log` 的 `comment`。
</details>

---

**⬅ 上一章** [03 · 異常型態與偵測](03-Anomaly-Patterns-and-Detection.md) ｜ [🏠 Home](Home.md) ｜ **下一章 ➡** [05 · UI 設計與未來發展](05-UI-Design-and-Next-Steps.md)

[src-estimation]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/vee/estimation.py
[src-editing]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/vee/editing.py
[src-ledger]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/vee/ledger.py
[src-schemas]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/schemas.py
[src-quality]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/quality.py
[src-test]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/tests/test_vee.py
