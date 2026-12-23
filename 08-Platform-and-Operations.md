[🏠 Home](Home) › **08 · 平台管理與部署**

# 08 · 平台管理與部署

> **本章目標**：了解誰可以做什麼、規則與行事曆如何影響既有資料、資料庫結構如何安全升級，以及整套服務如何部署。
>
> **對應程式碼**：[`auth/`][src-auth]、[`settings.py`][src-settings]、[`setup.py`][src-setup]、[`vee/rules.py`][src-rules]、[`vee/day_types.py`][src-daytypes]、[`migrate.py`][src-migrate]、[`compose.yaml`][src-compose]

---

## 1. 登入與權限

稽核紀錄要能回答「誰改的」，前提是身分可信。所以除了 `/api/health` 與登入相關端點，所有 API 都需要登入，`actor_id` 由登入身分決定，前端無法指定。

| 角色 | 可以做的事 |
|---|---|
| 檢視 `viewer` | 查看資料、體檢結果、月報與稽核紀錄；下載月報與 CSV |
| 操作 `operator` | 另外可以體檢、匯入、驗證、推估、編輯、補傳比對、處理總分錶不平衡、月結送審與核准 |
| 管理員 `admin` | 另外可以管理使用者、修改設定、解鎖月結、刪除體檢紀錄、重置資料 |

權限檢查在後端（`auth/deps.py` 的 `require_operator`、`require_admin`）；前端隱藏按鈕只是為了好用。

| 設計 | 為什麼 |
|---|---|
| 密碼以加鹽的 scrypt 雜湊保存，登入 token 只存 SHA-256 | 資料庫外洩也不能直接拿來登入 |
| 別人看過的密碼（一次性或重設的）必須更換 | 確保稽核紀錄能對應到一個人 |
| 帳號只能停用、不能刪除 | 避免同一個名稱日後換人使用，讓稽核紀錄失真 |
| 帳號名稱不能有 `:` | 無法假冒 `system:vee-engine` 這類系統身分 |
| 登入 12 小時過期；5 分鐘內失敗 5 次暫停登入 | 降低被盜用與猜密碼的風險。次數記在單一程序的記憶體中 |
| 至少保留一個啟用中的管理員 | 避免把自己鎖在門外 |

登入、帳號變更、設定變更、月結與重置資料都寫入 `security_log`。它和稽核表一樣唯寫不可變，而且重置資料不會清除。

---

## 2. 首次設定引導

「開始使用」分頁帶領操作員與管理員完成四個步驟：匯入資料、設定電錶、填寫台電契約、匯入假日。

`GET /api/setup` 每次都**從資料本身判斷**每一步是否完成，例如有沒有電錶缺少位置或額定 kW、資料涵蓋的年份有沒有行事曆，而不是記住「按過下一步」。所以之後新增電錶或跨年度時，步驟會重新出現。除了匯入以外，其他步驟可以略過（`setup_skips`）。

儲存電錶上下層時，會拒絕繞回自己的關係，並立刻回報分錶加總約為總錶的百分之幾，填錯可以馬上發現。

---

## 3. 各電錶的規則

`vee/rules.py` 把全域預設值和單一電錶的設定合併：

```python
def load_rules(db: Session, meter_id: str) -> Rules:
    rated = db.get(Meter, meter_id).max_rated_kw or math.inf
    return Rules(rated_kw=rated).override(overrides(db.get(MeterRules, meter_id)))
```

額定功率未知時視為無限大，等於略過超限檢查。可調整的項目有額定 kW、凍結值筆數（0 表示不檢查）、尖峰倍數、kWh 容許倍數與線性內插上限。

儲存規則時，`revalidate()` 會重新判斷這顆電錶的既有資料：

| 原本 | 用新規則判斷 | 結果 |
|---|---|---|
| 正常 | 可疑 | 變成未處理 |
| 未處理或推估 | 正常 | 恢復讀值 |
| 異常 | 換成另一種異常 | 只更新異常位元 |
| 人工決定過、補傳比對中或決定保留、已月結 | 任何改變 | **不變**，計為受保護 |

變更都經過 `apply_change()`，以 `REVALIDATE` 寫入稽核。「預覽影響」執行的是**同一段程式**，最後 rollback，所以預覽的數字就是儲存後的結果。

---

## 4. 假日行事曆

`calendar_days` 只保存例外：平日放假，或週末上班。其他日子依星期判斷，見 `DayTypes.is_day_off()`。

- 可以匯入人事行政總處的辦公日曆表，或單獨新增廠休、補班日。匯入會取代檔案涵蓋期間的設定。
- 它影響同類日推估、斷線分攤的形狀，以及總分錶平衡的基準。
- 修改後不會自動重算已推估的值；總分錶平衡是即時計算，會立刻反映。
- 電費試算使用另一份台電離峰日（見 [07](07-Reports-Closing-and-Billing)）。

---

## 5. 資料庫與結構升級

本機開發預設使用 SQLite；設定 `EMS_DATABASE_URL` 就能改用 PostgreSQL，同一套測試兩種都能跑。

後端每次啟動都會執行 `migrate()`，用 Alembic 把資料庫升級到程式需要的版本，既有資料會保留：

- **資料庫比程式新**：拒絕啟動，避免舊程式寫壞新結構。
- **多個程序同時啟動**：PostgreSQL 以 advisory lock 確保只有一個在升級。
- **SQLite 的特例**：SQLite 改表是「複製再刪除」，會連帶失去不可變 trigger，所以升級後會重新建立。

修改 `models.py` 的資料表後，要一起加上 `backend/migrations/versions/` 的升級檔，否則 `tests/test_migrations.py` 會失敗。已經發佈的升級檔不要再修改；沒有降版功能，要退回請還原備份。

---

## 6. 部署

```mermaid
flowchart LR
    U["瀏覽器"] -->|"HTTPS"| W["web · Caddy<br/>前端頁面、HTTPS 憑證"]
    W -->|"/api"| A["api · FastAPI<br/>單一程序"]
    A --> D[("db · PostgreSQL 17<br/>不對外開放")]
    F["匯入資料夾"] --> A
    A -->|"SMTP"| M["寄信主機"]
```

| 方式 | 適合 |
|---|---|
| 本機兩個終端機（`uvicorn` + `npm run dev`） | 開發 |
| `docker compose up -d --build` | 自己的主機或客戶機房 |
| `deploy/gcp.sh` | 沒有主機與網域時，用一個指令放上 Google Cloud 測試 |
| GitHub Codespaces | 不需要主機的臨時試用 |
| [線上示範](https://geeksajen.github.io/EMS-VEE-POC/demo/) | 只瀏覽畫面，不需要主機、登入或後端 |

`deploy/backup.sh` 與 `deploy/restore.sh` 負責備份與還原。備份預設和資料庫在同一台主機，請另外複製一份。完整步驟見 [deploy/README.md](https://github.com/geeksajen/EMS-VEE-POC/blob/main/deploy/README.md)。

> [!NOTE]
> 後端設計為**單一程序**執行：監看資料夾的執行緒、匯入的互斥鎖和登入失敗次數都在程序內。要改成多程序，得先處理這三件事。

### 線上示範

GitHub Pages 只能放靜態檔案，所以官網的線上示範把 API 的回應預先存成檔案：

```mermaid
flowchart LR
    S["demo_snapshot.py<br/>模擬資料 + 真正的 API"] -->|"JSON、Excel"| D["website/demo/data/"]
    F["frontend<br/>npm run build:demo"] --> H["website/demo/"]
    D --> P["GitHub Pages"]
    H --> P
```

- [demo_snapshot.py][src-snapshot] 在暫存資料庫走一次月結流程：11 月匯入、修正、送審、核准；12 月匯入後只處理一部分，留下待處理的異常、不平衡和補傳比對。時鐘固定在 2026 年 12 月 15 日，所以每次產生的內容都相同。
- 前端以 `--mode demo` 編譯時，`api.ts` 的 `request()` 會改用 [demo.ts][src-demo] 讀檔。異常與稽核的篩選在瀏覽器裡做；上傳與修改一律拒絕。
- 數字全部由真正的後端算出，示範版沒有另一份計算程式。代價是新增查詢 API 時，要記得加進 `demo_snapshot.py`。
- 如果規則改變後示範資料少了待處理的異常或已鎖定的月份，`check()` 會讓部署失敗，網站維持上一版。

---

## 📌 重點回顧

1. **身分由登入決定**，權限在後端檢查，帳號只停用不刪除。
2. **設定引導**從資料本身判斷缺什麼，不是記錄按過的步驟。
3. **修改規則會重新判斷既有資料**，但不會動到人工決定與已月結的資料；預覽和儲存執行同一段程式。
4. **資料庫啟動時自動升級**，舊程式會拒絕使用較新的資料庫。
5. **一份 Docker Compose 設定**適用於雲端與客戶機房。

### 🧠 自我檢測

<details>
<summary>Q1：為什麼「預覽影響」要真的執行一次再 rollback，而不是另外寫一段估算？</summary>

兩段程式遲早會不一致。用同一段程式執行再取消，預覽的結果就保證和儲存後相同。
</details>

<details>
<summary>Q2：員工離職後，為什麼不直接刪除帳號？</summary>

稽核紀錄用帳號名稱指出操作人。刪除後，同名帳號可能發給另一個人，過去的紀錄就會看起來像是新的人做的。停用可以立刻登出對方，又保留紀錄的意義。
</details>

---

**⬅ 上一章** [07 · 平衡、月報、月結與電費](07-Reports-Closing-and-Billing) ｜ [🏠 Home](Home)

[src-auth]: https://github.com/geeksajen/EMS-VEE-POC/tree/main/backend/app/auth
[src-settings]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/settings.py
[src-setup]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/setup.py
[src-rules]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/vee/rules.py
[src-daytypes]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/vee/day_types.py
[src-migrate]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/migrate.py
[src-snapshot]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/demo_snapshot.py
[src-demo]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/frontend/src/demo.ts
[src-compose]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/compose.yaml
