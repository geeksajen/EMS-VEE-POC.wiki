[🏠 Home](Home) › **03 · 異常型態與偵測**

# 03 · 異常型態與偵測

> **本章目標**：認識 EMS 資料中最常見的四類異常（歸零 / 負值差分、通訊斷線尖峰、凍結值、超限值）的物理成因；看懂本專案的 `quality_code` 位元遮罩；逐段讀懂驗證函式 `evaluate()` 的邏輯。
>
> **對應程式碼**：[`validation.py`][src-validation]、[`quality.py`][src-quality]、[`config.py`][src-config]、[`seed_data.py`][src-seed]、[`tests/test_vee.py`][src-test]

---

## 1. 本專案埋入的異常總覽

`seed_data.py` 先用負載曲線函式（`hvac_kw()`、`lighting_kw()`、`other_kw()`）產生乾淨的「真實值」，再刻意注入以下五組異常。Mock 資料涵蓋 7 個當地日（Day 0 ~ Day 6）。

| 代號 | 電錶 | 指標 | 注入方式 | 位置（當地時間） | 驗證結果 | 標記筆數 |
|---|---|---|---|---|---|---|
| A | `MTR-HVAC-02` | kWh | 換表，暫存器歸零重新起算 | Day 1 10:30 | `NEGATIVE_DELTA` | 1 |
| B | `MTR-MAIN-01` | kW | 斷線 2 小時，恢復當下暴衝 4 倍 | Day 3 13:00 – 15:00 | `MISSING` × 8 + `SPIKE`·`OUT_OF_RANGE` × 1 | 9 |
| B | `MTR-MAIN-01` | kWh | 斷線 2 小時 | Day 3 13:00 – 15:00 | `MISSING` × 8 + `SPIKE`·`OUT_OF_RANGE` × 1 | 9 |
| C | `MTR-LIGHT-03` | kW | 數值凍結 6 小時（非零） | Day 2 08:00 – 13:45 | `FLATLINE` | 24 |
| D | `MTR-HVAC-02` | kW | 超過額定 250 kW | Day 4 14:00 – 14:45 | `OUT_OF_RANGE` | 4 |
| E | `MTR-LIGHT-03` | kW | 短暫斷線 30 分鐘 | Day 5 18:30 – 18:45 | `MISSING` | 2 |
| E | `MTR-LIGHT-03` | kWh | 短暫斷線 30 分鐘 | Day 5 18:30 – 19:00 | `MISSING` × 2 + `SPIKE`·`OUT_OF_RANGE` × 1 | 3 |
| | | | | | **合計** | **52** |

`tests/test_vee.py` 會逐一確認這些數量，並用總數 52 保證**乾淨的負載曲線上沒有任何誤判（false positive）**：

```python
    def test_02_anomalies_detected(self):
        kwh, kw = MetricType.KWH_IMPORT.value, MetricType.KW_DEMAND.value
        self.assertEqual(len(self.flagged(HVAC, kwh, Quality.NEGATIVE_DELTA)), 1)
        self.assertEqual(len(self.flagged(MAIN, kw, Quality.MISSING)), 8)
        self.assertEqual(len(self.flagged(MAIN, kw, Quality.SPIKE)), 1)
        self.assertEqual(len(self.flagged(MAIN, kwh, Quality.SPIKE)), 1)
        self.assertEqual(len(self.flagged(LIGHT, kw, Quality.FLATLINE)), 24)
        self.assertEqual(len(self.flagged(HVAC, kw, Quality.OUT_OF_RANGE)), 4)
        self.assertEqual(len(self.flagged(LIGHT, kw, Quality.MISSING)), 2)
        # nothing else should be flagged (no false positives in the clean profile)
        self.assertEqual(self.validation["flagged"], 1 + 9 + 9 + 24 + 4 + 2 + 3)
```

> [!NOTE]
> 注意 B 與 E 的 kWh：斷線恢復後的第一筆差分同時被標了 `SPIKE` **和** `OUT_OF_RANGE`，因為累積了多個區間的電量，自然超過單一區間的上限。一個點同時有多個問題，正是本專案用**位元遮罩**而不是單一狀態欄位的原因。

---

## 2. quality_code：位元遮罩設計

### 2.1 位元定義

`telemetry_effective.quality_code` 是一個整數位元遮罩，定義在 `quality.py`：

```python
class Quality(IntFlag):
    NONE = 0
    # --- validation findings (0x00FF) ---
    MISSING = 0x0001          # no reading received for the interval
    NEGATIVE_DELTA = 0x0002   # cumulative register went backwards (rollover / meter exchange)
    SPIKE = 0x0004            # burst right after a communication outage
    FLATLINE = 0x0008         # value frozen (bit-identical) for too long
    OUT_OF_RANGE = 0x0010     # exceeds hardware rating (or negative demand)
    # --- provenance (0xFF00) ---
    EST_LINEAR = 0x0100
    EST_LIKE_DAY = 0x0200
    MANUAL_OVERRIDE = 0x0400
    MANUAL_ACCEPT = 0x0800
    MANUAL_SCALED = 0x1000
    EST_ALLOCATED = 0x2000    # share of the energy the register counted over an outage


ANOMALY_MASK = 0x00FF
PROVENANCE_MASK = 0xFF00
```

| 位元 | 十進位 | 名稱 | 中文（`FLAG_LABELS`） | 類別 | 由誰設定 |
|---|---|---|---|---|---|
| `0x0001` | 1 | `MISSING` | 缺值 / 通訊中斷 | 異常（為什麼可疑） | `evaluate()` |
| `0x0002` | 2 | `NEGATIVE_DELTA` | 負值差分 / 換表歸零 | 異常 | `evaluate()` |
| `0x0004` | 4 | `SPIKE` | 斷線恢復脈衝尖峰 | 異常 | `evaluate()` |
| `0x0008` | 8 | `FLATLINE` | 凍結值 | 異常 | `evaluate()` |
| `0x0010` | 16 | `OUT_OF_RANGE` | 超過額定值 | 異常 | `evaluate()` |
| `0x0100` | 256 | `EST_LINEAR` | 線性內插 | 處理方式（做了什麼） | 推估 / 編輯 |
| `0x0200` | 512 | `EST_LIKE_DAY` | 同類日平均 | 處理方式 | 推估 / 編輯 |
| `0x0400` | 1024 | `MANUAL_OVERRIDE` | 手動覆寫 | 處理方式 | `apply_edit()` |
| `0x0800` | 2048 | `MANUAL_ACCEPT` | 人工核准原始值 | 處理方式 | `apply_edit()` |
| `0x1000` | 4096 | `MANUAL_SCALED` | 係數調整 | 處理方式 | `apply_edit()` |
| `0x2000` | 8192 | `EST_ALLOCATED` | 依電錶總量分攤 | 處理方式 | 推估 / 編輯 |

規則很簡單：**低位元組（`0x00FF`）記錄「為什麼可疑」，高位元組（`0xFF00`）記錄「做了什麼處理」**。

### 2.2 為什麼處理後還要保留異常位元？

推估時，`estimation.py` 用下面這行組出新的 `quality_code`：

```python
def estimate_quality(old_code: int, method: Quality) -> int:
    return (old_code & ANOMALY_MASK) | int(method)
```

也就是「保留原本的異常位元，換上新的處理方式位元」。`quality.py` 的模組說明寫出了理由：

> *Anomaly bits are intentionally kept after estimation/editing so the golden record always tells you why a value is not the original reading.*

實際跑完自動推估後，生效表中所有 `quality_code ≠ 0` 的列如下（真實輸出）：

| `quality_code` | 十六進位 | `decode()` 結果 | 筆數 | 來自 |
|---|---|---|---|---|
| 257 | `0x0101` | `MISSING`, `EST_LINEAR` | 2 | E：照明 kW 短暫斷線 |
| 258 | `0x0102` | `NEGATIVE_DELTA`, `EST_LINEAR` | 1 | A：HVAC 換表 |
| 272 | `0x0110` | `OUT_OF_RANGE`, `EST_LINEAR` | 4 | D：HVAC 超額定 |
| 513 | `0x0201` | `MISSING`, `EST_LIKE_DAY` | 8 | B：總表 kW 斷線 |
| 520 | `0x0208` | `FLATLINE`, `EST_LIKE_DAY` | 24 | C：照明 kW 凍結 |
| 532 | `0x0214` | `SPIKE`, `OUT_OF_RANGE`, `EST_LIKE_DAY` | 1 | B：總表 kW 恢復首筆 |
| 8193 | `0x2001` | `MISSING`, `EST_ALLOCATED` | 10 | B、E：總表與照明 kWh 斷線 |
| 8212 | `0x2014` | `SPIKE`, `OUT_OF_RANGE`, `EST_ALLOCATED` | 2 | B、E：總表與照明 kWh 恢復首筆 |

### 2.3 位元遮罩 vs 單一狀態欄位

| 需求 | 單一字串欄位（如 `anomaly = 'SPIKE'`） | 位元遮罩（本專案） |
|---|---|---|
| 一個點同時有多個問題 | ❌ 只能存一個，或要另開關聯表 | ✅ `SPIKE \| OUT_OF_RANGE` = `0x0014` |
| 處理後保留原因 | ❌ 會被處理方式覆蓋 | ✅ 低位元組保留、高位元組記錄處理 |
| 查詢效率 | 字串比對 | 整數位元運算，可建索引或直接掃描 |
| 擴充新類型 | 改 enum / 加欄位 | 低位元組還有 `0x0020`–`0x0080` 三個空位 |
| 可讀性 | ✅ 直接看得懂 | 需要 `decode()` 或對照表 |

查詢範例（SQLite 與 PostgreSQL 都支援 `&`）：

```sql
-- 所有「曾經缺值」的區間（包含已被推估補上的）
SELECT * FROM telemetry_effective WHERE (quality_code & 1) <> 0;

-- 因凍結而被推估的區間
SELECT * FROM telemetry_effective WHERE (quality_code & 8) <> 0 AND vee_status = 'ESTIMATED';

-- 原始值完全沒問題的區間（異常位元組為 0）
SELECT * FROM telemetry_effective WHERE (quality_code & 255) = 0;
```

Python 端則用 `decode()` 把整數轉回名稱清單，`/api/telemetry` 回傳的 `flags` 欄位就是它的結果：

```python
def decode(code: int) -> list[str]:
    return [f.name for f in ALL_FLAGS if code & f]
```

> [!TIP]
> 推估、編輯與採用補傳資料時，`quality_code` 都是「異常位元 OR 最新處理位元」；補傳或規則變更後的重新驗證則只更新異常位元，保留處理位元。所以**高位元組只反映最近一次處理**；完整的處理歷史要看 `telemetry_audit_log`。

---

## 3. 驗證函式 `evaluate()` 的結構

`evaluate()` 是一個**純函式**：輸入 `derive_raw_series()` 產生的 `list[RawPoint]`，輸出等長的 `list[int]`，不讀寫資料庫。它分三輪掃描：

```mermaid
flowchart TD
    IN["derive_raw_series()<br/>list[RawPoint]：time · value · register · gap_before"] --> R1

    subgraph R1["第 1 輪：逐點規則"]
        P1{"value 是 None？"} -->|"是"| M["MISSING"]
        P1 -->|"否"| P2{"指標是 kWh？"}
        P2 -->|"是"| P3{"差分小於 0？"}
        P3 -->|"是"| N["NEGATIVE_DELTA"]
        P3 -->|"否"| P4{"超過 額定 × 0.25h × 1.05？"}
        P4 -->|"是"| O1["OUT_OF_RANGE"]
        P2 -->|"否，kW"| P5{"超過額定 或 小於 0？"}
        P5 -->|"是"| O2["OUT_OF_RANGE"]
    end

    R1 --> R2["第 2 輪：FLATLINE<br/>連續 ≥ 8 筆（預設）完全相同<br/>kW：非零值 · kWh：差分為 0"]
    R2 --> R3["第 3 輪：SPIKE<br/>斷線後第一筆（gap_before ≥ 1）<br/>kWh：一律標記<br/>kW：超過 2.5 × 前 8 筆乾淨值的中位數"]
    R3 --> OUT["list[int] quality_code"]
```

規則參數的預設值集中在 `config.py`，每顆電錶可以在「設定」覆寫（`meter_rules` 表），由 `vee/rules.py` 的 `load_rules()` 合併後傳給 `evaluate()`：

```python
FLATLINE_MIN_INTERVALS = 8          # >= 2h of bit-identical non-zero values => frozen
SPIKE_RATIO = 2.5                   # post-outage kW > ratio x median of last valid readings => spike
SPIKE_LOOKBACK_INTERVALS = 8        # how many valid readings before the gap form the reference
KWH_RANGE_TOLERANCE = 1.05          # interval kWh may not exceed rated_kW * 0.25h * tol
```

> [!IMPORTANT]
> **順序很重要。** 第 3 輪計算 kW 尖峰的參考中位數時，只採用 `codes[k] == 0` 的點，也就是排除前兩輪已標記的凍結值、超限值，以及更早被判為尖峰的點。這避免了「用壞資料當基準去判斷新資料」。

---

## 4. 逐一解析四類異常

### 4.1 歸零 / 負值差分（`NEGATIVE_DELTA`）

**物理成因**

| 情境 | 說明 | 能否自動還原？ |
|---|---|---|
| 換表 | 舊表拆下、新表從 0（或某個起始值）開始累計 | 需要換表紀錄：舊表最終讀值、新表起始讀值 |
| 暫存器溢位（Rollover） | 例如 6 位數暫存器從 999,990 跳回 000,015 | 若已知位數，可還原：10⁶ − 999,990 + 15 = 25 |
| 電錶重置 / 韌體更新 | 暫存器被清零 | 需要現場紀錄 |

**本專案的注入方式**（`seed_data.py` 的情境 A）：從第 k 個區間起，所有暫存器讀值都減掉當下的累計值：

```python
    # (A) HVAC meter exchange on day 1 10:30 – new meter starts at 0 kWh.
    k = idx(1, 10, 30)
    offset = registers[HVAC][k]  # register at the start of interval k
    for j in range(k, n):
        obs_reg[HVAC][j + 1] = round(registers[HVAC][j + 1] - offset, 3)
```

**偵測規則**：kWh 差分小於 0（`EPS = 1e-9` 避免浮點誤差）。

```python
        if is_kwh:
            if p.value < -EPS:
                codes[i] |= Quality.NEGATIVE_DELTA
```

**實際數據**：暫存器從 **483,721.6** 掉到 **12.582**，差分為 **−483,709.04 kWh**。換表之後，`last_reg` 更新為新表的讀值，後續差分自然恢復正常，所以只有 1 筆被標記。

> [!WARNING]
> **「核准原始值」在這裡是錯的選擇。** `apply_edit()` 的 `ACCEPT_RAW` 不會檢查異常類型；若對這個點按下「核准原始值」，−483,709.04 kWh 會以 `RAW_VALID` 狀態寫入 Golden Record。目前系統還沒有依異常類型限制可用的動作（例如 `NEGATIVE_DELTA` 禁止 `ACCEPT_RAW`），這是值得加入的保護。

> [!TIP]
> **有換表紀錄時，正確值可以算出來。** 正確區間電量 =（舊表最終讀值 − 上一筆讀值）+（新表本次讀值 − 新表起始讀值）。在本例中，舊表最終讀值就是上一筆讀值、新表從 0 起算，所以正確值正好是 **12.582 kWh**。若現場確認了換表資料，用「手動修改數值 → 指定數值 12.582」搭配 `METER_EXCHANGE` reason code，會比任何推估都精確。

在前端，這個極端值不會把圖表壓扁：`TimeSeriesChart.tsx` 的 `computeScale()` 以 P95 計算穩健的 y 軸範圍，超出刻度的點會以圖釘標在圖表邊緣並標註「↓ 原始 −483,709」（見 [05 · UI 設計](05-UI-Design-and-Next-Steps)）。

---

### 4.2 通訊斷線與恢復尖峰（`MISSING` + `SPIKE`）

**物理成因**

- **缺值**：閘道器斷網、收集端當機、電錶斷電。
- **kW 尖峰**：使用脈衝計數的系統，斷線期間累積的脈衝會在恢復時一次送出，造成恢復當下的數值暴衝。
- **kWh 尖峰**：恢復後的第一筆差分 = 本次讀值 − 斷線前最後一筆讀值，必然包含整段斷線期間的電量（見 [01 · kWh 正規化](01-EMS-Data-Cleaning-Basics)）。

**本專案的注入方式**（情境 B）：

```python
    # (B) Main meter comm outage day 3 13:00-14:45 (8 intervals), restore spike at 15:00.
    k0, k1 = idx(3, 13, 0), idx(3, 15, 0)
    for j in range(k0, k1):
        obs_kw[MAIN][j] = None
        obs_reg[MAIN][j + 1] = None
    obs_kw[MAIN][k1] = round(true_kw[MAIN][k1] * 4.0, 3)  # pulse burst on restore
```

**偵測規則**：`MISSING` 在第 1 輪由 `value is None` 判定；`SPIKE` 在第 3 輪處理，依賴 `derive_raw_series()` 算好的 `gap_before`：

```python
    # Spike right after a comm gap
    for i, p in enumerate(points):
        if p.value is None or p.gap_before < 1:
            continue
        if is_kwh:
            codes[i] |= Quality.SPIKE
            continue
        ref = [
            points[k].value
            for k in range(i - 1, -1, -1)
            if points[k].value is not None and codes[k] == 0
        ][:SPIKE_LOOKBACK_INTERVALS]
        if ref:
            base = median(ref)
            if base > EPS and p.value > rules.spike_ratio * base:
                codes[i] |= Quality.SPIKE
```

**實際數據**

| 情境 | 恢復後第一筆 | 參考基準 | 結果 |
|---|---|---|---|
| B · 總表 kW | **1,357.085 kW**（額定 500 kW） | 斷線前 8 筆中位數 288.7 kW，比值 4.7 | `SPIKE` + `OUT_OF_RANGE` |
| B · 總表 kWh | **756.876 kWh**（9 個區間的電量） | kWh 一律標記 | `SPIKE` + `OUT_OF_RANGE`（上限 131.25） |
| E · 照明 kW | 66.702 kW | 前 8 筆中位數約 73 kW，比值 0.91 | **不是尖峰**，只有 2 筆 `MISSING` |
| E · 照明 kWh | 3 個區間的電量 | kWh 一律標記 | `SPIKE` + `OUT_OF_RANGE`（上限 31.5） |

E 的 kW 與 kWh 形成很好的對比：**同一次斷線，kW 恢復後是正常值，kWh 恢復後的差分卻一定異常**，這就是累積量與瞬時量的本質差異。

**為什麼用中位數？** 中位數不受少數極端值影響。若參考期間剛好有一筆偏高的值，平均數會被拉高而漏抓尖峰，中位數則幾乎不受影響。

> [!CAUTION]
> **kWh 尖峰不是「錯誤資料」，而是「放錯位置的正確資料」。** 756.876 kWh 確實是這 9 個區間的總用電量。如果推估時把 9 個區間各自獨立估算，總和不會等於 756.876，就破壞了能量守恆。本專案早期就是這樣做的，現在改為依暫存器差分分攤，詳見 [04 · 能量守恆陷阱](04-Estimation-and-Audit-Trail)。

---

### 4.3 凍結值（`FLATLINE`）

**物理成因**：閘道器當機後持續回報最後一次讀到的值、Modbus 暫存器沒有更新、資料庫 ETL 用「前值填補」（forward-fill）掩蓋了缺值。凍結值最危險的地方在於它**看起來像正常資料**：有值、在合理範圍內、不會觸發超限。

**本專案的注入方式**（情境 C）：

```python
    # (C) Lighting kW flatline day 2 08:00-13:45 (24 intervals = 6h) at a non-zero value.
    k0 = idx(2, 8, 0)
    frozen = obs_kw[LIGHT][k0]
    for j in range(k0, k0 + 24):
        obs_kw[LIGHT][j] = frozen
```

本次執行中，照明 kW 在早上 08:00 到 13:45 被凍結在 **67.492 kW**，剛好跨越上班時段的負載爬升，真實曲線應該是一路上升到約 72 kW。

**偵測規則**：找出連續「完全相同」的值，長度達到門檻（預設 `FLATLINE_MIN_INTERVALS` = 8 筆 = 2 小時）就整段標記：

```python
    # Flatline: runs of identical values (kW non-zero / kWh delta == 0)
    i = 0
    while i < len(points):
        v = points[i].value
        if v is None:
            i += 1
            continue
        j = i
        while j + 1 < len(points) and points[j + 1].value is not None and abs(points[j + 1].value - v) <= EPS:
            j += 1
        run = j - i + 1
        frozen = (abs(v) <= EPS) if is_kwh else (abs(v) > EPS)
        if 0 < rules.flatline_min_intervals <= run and frozen:
            for k in range(i, j + 1):
                codes[k] |= Quality.FLATLINE
        i = j + 1
```

注意 `frozen` 對兩種指標的判斷**剛好相反**：

| 指標 | 什麼樣的連續相同值算凍結？ | 理由 |
|---|---|---|
| kW | **非零**的相同值 | 設備關機時 kW = 0 連續好幾小時很正常；但真實負載不可能連續 2 小時分毫不差地維持 67.492 |
| kWh 差分 | **等於 0** 的差分 | 暫存器卡住不動時，差分會一直是 0 |

> [!WARNING]
> **凍結值偵測的誤判風險**
> - **低解析度電錶**：只回報整數 kWh 的電錶，在低負載時差分可能連續好幾筆都是同一個整數。
> - **真的停機**：kWh 差分連續 2 小時為 0，可能是設備真的關機（例如假日的空調）。比較穩健的做法是同時看 kW 是否也是 0。
> - **定值負載**：有些設備（例如由變頻器鎖定輸出的幫浦）可能非常穩定，但通常仍會有小數點後的擾動。
>
> 所以門檻可以在「設定」為每顆電錶調整，填 0 表示不檢查，適合夜間不用電的充電樁這類電錶。儲存前可以先「預覽影響」。

---

### 4.4 超限值（`OUT_OF_RANGE`）

**物理成因**

| 成因 | 特徵 | 正確處理 |
|---|---|---|
| CT 倍率設定錯誤 | 一段時間內所有值都等比例偏大（或偏小） | 乘上係數修正（`MANUAL_SCALED`，reason `CT_RATIO_ERROR`） |
| 單位錯誤（W 當 kW） | 數值大 1,000 倍 | 乘上係數 0.001 |
| 量測 / 通訊錯誤 | 零星幾筆不合理的值 | 推估取代 |
| 真實的短暫超載 | 少數區間略為超過額定 | 現場確認後核准（`ACCEPT_RAW`，reason `VERIFIED_FIELD_CHECK` 或 `INRUSH_EVENT`） |
| 負的需量 | kW < 0（未設定雙向計量的電錶出現反送電） | 確認是否有太陽能等反送電來源 |

**本專案的注入方式**（情境 D）：只修改 HVAC 的 **kW**，kWh 暫存器維持真實值：

```python
    # (D) HVAC kW out of range day 4 14:00-14:45 (rated 250 kW).
    k0 = idx(4, 14, 0)
    for j, v in zip(range(k0, k0 + 4), (305.2, 338.7, 322.4, 296.1)):
        obs_kw[HVAC][j] = v
```

**偵測規則**（第 1 輪）：kW 超過 `max_rated_kw` 或小於 0；kWh 區間量超過 `max_rated_kw × 0.25 × KWH_RANGE_TOLERANCE`。電錶沒有填額定功率時，略過上限檢查。

**用 kWh 交叉驗證 kW**：同一顆電錶的兩個指標可以互相印證。以下是這段期間的真實數據：

| 時間（UTC） | kW 讀值 | 同區間 kWh 差分 | kWh × 4（隱含平均 kW） |
|---|---|---|---|
| 05:45 | 209.389 | 52.347 | 209.4 |
| **06:00** | **305.2** | 53.508 | 214.0 |
| **06:15** | **338.7** | 52.274 | 209.1 |
| **06:30** | **322.4** | 51.116 | 204.5 |
| **06:45** | **296.1** | 48.727 | 194.9 |
| 07:00 | 197.537 | 49.384 | 197.5 |

kW 說負載衝到 300 多，但 kWh 說平均只有 200 kW 左右。兩者矛盾，代表 **kW 讀值本身有問題**。如果真的是負載升高，kWh 也會跟著升高。

> [!NOTE]
> README 的試用流程用 `INRUSH_EVENT`（啟動湧流）核准這段資料，目的是示範 `ACCEPT_RAW` 的操作流程。但從物理上看，馬達湧流通常只持續數秒，對 15 分鐘平均需量的影響很小；連續一小時超過額定、而 kWh 卻沒有反映，更像是量測問題。本專案目前**沒有**實作 kW / kWh 交叉驗證，這是很值得加入的規則。

> [!TIP]
> 前端圖表上的「額定上限」虛線，kW 畫在 `max_rated_kw`，kWh 畫在 `max_rated_kw × 0.25`（`TimeSeriesChart.tsx`）。驗證門檻則多乘了容許倍數（預設 1.05），所以 kWh 圖上**略高於虛線**的點不一定會被標記，這是預期行為。

---

## 5. 規則參數調校指南

除了 `SPIKE_LOOKBACK_INTERVALS` 是全域設定，其他參數都可以在「設定 → 各電錶的規則」為單一電錶調整，儲存後會重新判斷該電錶的既有資料。

| 參數（`config.py`） | 預設值 | 調太小的風險 | 調太大的風險 |
|---|---|---|---|
| `FLATLINE_MIN_INTERVALS` | 8（2 小時） | 穩定負載被誤判為凍結 | 凍結好幾小時才被發現 |
| `SPIKE_RATIO` | 2.5 | 正常的負載爬升（例如早上開機）被誤判 | 漏抓中等程度的暴衝 |
| `SPIKE_LOOKBACK_INTERVALS` | 8（2 小時） | 參考基準不穩定 | 參考期間跨越不同負載型態（例如夜間 vs 白天） |
| `KWH_RANGE_TOLERANCE` | 1.05 | 電錶精度誤差造成大量誤判 | 漏抓輕微超限 |

> [!IMPORTANT]
> **誤判與漏判的取捨**：VEE 的驗證規則傾向「寧可多標、不要漏標」，因為被標記的資料會進入人工覆核，誤判的代價是覆核人員多花一點時間；漏判的代價則是錯誤數字直接進入報表與帳單。但誤判太多會讓覆核人員麻木，反而開始無腦按「核准」。`test_02` 用「總數必須剛好 52」來守住誤判率，是一個很好的習慣。

---

## 📌 重點回顧

1. 本專案埋入 5 組異常，驗證後共 **52** 個區間被標記；`test_02` 同時檢查正確偵測與零誤判。
2. **`quality_code` 是位元遮罩**：低位元組記錄「為什麼可疑」，高位元組記錄「做了什麼」；處理後異常位元仍保留，一個點可以同時有多個異常。
3. **`evaluate()` 是三輪掃描的純函式**：逐點規則 → 凍結 → 尖峰；尖峰的參考值只取乾淨的點。
4. **負值差分**多半是換表或溢位，有換表紀錄時可以精確還原；**不要**直接核准原始值。
5. **斷線**對 kW 只是少幾個點，對 kWh 則必然產生恢復尖峰；kWh 尖峰其實是「放錯位置的正確電量」。
6. **凍結值**看起來像正常資料，kW 看非零相同值、kWh 看差分為 0。
7. **超限值**要分辨是 CT 倍率、單位、量測錯誤還是真實超載；同電錶的 kW / kWh 交叉比對是很強的證據。

### 🧠 自我檢測

<details>
<summary>Q1：<code>quality_code = 0x0214</code> 代表什麼？</summary>

`0x0200`（`EST_LIKE_DAY`）+ `0x0010`（`OUT_OF_RANGE`）+ `0x0004`（`SPIKE`）。也就是：這個區間原本是斷線恢復後的尖峰、而且超過額定，後來用同類日平均推估取代。本專案中是總表 kW 恢復後的第一筆；同一時刻的 kWh 則是 `0x2014`，因為它用的是依電錶總量分攤（`EST_ALLOCATED`）。
</details>

<details>
<summary>Q2：為什麼照明電錶短暫斷線時，kW 沒有被標記 <code>SPIKE</code>？</summary>

kW 的尖峰判斷是「恢復後第一筆 > 2.5 × 前 8 筆乾淨值的中位數」。照明恢復後的值 66.702 kW 只有中位數（約 73 kW）的 0.91 倍，遠低於 2.5 倍，所以不是尖峰。
</details>

<details>
<summary>Q3：如果把 <code>FLATLINE_MIN_INTERVALS</code> 改成 30，會發生什麼事？要怎麼讓新規則生效？</summary>

照明 kW 的凍結只有 24 筆，將不會被偵測到，`test_02` 會失敗（總數變成 28）。`config.py` 改的是預設值，而「執行驗證」只處理新區間，所以要重置模擬資料才會套用。比較好的做法是在「設定」修改照明電錶的凍結值筆數：儲存時會立即重新判斷這顆電錶，並寫入稽核（`REVALIDATE`）。
</details>

---

**⬅ 上一章** [02 · VEE 流程與架構](02-VEE-Workflow-and-Architecture) ｜ [🏠 Home](Home) ｜ **下一章 ➡** [04 · 推估與稽核軌跡](04-Estimation-and-Audit-Trail)

[src-validation]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/vee/validation.py
[src-quality]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/quality.py
[src-config]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/config.py
[src-seed]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/seed_data.py
[src-test]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/tests/test_vee.py
