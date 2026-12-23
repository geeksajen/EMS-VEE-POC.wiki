[🏠 Home](Home) › **01 · EMS 資料清洗基礎**

# 01 · EMS 資料清洗基礎

> **本章目標**：理解為什麼 EMS 時序資料的清洗方式和一般商業資料不同；分清楚「累積量 kWh」與「瞬時量 kW」；知道時間對齊與物理邊界驗證為什麼是一切的前提。
>
> **對應程式碼**：[`series.py`][src-series]、[`config.py`][src-config]、[`models.py`][src-models]（`UTCDateTime`）、[`seed_data.py`][src-seed]

---

## 1. EMS 資料從哪裡來？

一筆電錶資料在抵達資料庫之前，通常會經過好幾個環節，**每一個環節都可能出錯**：

```mermaid
flowchart LR
    M["電錶<br/>累積電度暫存器<br/>功率量測"] -->|"Modbus / DLMS"| G["閘道器 / Data Logger<br/>定時輪詢、暫存"]
    G -->|"4G / 乙太網路<br/>MQTT / HTTP"| H["Head-End / 收集端"]
    H --> DB[("telemetry_raw")]

    M -.- E1["CT 倍率設錯<br/>換表、歸零"]
    G -.- E2["當機 → 數值凍結<br/>時鐘漂移"]
    H -.- E3["斷線 → 缺值<br/>恢復後補傳、重送"]
```

本專案不直接連線電錶。資料有兩個來源：首次啟動時由 `seed_data.py` 產生的模擬資料，以及從既有 EMS 匯出的 CSV 或 Excel 檔（見 [06 · 資料匯入與補傳](06-Import-and-Backfill)）。01 到 05 章都以模擬資料為例：先產生「乾淨的真實負載」，再刻意把上面這些錯誤**注入**到資料中（詳見 [03 · 異常型態與偵測](03-Anomaly-Patterns-and-Detection)）。

本專案處理兩種指標，定義在 `quality.py`：

```python
class MetricType(str, Enum):
    KWH_IMPORT = "kWh_import"
    KW_DEMAND = "kW_demand"
```

---

## 2. EMS 時序資料清洗 vs 一般商業資料清洗

如果你做過 CRM、訂單或會員資料的清洗，會發現 EMS 資料的思維很不一樣：

| 面向 | 一般商業資料（客戶、訂單） | EMS 時序資料（本專案） |
|---|---|---|
| **資料形狀** | 實體記錄，每列是一個客戶 / 一張訂單 | (電錶, 指標, 時間) 的**等距序列**，每 15 分鐘一點 |
| **錯誤來源** | 人工輸入、系統整合：拼字、格式、重複 | 物理設備與通訊：斷線、凍結、換表、CT 設定錯誤 |
| **「缺值」的意義** | 某個欄位空白，常可忽略或填預設值 | **整列沒來**。缺值本身就是一個要被記錄的事件 |
| **驗證依據** | 業務規則、格式、參照完整性 | **物理定律**（能量守恆、額定容量）+ 時間連續性 |
| **修正手段** | 查表、去重、標準化 | 依**時間鄰居**或**歷史型態**推估 |
| **可以刪除嗎？** | 重複資料常直接刪除或合併 | 原始資料**絕不刪改**，只能另存修正版 |
| **時間的角色** | 通常只是屬性之一 | 是主鍵的第一個欄位；時區、對齊、延遲到達都是問題 |
| **稽核要求** | 視產業而定 | 計費、碳盤查、ISO 50001 都要求完整追溯 |
| **資料量** | 中等 | 每顆電錶、每個指標每年 35,040 筆（96 × 365） |

其中最關鍵的觀念是第三列：**在時序資料中，「沒有出現的那一列」本身就是資訊。**

因此本專案的生效表 `telemetry_effective` 被設計成「完整網格」：每個預期的 15 分鐘區間都恰好有一列，即使那個區間從來沒收到資料。`models.py` 的註解寫得很清楚：

```python
class TelemetryEffective(Base):
    """Golden record: exactly one row per (meter, metric, interval) on the
    expected 15-min grid – including intervals that never arrived."""
```

> [!IMPORTANT]
> 如果生效表只存「有收到的資料」，那麼「這段時間缺了幾筆」這個問題就必須靠比對時間序列才能回答，而且很容易被忽略。完整網格讓缺值變成**一列看得見、查得到、要被處理**的紀錄。

---

## 3. 累積量（kWh）vs 瞬時量（kW）

這是 EMS 資料清洗最重要的基礎知識。兩種量的物理特性完全不同，驗證和推估的方法也不同。

### 3.1 比較總表

| 面向 | 累積量 · kWh（`kWh_import`） | 瞬時量 / 需量 · kW（`kW_demand`） |
|---|---|---|
| **物理意義** | 能量。從電錶安裝起累計用了多少電 | 功率。某時刻（或某區間平均）的用電速率 |
| **時間行為** | **單調遞增**，只增不減 | 隨負載上下波動 |
| **電錶回報的值** | 暫存器讀數，例如 `1,284,530.0` | 直接就是量測值，例如 `245.3` |
| **取得區間值** | 必須**差分**：本筆讀值 − 上一筆讀值 | 直接使用 |
| **缺一筆的影響** | 下一筆差分會「吸收」缺值期間的電量，形成**尖峰** | 只是少一個點，不影響後續 |
| **典型異常** | 歸零、換表、溢位（rollover）、暫存器卡住 | 凍結、超過額定、負值、斷線恢復暴衝 |
| **守恆關係** | **有**：兩次讀數差 = 這段期間的總電量 | 沒有直接守恆關係 |
| **聚合方式** | 加總（Σ） | 平均或取最大值（需量計費看最大 15 分鐘平均） |
| **本專案存放** | raw 存暫存器讀數；effective 存**區間電量**（kWh / 15 min） | raw 與 effective 單位相同 |
| **本專案的驗證** | `NEGATIVE_DELTA`、`SPIKE`（斷線後必標）、`OUT_OF_RANGE`、`FLATLINE`（差分 = 0） | `OUT_OF_RANGE`、`SPIKE`（> 2.5 × 中位數）、`FLATLINE`（非零相同值） |

兩者的換算關係是：**區間電量（kWh）= 區間平均功率（kW）× 0.25 h**。`seed_data.py` 就是用這個關係從功率曲線產生暫存器讀數的：

```python
    # ---- 2. cumulative kWh registers (reading at t_i includes interval i) --
    registers: dict[str, list[float]] = {}
    for mid, kw in true_kw.items():
        reg = [START_REGISTER[mid]]
        for v in kw:
            reg.append(reg[-1] + v * 0.25)
        registers[mid] = reg  # len n+1, reg[k+1] <-> times[k]
```

> [!NOTE]
> 嚴格來說，電錶回報的 kW 可能是「瞬時取樣值」，也可能是「區間平均需量」。本專案的 `kW_demand` 與 kWh 滿足 `kWh = kW × 0.25`，所以行為上是 **15 分鐘平均需量**。對資料清洗而言，兩者都屬於「狀態量」，處理方式相同；差別在於瞬時取樣可能錯過短暫尖峰，不適合拿來算需量電費。

### 3.2 kWh 正規化：從暫存器到區間電量

本專案的 ETL 正規化發生在 `series.py`。`derive_raw_series()` 從資料庫讀出一條序列、決定網格的起點，再交給純函式 `derive_points()` 攤到 15 分鐘網格上，並把 kWh 暫存器轉成區間電量：

```python
# derive_raw_series()
    # For a cumulative register the first reading is only the baseline.
    start = times[0] + INTERVAL if metric_type == MetricType.KWH_IMPORT.value else times[0]
    return derive_points(raw, metric_type, start, end)


# derive_points()
    is_register = metric_type == MetricType.KWH_IMPORT.value
    grid = build_grid(start, end)
    points: list[RawPoint] = []
    last_reg: float | None = None
    if is_register:
        before = [t for t, v in raw.items() if t < start and v is not None]
        last_reg = raw[max(before)] if before else None
    gap = 0
    for t in grid:
        if t not in raw or raw[t] is None:
            points.append(RawPoint(t, None, None, gap))
            gap += 1
            continue
        v = raw[t]
        if is_register:
            delta = None if last_reg is None else round(v - last_reg, 4)
            points.append(RawPoint(t, delta, v, gap))
            last_reg = v
        else:
            points.append(RawPoint(t, v, None, gap))
        gap = 0
    return points
```

注意三個細節：

1. **第一筆暫存器讀值只是基準點**（`start = times[0] + INTERVAL`）。沒有「上一筆」就算不出差分，所以 `seed_data.py` 會多產生一筆 `t₋₁` 的基準讀值。
2. **`last_reg` 只在收到資料時才更新**。斷線期間 `last_reg` 停在斷線前最後一筆，所以恢復後的第一筆差分會涵蓋整段斷線期間的電量。
3. **`gap_before` 記錄「這一點之前連續缺了幾筆」**，之後 `evaluate()` 用它來判斷 `SPIKE`。

用本專案的實際情境（總表 `MTR-MAIN-01` 斷線 2 小時）來看，差分的變化如下（數值為示意）：

| time（當地） | 暫存器讀值 | 區間電量（差分） | `gap_before` | 說明 |
|---|---|---|---|---|
| 12:30 | 1,301,200.0 | 82.1 | 0 | 正常 |
| 12:45 | 1,301,283.0 | 83.0 | 0 | 正常，`last_reg` = 1,301,283.0 |
| 13:00 ~ 14:45 | — | — | 0 → 7 | 8 筆 `MISSING` |
| 15:00 | 1,302,039.9 | **756.9** | 8 | 9 個區間的電量擠在一筆 → `SPIKE` |

這次執行中，恢復後第一筆差分的真實值是 **756.876 kWh**，而總表的單區間上限只有 500 kW × 0.25 h × 1.05 = 131.25 kWh，所以它同時被標上 `SPIKE` 和 `OUT_OF_RANGE`。

### 3.3 常見陷阱

> [!WARNING]
> **陷阱 1：直接拿暫存器讀值畫圖或加總。** 暫存器是一條幾乎筆直上升的線，看不出負載型態，加總更沒有意義。一定要先差分。

> [!WARNING]
> **陷阱 2：把斷線後的第一筆差分當成正常值。** 它包含整段斷線期間的電量。本專案對 kWh 一律標記 `SPIKE`，見 `config.py` 的註解：
> ```python
> # Note: for cumulative registers the first delta after a gap always spans
> # several intervals, so it is flagged SPIKE unconditionally.
> ```

> [!WARNING]
> **陷阱 3：把換表 / 歸零造成的負差分當成「負用電」。** 本專案 HVAC 換表時，暫存器從 483,721.6 掉到 12.582，差分是 **−483,709.04 kWh**。這不是真的用電，而是暫存器的不連續。

> [!CAUTION]
> **陷阱 4：kW 直接加總當成 kWh。** 96 筆 kW 加總不等於當天用電量，必須 × 0.25 h。反過來，用 kWh 推回 kW 要 ÷ 0.25 h（= × 4）。

> [!TIP]
> **陷阱 5：CT 倍率。** 電錶量測的是比流器二次側電流，必須乘上 CT 倍率才是實際值。本專案的 `meters.ct_ratio` 記錄了倍率（例如總表 `800 / 5 = 160`）。若現場設定錯誤，所有讀值會等比例偏差，這時正確的修正方式是「乘上係數」而不是逐點覆寫，對應 UI 的「手動修改數值 → 乘上係數」（`MANUAL_SCALED`）。

---

## 4. 時間戳記對齊：15 分鐘網格與 UTC

### 4.1 15 分鐘網格

所有 EMS 計算都建立在**等距的時間網格**上。本專案在 `config.py` 集中定義：

```python
INTERVAL = timedelta(minutes=15)
INTERVALS_PER_DAY = 96
SEED_DAYS = 7
# The site runs on local time (Asia/Taipei, fixed +08:00) – load shapes and
# weekday/weekend classification use local time; storage is always UTC.
SITE_UTC_OFFSET = timedelta(hours=8)
```

`series.py` 的 `build_grid()` 依此產生「預期應該有資料」的所有時間點，任何不在原始資料裡的網格點就是 `MISSING`：

```python
def build_grid(start: datetime, end: datetime) -> list[datetime]:
    grid, t = [], start
    while t <= end:
        grid.append(t)
        t += INTERVAL
    return grid
```

### 4.2 時間標記慣例：區間起點 vs 區間終點

`time = 10:00` 的一筆資料，代表的是 **09:45–10:00** 還是 **10:00–10:15**？這是業界最常見的對齊錯誤來源。

| 慣例 | `10:00` 代表 | 常見於 |
|---|---|---|
| 區間起點（interval-beginning） | 10:00–10:15 | 許多 EMS / 資料平台 |
| 區間終點（interval-ending） | 09:45–10:00 | 許多電錶、AMI 系統 |

**本專案採用「區間終點」**。理由來自 kWh 的算法：10:00 的區間電量 = 10:00 讀數 − 09:45 讀數，描述的正是 09:45–10:00。`reports/monthly.py` 的說明寫得很清楚：

```python
"""Time convention: a reading stamped 00:15 describes 00:00-00:15, because interval
energy is "this register reading minus the previous one". A month (or a day)
therefore owns the stamps in (start, end]: the reading at 00:00 on the 1st closes
the previous month."""
```

所以「一天」或「一個月」擁有的時間戳記是 **(起點, 終點]**，不含起點、包含終點。月報、CSV 匯出（欄名就叫 `interval_end`）、電費試算、總分錶平衡與月結鎖定都遵守這個規則。這樣一個月的用電量才會剛好等於月初與月底兩次讀數的差，可以拿來核對。

> [!WARNING]
> **整合多種來源時，一定要先確認時間標記慣例。** 混用會造成整條曲線偏移 15 分鐘，更麻煩的是「每日加總」：在區間終點慣例下，`00:00` 那筆屬於**前一天**的最後一個區間。偏移一格，日報、月報、需量最大值全都會錯。
>
> 匯入的 kW 或每 15 分鐘用電量如果標示的是區間起點，可以在欄位對應把時間標示選成「開始」，系統會往後移 15 分鐘。累積讀數是「那一刻」的讀數，不需要移動。

> [!NOTE]
> `seed_data.py` 的模擬負載曲線以時間戳記當下的鐘點計算，並把資料設成 15 分鐘後才抵達（`ingest()`），只是為了讓 `ingested_at` 看起來像真的。計算用電量時，模擬資料和匯入的資料一樣以區間終點解讀。

### 4.3 為什麼用 UTC 儲存？

本專案**所有時間欄位都以 UTC 儲存**，只有在需要「當地語意」時才轉換。`models.py` 用一個 `TypeDecorator` 確保這件事：

```python
class UTCDateTime(TypeDecorator):
    """Always returns aware UTC. PostgreSQL stores TIMESTAMPTZ; SQLite has no tz
    type and stores naive UTC."""

    impl = DateTime
    cache_ok = True

    def load_dialect_impl(self, dialect):
        return dialect.type_descriptor(DateTime(timezone=dialect.name == "postgresql"))

    def process_bind_param(self, value, dialect):
        if value is None:
            return None
        if value.tzinfo is None:
            value = value.replace(tzinfo=timezone.utc)
        value = value.astimezone(timezone.utc)
        return value if dialect.name == "postgresql" else value.replace(tzinfo=None)

    def process_result_value(self, value, dialect):
        if value is None:
            return None
        return value.astimezone(timezone.utc) if value.tzinfo else value.replace(tzinfo=timezone.utc)
```

PostgreSQL 使用 `TIMESTAMPTZ` 並寫入帶時區的 UTC；SQLite 沒有時區型別，存的是不帶時區的 UTC。兩者讀出來都是帶時區的 UTC。

| 用途 | 使用的時間 | 程式碼 |
|---|---|---|
| 儲存、排序、主鍵、跨站點比較 | **UTC** | 所有 `UTCDateTime` 欄位 |
| 負載曲線（上班時段） | 當地時間 | `seed_data.py` 的 `local(i)` |
| 平日 / 假日判斷（同類日推估） | 當地時間 | `day_types.py` 的 `is_day_off()`（週末加上假日行事曆） |
| 「某一天」的範圍 | 當地時間 | `series.py` 的 `local_date()`、`seed_data.py` 的 `default_window()` |

```python
# series.py
def local_date(t: datetime):
    return (t + SITE_UTC_OFFSET).date()

# day_types.py
    def is_day_off(self, t: datetime) -> bool:
        local = (t + SITE_UTC_OFFSET).date()
        return self._exceptions.get(local, local.weekday() >= 5)
```

UTC 的好處：沒有日光節約時間造成的「重複一小時」或「消失一小時」、多站點資料可以直接比較、主鍵不會因時區而衝突。

> [!TIP]
> **當地的一天 ≠ UTC 的一天。** 台灣的「12/12 整天」在 UTC 是 `12/11 16:00Z` 到 `12/12 16:00Z`。`default_window()` 正是這樣計算 Mock 資料視窗的：
> ```python
>     local_midnight = local_now.replace(hour=0, minute=0, second=0, microsecond=0)
>     end_utc = local_midnight - SITE_UTC_OFFSET
>     return end_utc - timedelta(days=SEED_DAYS), end_utc
> ```
> 例如 2026-12-19 執行時，視窗為 `2026-12-11 16:00Z → 2026-12-18 16:00Z`，也就是當地 12/12 00:00 到 12/19 00:00。

### 4.4 重送與延遲到達

真實系統中，同一個區間的資料可能被送了不只一次（閘道器重試、補傳）。本專案的處理方式：

- `telemetry_raw` 的主鍵包含 `ingested_at`，**重送就是新的一列**，不覆蓋舊資料。
- 讀取時由 `load_raw_latest()` 決定「最新到達者勝出」：

```python
def load_raw_latest(db: Session, meter_id: str, metric_type: str) -> dict[datetime, float | None]:
    """Latest ingestion wins per timestamp (raw is never updated in place)."""
    rows = db.execute(
        select(TelemetryRaw.time, TelemetryRaw.raw_value)
        .where(TelemetryRaw.meter_id == meter_id, TelemetryRaw.metric_type == metric_type)
        .order_by(TelemetryRaw.time, TelemetryRaw.ingested_at)
    ).all()
    out: dict[datetime, float | None] = {}
    for t, v in rows:
        out[t] = v
    return out
```

真實檔案的時間戳記不一定落在網格上，延遲補傳的資料也會影響已經處理過的區間。這兩件事在匯入時處理：

- **對齊格點**：`healthcheck/parser.py` 的 `snap()` 把時間吸附到最近的 15 分鐘格點，偏移在 2 分鐘以內（`SNAP_TOLERANCE`）才接受，並列為警告；超過就拒收該列。
- **延遲補傳**：匯入時會重新驗證已存在的區間，補上缺值，但不覆蓋人工決定。詳見 [06 · 補傳與衝突](06-Import-and-Backfill)。

---

## 5. 物理邊界驗證

商業資料的驗證依據是業務規則；EMS 資料的驗證依據是**物理定律**。最基本的一條是：

> **一個迴路的功率不可能超過它的額定容量；15 分鐘內的電量不可能超過「額定功率 × 0.25 小時」。**

本專案在 `meters` 主檔記錄每顆電錶的 `max_rated_kw`，並在 `config.py` 設定容許誤差：

```python
KWH_RANGE_TOLERANCE = 1.05          # interval kWh may not exceed rated_kW * 0.25h * tol
```

`vee/rules.py` 的 `Rules.kwh_limit` 算出上限，`validation.py` 的 `evaluate()` 據此判斷 `OUT_OF_RANGE`：

```python
    # rules.py: kwh_limit = self.rated_kw * 0.25 * self.kwh_range_tolerance
        if is_kwh:
            if p.value < -EPS:
                codes[i] |= Quality.NEGATIVE_DELTA
            elif p.value > rules.kwh_limit:
                codes[i] |= Quality.OUT_OF_RANGE
        else:
            if p.value > rules.rated_kw or p.value < -EPS:
                codes[i] |= Quality.OUT_OF_RANGE
```

套用到本專案的三顆電錶：

| 電錶 | `max_rated_kw` | kW 上限 | kWh / 15 min 上限（× 0.25 × 1.05） |
|---|---|---|---|
| `MTR-MAIN-01` 總錶 | 500 | 500 kW | 131.25 kWh |
| `MTR-HVAC-02` 空調 | 250 | 250 kW | 65.625 kWh |
| `MTR-LIGHT-03` 照明插座 | 120 | 120 kW | 31.5 kWh |

沒有填額定功率的電錶（`max_rated_kw` 為 NULL）會略過這項檢查。1.05 是預設值，可以在「設定」為每顆電錶調整。

為什麼 kWh 要多乘 1.05？電錶本身有精度等級（例如 0.5 級、1 級），設備也可能短暫小幅超載，留一點容許空間可以避免大量誤判。

> [!TIP]
> **物理邊界不只額定容量。** 正式系統常見的物理驗證還包括：kW 與 kWh 的一致性（`kWh ≈ 平均 kW × 0.25`）、電壓 / 功率因數的合理範圍、總表 = 分表加總 + 損耗（Sum Check）。本專案實作了額定容量檢查，以及以天為單位的[總分錶平衡](07-Reports-Closing-and-Billing)；其他方向見 [05 · 未來發展](05-UI-Design-and-Next-Steps)。

---

## 📌 重點回顧

1. **EMS 資料清洗的依據是物理與時間**，不是業務規則。缺值本身就是事件，所以生效表 `telemetry_effective` 是「每 15 分鐘恰好一列」的完整網格。
2. **kWh 是累積量**：要差分才能得到區間電量；斷線後第一筆差分會吸收整段電量（`SPIKE`），換表會產生巨大負值（`NEGATIVE_DELTA`）。
3. **kW 是狀態量**：直接使用；常見問題是凍結、超額定與斷線恢復暴衝。
4. **時間對齊是一切的前提**：本專案以 15 分鐘網格、區間終點標記、UTC 儲存；只有負載曲線、平日 / 假日與「某一天」才用當地時間（+08:00）。
5. **物理邊界驗證**：kW 不可超過 `max_rated_kw`，kWh 區間量不可超過 `max_rated_kw × 0.25 h × 1.05`。

### 🧠 自我檢測

<details>
<summary>Q1：為什麼 <code>derive_raw_series()</code> 對 kWh 的網格要從 <code>times[0] + INTERVAL</code> 開始？</summary>

因為第一筆暫存器讀值沒有「上一筆」可以相減，只能當作差分的基準點。若從 `times[0]` 開始，第一個區間會沒有差分值，被誤判為 `MISSING`。
</details>

<details>
<summary>Q2：kW 斷線 2 小時和 kWh 斷線 2 小時，恢復後的第一筆有什麼不同？</summary>

kW 恢復後的第一筆通常是正常值（除非設備有脈衝暴衝，本專案的 Mock 刻意讓總表暴衝 4 倍）。kWh 恢復後的第一筆差分**一定**包含整段斷線期間的電量，所以本專案對 kWh 無條件標記 `SPIKE`。
</details>

<details>
<summary>Q3：要算「台灣時間 12/15 整天」的用電量，SQL 的 WHERE 條件應該怎麼寫？</summary>

`time > '2026-12-14 16:00:00+00' AND time <= '2026-12-15 16:00:00+00'`。因為採用區間終點標記，第一個區間標在當地 00:15，最後一個區間標在隔天 00:00（UTC 16:00），所以不含起點、包含終點，剛好 96 筆。
</details>

---

[🏠 Home](Home) ｜ **下一章 ➡** [02 · VEE 流程與架構](02-VEE-Workflow-and-Architecture)

[src-series]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/vee/series.py
[src-config]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/config.py
[src-models]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/models.py
[src-seed]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/seed_data.py
