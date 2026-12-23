[🏠 Home](Home) › **06 · 資料匯入與補傳**

# 06 · 資料匯入與補傳

> **本章目標**：了解真實的匯出檔如何經過欄位對應、體檢，再進入 VEE；看懂補傳資料如何與既有的值合併，為什麼有些要交給人決定；以及無人值守的自動匯入如何避免猜錯。
>
> **對應程式碼**：[`healthcheck/columns.py`][src-columns]、[`healthcheck/excel.py`][src-excel]、[`healthcheck/parser.py`][src-parser]、[`healthcheck/analyze.py`][src-analyze]、[`healthcheck/importer.py`][src-importer]、[`vee/validation.py`][src-validation]、[`conflicts.py`][src-conflicts]、[`automation/`][src-automation]

---

## 1. 從檔案到 Golden Record

```mermaid
flowchart LR
    F["CSV / .xlsx / .xls"] --> X["excel.py<br/>工作表 → CSV 文字"]
    X --> C["columns.py<br/>猜每一欄的用途"]
    C -->|"使用者確認"| P["parser.py<br/>解析、對齊格點、拒收壞列"]
    P --> H["analyze.py<br/>資料體檢（唯讀）"]
    H -->|"按「匯入 VEE」"| I["importer.py<br/>寫入 telemetry_raw"]
    I --> V["validate_imported_series()"]
    V --> E[("telemetry_effective")]
    V --> Q[("backfill_conflicts<br/>等人決定")]
```

體檢和匯入使用**同一個解析器**，並讀取同一份保存下來的檔案（`healthcheck_sources`，壓縮保存），所以匯入的內容就是當初診斷的內容。

---

## 2. 欄位對應（Column Mapping）

真實匯出檔的欄位很少和文件一樣。`inspect_csv()` 會看欄名與內容，為每一欄提出用途，再由使用者修正。猜不出來的欄位會留空，必須由人選擇，不會默默略過。

| 支援的排法 | 例子 |
|---|---|
| 每列一筆，並有一欄註明量測項目 | `timestamp, meter_id, metric_type, value` |
| 每種讀數一欄 | `時間, 電錶, kWh, kW` |
| 每顆電錶一欄 | `時間, MAIN-A, HVAC-1, HVAC-2` |
| 只有一顆電錶 | `時間, 累積電度` |

時間格式接受日期與時刻分成兩欄、民國年、上午／下午、24:00，以及年月日、月日年、日月年三種順序。順序無法判斷時會請使用者選擇。

> [!IMPORTANT]
> **「每 15 分鐘用電量」會換算成平均 kW（× 4）再匯入。** 因為 VEE 的 kWh 序列需要累積讀數，才能知道斷線期間的總量。所以它不能和同一顆電錶的 kW 一起匯入，而且資料必須真的是 15 分鐘一筆，否則拒收。

匯入過的對應會跟著體檢紀錄保存。之後上傳欄位相同的檔案，`propose()` 會直接沿用，不再詢問。

### 解析時的檢查

`parse_readings()` 不會因為壞資料而中斷，而是逐列記錄問題：

| 結果 | 問題 |
|---|---|
| **拒收該列** | 時間無法解析、時間在未來、偏離 15 分鐘格點超過 2 分鐘、缺少電錶編號、無法辨識的指標、數值為空或不是數字 |
| **接受，但列為警告** | 偏移 2 分鐘以內（已對齊）、重複資料（數值不同時取最後一筆）、不是每 15 分鐘一筆 |

---

## 3. 資料體檢：先診斷，不改動

體檢套用和 VEE 相同的 `evaluate()` 規則。同編號的電錶如果在「設定」調整過凍結、尖峰與容許倍數，也會套用。結果包括：

- **電錶評分**（健康、注意、異常）與原因，依到達率、可用率、最長斷線、用電量跳變等判斷。
- **每日異常熱力圖**、**總錶與分錶平衡**、**用電量跳變**（疑似倍率或單位變更）。
- **異常事件與可能原因**：`_event_hint()` 會區分暫存器溢位和換表，也會指出某段缺值其實是「有資料列但被拒收」。
- **匯入品質**：上一節的拒收與警告統計。

體檢只讀取上傳的檔案，不會影響覆核中的資料。

---

## 4. 匯入：累加，而且可以重複執行

`import_readings()` 的規則：

1. **第一次匯入會取代模擬資料**，呼叫端必須明確同意（`replace_demo`）。`data_imports` 沒有任何紀錄，就代表目前是模擬資料。
2. **之後的匯入都是累加**。和現有讀值相同的略過，不同的以較晚的 `ingested_at` 新增一列，`telemetry_raw` 仍然只增不改。
3. **電錶主檔的空白欄位不會蓋掉**在畫面上填寫的名稱、上層電錶與額定功率。
4. **同一時間只處理一次匯入**（`_ONE_AT_A_TIME`），避免手動上傳和自動匯入同時判斷同一條序列。
5. **網格只延伸到這個檔案或這條序列的結尾**，所以只含部分電錶的檔案，不會讓其他電錶看起來像斷線。

---

## 5. 補傳：誰可以被覆蓋？

斷線恢復後補上的資料，會影響已經處理過的區間。`validate_imported_series()` 比較匯入前後原始資料的判斷結果，依目前狀態決定怎麼做：

```mermaid
flowchart TD
    IN["補傳資料寫入 telemetry_raw"] --> RE["重新執行 derive_raw_series() + evaluate()"]
    RE --> S{"這個區間目前的狀態？"}
    S -->|"未處理，或系統自動推估"| A{"新讀值通過驗證？"}
    A -->|"是"| R1["以讀值取代<br/>RAW_VALID · AUTO_BACKFILL"]
    A -->|"否"| R2["只更新異常位元"]
    A -->|"否，而且分攤過的<br/>斷線範圍改變"| R5["重新開放為未處理"]
    S -->|"人工決定過、原本就正常，<br/>或已月結的推估值"| D{"和現有的值一致？"}
    D -->|"是"| R3["不變"]
    D -->|"否"| R4["保留現有的值<br/>寫入 backfill_conflicts"]
```

| 原則 | 說明 |
|---|---|
| **人工決定優先** | 人工編輯或核准過的值絕不自動覆蓋。而且只有「原始資料真的改變」時才會詢問，因為人工值本來就可能和原始值不同 |
| **kWh 的連鎖效應** | 補上斷線期間的讀數後，恢復點那筆累積多個區間的 `SPIKE` 差分也會變回正常，會一起更新 |
| **分攤過的區間** | 只補回一部分斷線時，其餘自動分攤的值不再正確，會重新開放，再執行一次自動推估即可 |

### 補傳比對

「補傳比對」分頁並排列出現有的值、補傳的值與差異，以及補傳資料本身的疑慮。可以逐筆、整段或全部選取，備註必填。

| `ConflictStatus` | 意義 |
|---|---|
| `OPEN` | 等待決定 |
| `KEPT` | 保留現有的值；之後再匯入相同的讀值不會重複詢問 |
| `ADOPTED` | 採用補傳的值，寫入稽核（`BACKFILL_ADOPTED`） |
| `EDITED` | 直接在圖上編輯了該區間，一併結案 |
| `SUPERSEDED` | 後來的匯入又改變了讀值，由新的一筆取代 |

> [!WARNING]
> **kWh 請整段一起決定。** 更正一筆累積讀數，會讓相鄰的兩個區間一增一減。只採用其中一個，總電量就對不上。

---

## 6. 自動匯入：沒有人可以問，就不要猜

開啟後，`Watcher` 每 20 秒檢查一次匯入資料夾（`EMS_IMPORT_DIR`）。檔案連續兩次檢查大小與時間都沒有改變，才視為複製完成。

`import_file()` 的核心原則是**只匯入不需要猜的檔案**：

- 欄位必須是文件上的格式，或和之前手動匯入過的檔案相同，並沿用當時的對應與時區。
- 沒有欄位名稱、還是模擬資料，或欄位不認得，都移到 `failed/` 並說明該怎麼做。
- Excel 檔匯入所有有讀值的工作表。先確認每一張的欄位都認得，才開始寫入。

成功的檔案移到 `done/`，檔名前加上處理時間。無法讀取的檔案會重試，最多 5 次。

### 通知

狀況先寫進 `alerts`，再由 `mail_waiting()` 合併成一封信，避免一連串小檔案變成一連串郵件：

| `AlertKind` | 什麼時候 |
|---|---|
| `IMPORT_FAILED` | 檔案無法匯入 |
| `ANOMALY` | 自動匯入後出現新異常、資料列被拒收、新增電錶或補傳不一致 |
| `OUTAGE` | 某條序列超過設定的時數沒有新資料（預設 36 小時），只通知一次 |
| `RECOVERED` | 曾經寄信通知過的斷線恢復了 |

寄信失敗時每 15 分鐘重試，錯誤顯示在設定頁；超過 3 天還沒寄出的不再寄。資料夾路徑與寄信主機只能用環境變數設定，因為它們決定伺服器會碰哪些檔案、連到哪裡，不適合從畫面修改。變數清單見 [README](https://github.com/geeksajen/EMS-VEE-POC#自動匯入與通知)。

---

## 📌 重點回顧

1. **體檢與匯入共用同一個解析器**，診斷到什麼就匯入什麼。
2. **欄位對應**先猜再確認，猜不出來就問；匯入過的對應會記住。
3. **匯入可以重複執行**：相同的讀值略過，不同的以新的一列追加。
4. **補傳只自動取代未處理和系統推估的值**；人工決定過或原本就正常的值，不一致時交給人比對。
5. **自動匯入不猜**：不認得的檔案移到 `failed/` 並通知。

### 🧠 自我檢測

<details>
<summary>Q1：為什麼人工編輯過的值和補傳的讀值不同時，不一定會出現在「補傳比對」？</summary>

人工值本來就可能刻意和原始值不同。系統比較的是匯入前後「原始資料說了什麼」（`judge_raw()`），只有原始資料真的改變，才代表當初的決定可能需要重新考慮。
</details>

<details>
<summary>Q2：某天的檔案只含 3 顆電錶，為什麼其他電錶不會被標成缺值？</summary>

匯入時的網格只延伸到這個檔案或該序列自己的結尾，而且只處理檔案裡有的序列。其他電錶是否太久沒有資料，由 `check_outages()` 另外依時數判斷。
</details>

---

**⬅ 上一章** [05 · UI 設計與未來發展](05-UI-Design-and-Next-Steps) ｜ [🏠 Home](Home) ｜ **下一章 ➡** [07 · 平衡、月報、月結與電費](07-Reports-Closing-and-Billing)

[src-columns]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/healthcheck/columns.py
[src-excel]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/healthcheck/excel.py
[src-parser]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/healthcheck/parser.py
[src-analyze]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/healthcheck/analyze.py
[src-importer]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/healthcheck/importer.py
[src-validation]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/vee/validation.py
[src-conflicts]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/conflicts.py
[src-automation]: https://github.com/geeksajen/EMS-VEE-POC/tree/main/backend/app/automation
