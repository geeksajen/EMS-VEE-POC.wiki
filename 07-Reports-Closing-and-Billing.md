[🏠 Home](Home) › **07 · 平衡、月報、月結與電費**

# 07 · 平衡、月報、月結與電費

> **本章目標**：了解清洗後的資料如何變成可以對外使用的數字：先用總分錶平衡找出單一電錶看不出的錯，再產出月報、由第二人核准鎖定，並估算電費。
>
> **對應程式碼**：[`vee/balance.py`][src-balance]、[`reports/monthly.py`][src-monthly]、[`reports/closing.py`][src-closing]、[`vee/freeze.py`][src-freeze]、[`billing/bill.py`][src-bill]、[`billing/tariffs.py`][src-tariffs]

---

## 1. 總分錶平衡

CT 倍率設錯的電錶，每一筆讀值單獨看都很合理。要找出這種錯誤，必須比較多顆電錶。

**物理關係**：總錶 = Σ 分錶 + 未計量負載 + 線損。所以「未計量比例 =（總錶 − Σ 分錶）÷ 總錶」對同一個場域應該大致固定。

| 設計 | 做法 | 為什麼 |
|---|---|---|
| 以「天」比較 | 一天可比對的時段少於 85% 就不判斷（`BALANCE_DAY_COVERAGE`） | 單一區間雜訊太大 |
| 只比對所有電錶都有值的時段 | 缺任何一顆就跳過該時段 | 一顆電錶斷線，不該看起來像不平衡 |
| 基準用中位數 | 取最近最多 28 個正常日的中位數，至少要 3 天 | 少數異常日不會拉偏基準 |
| 上班日、放假日各有基準 | 依假日行事曆分開 | 假日負載低，固定損耗的占比會變大 |

符合以下任一條件就列為待確認：偏離基準超過 3 個百分點（`BALANCE_BAND_PP`），或分錶加總超過總錶 2% 以上。

> [!NOTE]
> 模擬資料只有 7 天、2 個放假日，放假日湊不滿 3 天的基準，只能沿用整體的中位數，所以週末通常會被列為待確認。這是資料太短造成的，累積到幾週後，放假日就會有自己的基準。

### 找出可疑的電錶

`_suspects()` 要求**兩個獨立的線索互相吻合**才會指出某顆電錶：它的用電量偏離自己平常的倍數，和「要解釋這個差額所需的倍數」相近。所以差額來自多顆電錶時，可能不會指出任何一顆。這是推測，仍要到現場確認。

### 三種處理方式

| 方式 | 效果 |
|---|---|
| 修正讀數 | 結果即時計算，修正後自動消失 |
| 說明原因（`EXPLAINED`） | 標為已說明；那幾天的資料再改變時會重新列出 |
| 改用新的基準（`NEW_BASELINE`） | 從該日起重新計算平常的比例，適合新增分錶或加裝太陽能 |

後兩者存在 `balance_notes`，記錄人員與時間，只能撤銷、不能刪除。

**限制**：如果資料從第一天就有錯，只有分錶加總大於總錶時才抓得到；緩慢的偏移也抓不到。

---

## 2. 月報

`monthly_report()` 直接讀取 Golden Record 計算。

- **三種來源分開**：實測、推估、人工編輯。未處理的異常不計入，並列出區間數。
- **與讀數差核對**：一個月的用電量應該等於月底讀數 − 月初讀數。換表、電度倒退、不合理的跳升，或邊界剛好缺讀數時無法核對，會寫明原因。
- **合計只加最上層電錶**，分錶不重複計算。
- **暫定或定稿**：月份未結束、有電錶沒有涵蓋整個月、有未處理的異常或待比對的補傳資料時，標示為暫定。總分錶不平衡只提醒，不影響定稿。

> [!IMPORTANT]
> **一個月擁有的時間戳記是 (月初, 月底]。** 每月 1 日 00:00 那一筆描述的是前一天的 23:45–00:00，屬於前一個月（見 [01 · 時間標記慣例](01-EMS-Data-Cleaning-Basics)）。只有這樣，用電量才會剛好等於兩次讀數的差。

下載的 Excel 有摘要、每日用電、異常統計、人工處理與電費試算等工作表。15 分鐘 CSV 的 kWh 欄位叫 `kWh_interval`，而不是 `kWh_import`，避免有人把它當成累積讀數再匯入。

---

## 3. 月結鎖定

月結讓「已經交出去的數字」不再改變。它需要兩個人：

```mermaid
stateDiagram-v2
    direction LR
    [*] --> SUBMITTED : 送審
    SUBMITTED --> LOCKED : 另一人核准
    SUBMITTED --> REJECTED : 退回
    SUBMITTED --> WITHDRAWN : 撤回
    LOCKED --> REOPENED : 管理員解鎖，原因必填
    REJECTED --> [*]
    WITHDRAWN --> [*]
    REOPENED --> [*]
```

退回、撤回和解鎖之後，月份恢復可修改；再次送審會建立新的一列。

- **送審時就凍結**，並保存當下的完整月報（`snapshot`）。所以核准人看到的，就是最後鎖定的數字。
- **送審的人不能審核自己的月結**，管理員也一樣。
- **送審的條件**（`blockers()`）：月份已結束、異常都已處理、補傳資料都已比對。
- **核准後編上版本號**。解鎖後重新核准會是下一版，舊版仍可下載。
- 每個動作都寫入唯寫的 `security_log`。

### 鎖定如何落實

```python
@event.listens_for(Session, "before_flush")
def _guard(db: Session, _context, _instances) -> None:
    times = [o.time for o in (*db.dirty, *db.new, *db.deleted) if isinstance(o, TelemetryEffective)]
    if times:
        frozen = frozen_months(db)
        for t in times:
            frozen.check(t)
```

1. 各個寫入流程先查 `frozen_months()`，決定要略過（匯入、驗證）還是拒絕（人工編輯，回傳 409）。
2. 上面的 `before_flush` 事件是最後一道防線，新程式忘了檢查也會被擋下。
3. `hold()` 處理同時發生的操作：寫入資料的交易共用一個鎖，月結需要獨占，所以不會有人在送審的瞬間改掉數字。

> [!WARNING]
> 這道防線在應用程式內。直接連進資料庫執行 SQL 不會經過它，所以正式環境仍要控管資料庫帳號。

鎖定後才收到的讀值會存進 `telemetry_raw`，月報標示筆數但不計入。和現有值不一致的列入「補傳比對」，解鎖後才能採用；新增的區間在解鎖後重新「執行驗證」即可補上。

---

## 4. 電費試算

依台電**高壓時間電價**估算每顆總錶的當月電費，支援二段式與三段式（尖峰時間固定）。

| 項目 | 算法 |
|---|---|
| 基本電費 | 各種契約容量 × 單價 |
| 流動電費 | 各時段 kWh × 單價 × 電價調整係數 |
| 超約附加費 | 各時段最高需量與契約容量比較；同一個超約瓩數只計一次，10% 以內 2 倍、超過部分 3 倍 |
| 功率因數調整 | 只套用在基本電費與流動電費，超約附加費沒有折扣 |

- 沒有設定契約時，假設為三段式、契約容量等於當月最高需量，並標明是假設，所以看不出超約。
- 會同時計算另一種方案的金額，方便比較。
- 沒有 kW 資料時，以 kWh × 4 當作需量。
- **台電離峰日不等於辦公日曆的假日**（補假不算離峰日），所以寫在 `tariffs.py` 的 `OFF_PEAK_DAYS`，目前有 2026 與 2027 年，每年要補上。
- 電價調整時，在 `TARIFFS` 最前面加一筆新的 `Tariff`。帳單使用當月 1 日有效的電價。

> [!CAUTION]
> **這是估計值，不能當作帳單。** 它以日曆月代替抄表期間，跨夏月的月份依天數比例計算。內建單價取自轉載台電資料的公開網頁，還沒有和台電公告原文核對。尚未支援低壓、特高壓、表燈，以及尖峰時間可變動方案。

---

## 📌 重點回顧

1. **總分錶平衡**以天為單位比較未計量比例，能找出單一電錶看不出的倍率錯誤。
2. **月報**把實測、推估、人工編輯分開，並用讀數差核對。
3. **月結**在送審時就凍結，由另一個人核准；每個核准過的版本都保留。
4. **鎖定**由寫入前檢查、`before_flush` 事件與資料庫鎖三層落實。
5. **電費試算**是估計值，電價與離峰日需要定期維護。

### 🧠 自我檢測

<details>
<summary>Q1：為什麼送審時就要凍結資料，而不是等核准？</summary>

如果送審後資料還能改，核准人看到的數字和最後鎖定的數字就可能不同，核准就失去意義。
</details>

<details>
<summary>Q2：空調箱電錶的倍率設成兩倍，哪個檢查會發現？</summary>

如果沒有超過額定，單一電錶的驗證規則不會發現。總分錶平衡會看到分錶加總突然變大、未計量比例下降；如果該電錶自己的用電量也剛好變成約 2 倍，就會被指為可疑電錶。
</details>

---

**⬅ 上一章** [06 · 資料匯入與補傳](06-Import-and-Backfill) ｜ [🏠 Home](Home) ｜ **下一章 ➡** [08 · 平台管理與部署](08-Platform-and-Operations)

[src-balance]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/vee/balance.py
[src-monthly]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/reports/monthly.py
[src-closing]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/reports/closing.py
[src-freeze]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/vee/freeze.py
[src-bill]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/billing/bill.py
[src-tariffs]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/billing/tariffs.py
