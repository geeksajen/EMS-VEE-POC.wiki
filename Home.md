# EMS VEE POC 技術 Wiki

> 用一個能在本機跑起來的小專案，系統性地學會「EMS 電錶資料清洗（VEE）」，並回顧這個專案的架構。

這套 Wiki 的每一個概念都會對應到本專案中**真實存在**的檔名、函式、資料表欄位與程式碼片段。建議一邊閱讀、一邊把專案跑起來對照（啟動方式見 [README](https://github.com/geeksajen/EMS-VEE-POC#本機啟動)）。

---

## 專案背景

能源管理系統（EMS, Energy Management System）每 15 分鐘從電錶收到一筆讀值，這些資料後續會用在：

- **電費分攤與需量管理**：每個部門、每台設備用了多少電，最高需量出現在什麼時候。
- **ISO 50001 能源績效**：能源基線（EnB）與能源績效指標（EnPI）都以這些資料為基礎。
- **溫室氣體盤查**：範疇二（外購電力）的排放量 = 用電量 × 電力排放係數。

但現場的原始資料**從來不完美**：通訊斷線造成缺值、閘道器當機讓數值凍結、換表讓累積電度歸零、CT（比流器）倍率設錯讓數值暴增……。直接拿原始資料計算，報表就會出錯；但若「順手」改掉資料，又會失去稽核追溯性。

**VEE（Validation · Estimation · Editing，驗證 · 推估 · 編輯）** 是電力業界處理這個問題的標準流程。本專案實作了一套完整、可稽核的 VEE 迴圈，並延伸到檔案匯入、月報、月結與部署：

| 項目 | 內容 |
|---|---|
| 後端 | FastAPI + SQLAlchemy 2.0 + Pydantic 2 + Alembic；開發用 SQLite，部署用 PostgreSQL |
| 前端 | React 18 + TypeScript + Vite + Tailwind CSS v4 + ECharts 5 |
| 模擬資料 | 3 顆電錶 × 2 指標 × 7 天 × 96 區間 = **4,032** 個 15 分鐘區間 |
| 埋入異常 | 5 種情境 → 驗證後 **52** 個區間被標記，合併成 **7** 件異常事件 |
| 核心資料表 | `meters`、`telemetry_raw`、`telemetry_effective`、`telemetry_audit_log` |

---

## 端到端資料流

下圖是 VEE 核心從原始資料到前端畫面的完整路徑。實線是資料流，虛線是「僅供對照」的讀取。

```mermaid
flowchart LR
    subgraph SRC["① 資料來源"]
        SEED["seed_data.py · seed()<br/>模擬資料，埋入 5 種異常"]
        IMP["healthcheck/importer.py<br/>手動或自動匯入的檔案"]
    end

    subgraph LAND["② 落地層（唯寫不可變）"]
        RAW[("telemetry_raw<br/>kWh 累積暫存器 / kW")]
    end

    subgraph ENGINE["③ VEE 引擎 backend/app/vee/"]
        SER["series.py<br/>derive_raw_series()<br/>15 分鐘網格 + kWh 差分"]
        VAL["validation.py<br/>run_validation() · evaluate()"]
        EST["estimation.py<br/>run_auto_estimation()"]
        EDT["editing.py<br/>apply_edit()"]
        LED["ledger.py<br/>apply_change()<br/>唯一寫入路徑"]
    end

    subgraph GOLD["④ 生效層 / 稽核層"]
        EFF[("telemetry_effective<br/>Golden Record")]
        AUD[("telemetry_audit_log<br/>唯寫不可變")]
    end

    subgraph SVC["⑤ FastAPI · api.py"]
        REST["REST 端點<br/>telemetry · exceptions · kpi<br/>audit · edits · vee/estimate"]
    end

    subgraph USE["⑦ 使用整理後的資料"]
        REPORT["月報 · 月結 · 電費試算<br/>總分錶平衡 · CSV 匯出"]
    end

    subgraph WEB["⑥ React + ECharts"]
        APP["App.tsx<br/>ExceptionQueue · TimeSeriesChart<br/>EditDialog · AuditDrawer"]
    end

    SEED -->|"append"| RAW
    IMP -->|"append"| RAW
    RAW --> SER --> VAL
    VAL -->|"INSERT v1<br/>RAW_VALID / FAILED_UNRESOLVED"| EFF
    EFF -->|"讀取未解決區段"| EST
    EST --> LED
    EDT --> LED
    LED -->|"UPDATE，version + 1"| EFF
    LED -->|"每點 INSERT 一列"| AUD
    EFF --> REST
    EFF --> REPORT
    AUD --> REST
    RAW -.->|"原始值對照"| REST
    REST <-->|"JSON"| APP
    APP -->|"POST /api/edits<br/>reason_code + comment"| EDT
```

用一句話描述：**原始資料只進不改 → 驗證後建立「每 15 分鐘恰好一列」的生效表 → 推估與人工編輯都只能透過 `apply_change()` 修改生效表，並同步留下稽核紀錄 → 前端把原始值、生效值、稽核歷史並排呈現給覆核人員。**

---

## 學習地圖

| 章節 | 你會學到 | 主要對應程式碼 |
|---|---|---|
| [01 · EMS 資料清洗基礎](01-EMS-Data-Cleaning-Basics) | EMS 時序資料與商業資料清洗的差異、kWh 與 kW 的物理特性、15 分鐘網格與 UTC、物理邊界驗證 | `series.py`、`config.py`、`models.py` 的 `UTCDateTime` |
| [02 · VEE 流程與架構](02-VEE-Workflow-and-Architecture) | VEE 標準流程、`vee_status` 狀態機、資料庫 Schema（ER 圖）、Raw / Golden Record 分層 | `models.py`、`ledger.py`、`schema_postgres.sql` |
| [03 · 異常型態與偵測](03-Anomaly-Patterns-and-Detection) | 歸零、斷線尖峰、凍結值、超限值的成因與偵測、`quality_code` 位元遮罩 | `validation.py` 的 `evaluate()`、`quality.py`、`seed_data.py` |
| [04 · 推估與稽核軌跡](04-Estimation-and-Audit-Trail) | 線性內插 vs 同類日平均、能量守恆陷阱、人工編輯流程、稽核在 ISO 50001 / 碳盤查的價值 | `estimation.py`、`editing.py`、`schemas.py` 的 `EditRequest` |
| [05 · UI 設計與未來發展](05-UI-Design-and-Next-Steps) | 異常佇列、ECharts 多圖層與框選、稽核抽屜的 UX 設計；往商業級 EMS 演進的方向 | `frontend/src/components/*`、`reporting.py` |
| [06 · 資料匯入與補傳](06-Import-and-Backfill) | 欄位對應、資料體檢、補傳資料與既有值的合併、自動匯入與通知 | `healthcheck/`、`conflicts.py`、`automation/` |
| [07 · 平衡、月報、月結與電費](07-Reports-Closing-and-Billing) | 總分錶平衡、月報核對、第二人核准與鎖定、台電時間電價試算 | `vee/balance.py`、`reports/`、`vee/freeze.py`、`billing/` |
| [08 · 平台管理與部署](08-Platform-and-Operations) | 角色與稽核身分、各電錶的規則、假日行事曆、資料庫升級、部署 | `auth/`、`settings.py`、`setup.py`、`migrate.py` |

> [!TIP]
> **建議閱讀順序**：01 → 02 建立概念與全貌；03 → 04 是演算法核心，最好搭配程式碼一起看；05 回到使用者介面；06 → 08 說明資料如何進出系統，以及如何管理與部署。想先看看系統的樣子，可以打開[線上示範](https://geeksajen.github.io/EMS-VEE-POC/demo/)；只想知道畫面怎麼操作，請看[使用手冊](https://geeksajen.github.io/EMS-VEE-POC/manual.html)。

---

## 五個核心設計原則

整個專案可以濃縮成五條原則，後續各章都會反覆出現：

| # | 原則 | 在程式碼中的落實 |
|---|---|---|
| 1 | **原始資料不可變** | `telemetry_raw` 有 `BEFORE UPDATE / DELETE` trigger（`models.py` 的 `append_only_ddl()`），重送資料以新的 `ingested_at` 追加 |
| 2 | **Golden Record 是完整網格** | `telemetry_effective` 每個 (電錶, 指標, 15 分鐘) 恰好一列，**連沒收到資料的區間也有一列** |
| 3 | **可疑值絕不冒充可用資料** | 驗證失敗的區間 `vee_status = FAILED_UNRESOLVED` 且 `value = NULL`（`_insert_new()`） |
| 4 | **唯一寫入路徑** | 所有對生效表的修改都經過 `ledger.apply_change()`：`version + 1`，並寫一列稽核；已月結的月份由 `freeze.py` 擋下 |
| 5 | **每次變更都要有理由** | `reason_code` + `comment`（至少 3 字）必填，由 `schemas.EditRequest` 強制檢查；操作人由登入身分決定 |

---

## 實際執行結果（對照用）

以下數字是在本機以 `seed()` → `run_validation()` → `run_auto_estimation()` 實際跑出的結果。Mock 資料的時間視窗是「到今天當地午夜為止的 7 天」，所以**日期會隨執行日期變動，但筆數固定**（`tests/test_vee.py` 會檢查）。

| 階段 | 結果 |
|---|---|
| `seed()` | 寫入 4,015 筆原始資料（4,035 筆應有 − 20 筆斷線缺值） |
| `run_validation()` | `{'series': 6, 'inserted': 4032, 'flagged': 52}` |
| 驗證後 KPI | 資料完整率 **98.71%**、原始到達率 99.50%、待處理異常 **7 件 / 52 個區間** |
| `run_auto_estimation()` | `{'runs': 7, 'allocated_points': 12, 'linear_points': 7, 'like_day_points': 33, 'skipped_points': 0}` |
| 推估後 KPI | 資料完整率 **100%**、推估資料佔比 **1.29%**、原始到達率仍為 99.50% |

> [!NOTE]
> 推估後「完整率」變成 100%，但「原始到達率」仍是 99.50%。這是刻意的設計：`MISSING` 位元在推估後**仍保留**在 `quality_code` 裡，報表永遠能分辨「真的收到」和「補出來的」。詳見 [03 · quality_code](03-Anomaly-Patterns-and-Detection#2-quality_code位元遮罩設計)。

---

## 程式碼地圖

| 檔案 | 角色 | 相關章節 |
|---|---|---|
| `backend/seed_data.py` | Mock 資料產生器：負載曲線 + 埋入異常 | [03](03-Anomaly-Patterns-and-Detection) |
| `backend/app/config.py` | VEE 規則參數的預設值（門檻、推估上限）與環境變數 | [01](01-EMS-Data-Cleaning-Basics)、[03](03-Anomaly-Patterns-and-Detection) |
| `backend/app/models.py` | 所有資料表 + 不可變 trigger + `UTCDateTime` | [02](02-VEE-Workflow-and-Architecture) |
| `backend/app/quality.py` | `Quality` 位元遮罩、`VeeStatus`、reason codes | [03](03-Anomaly-Patterns-and-Detection) |
| `backend/app/vee/series.py` | 時間網格、kWh 累積值 → 區間電量 | [01](01-EMS-Data-Cleaning-Basics) |
| `backend/app/vee/validation.py` | **V**：缺值 / 負差分 / 尖峰 / 凍結 / 超額定 | [03](03-Anomaly-Patterns-and-Detection) |
| `backend/app/vee/estimation.py` | **E**：線性內插、同類日平均 | [04](04-Estimation-and-Audit-Trail) |
| `backend/app/vee/allocation.py` | **E**：斷線期間依電錶總量分攤 | [04](04-Estimation-and-Audit-Trail) |
| `backend/app/vee/editing.py` | **E**：核准原始值、套用推估、依總量分攤、手動覆寫 / 係數 | [04](04-Estimation-and-Audit-Trail) |
| `backend/app/vee/ledger.py` | 生效表唯一寫入路徑 | [02](02-VEE-Workflow-and-Architecture)、[04](04-Estimation-and-Audit-Trail) |
| `backend/app/vee/reporting.py` | KPI、異常事件合併 | [05](05-UI-Design-and-Next-Steps) |
| `backend/app/vee/balance.py` | 總分錶平衡 | [07](07-Reports-Closing-and-Billing) |
| `backend/app/vee/freeze.py` | 月結鎖定的防線 | [07](07-Reports-Closing-and-Billing) |
| `backend/app/vee/rules.py`、`day_types.py` | 各電錶的門檻、上班日與放假日 | [08](08-Platform-and-Operations) |
| `backend/app/healthcheck/` | 欄位對應、解析、體檢、匯入 | [06](06-Import-and-Backfill) |
| `backend/app/conflicts.py` | 補傳比對 | [06](06-Import-and-Backfill) |
| `backend/app/automation/` | 監看匯入資料夾、通知與寄信 | [06](06-Import-and-Backfill) |
| `backend/app/reports/`、`billing/` | 月報、月結、Excel、電費試算 | [07](07-Reports-Closing-and-Billing) |
| `backend/app/auth/`、`settings.py`、`setup.py` | 登入與角色、設定、首次設定引導 | [08](08-Platform-and-Operations) |
| `backend/app/migrate.py`、`backend/migrations/` | 資料庫結構升級 | [08](08-Platform-and-Operations) |
| `backend/demo_snapshot.py`、`frontend/src/demo.ts` | 官網線上示範：把 API 的回應存成檔案給前端讀 | [08](08-Platform-and-Operations) |
| `backend/schema_postgres.sql` | 核心資料表的 TimescaleDB 設計參考（不會被執行） | [02](02-VEE-Workflow-and-Architecture)、[05](05-UI-Design-and-Next-Steps) |
| `frontend/src/components/*` | KpiBar、ExceptionQueue、TimeSeriesChart、EditToolbar、EditDialog、AuditDrawer | [05](05-UI-Design-and-Next-Steps) |

---

## 術語速查

| 術語 | 說明 |
|---|---|
| **VEE** | Validation, Estimation, Editing。源自電力公司的電錶資料管理（MDM）實務 |
| **Golden Record** | 經過清洗、目前「被採信」的唯一版本資料；本專案為 `telemetry_effective` |
| **累積電度暫存器（Register）** | 電錶內只增不減的 kWh 計數器，本專案的 `kWh_import` 原始值 |
| **區間電量（Interval Energy）** | 一個 15 分鐘區間內用掉的 kWh，等於兩次暫存器讀值相減 |
| **需量（Demand）** | 用電功率 kW；計費常看「15 分鐘平均需量」的最大值 |
| **額定容量（Rating）** | 設備或迴路能承受的最大功率，本專案為 `meters.max_rated_kw` |
| **CT（比流器）倍率** | 二次側電流換算一次側的倍數，例如 800/5 = 160；設錯會讓所有讀值等比例偏差 |
| **同類日（Like Day）** | 與目標日同為平日或同為假日的參考日 |
| **Backfill（延遲補傳）** | 斷線恢復後，閘道器把暫存的歷史資料補送上來 |
| **Period Lock（關帳鎖定）** | 某期間資料定稿後禁止再修改，以確保已出帳 / 已申報的數字不變；本專案稱為「月結鎖定」 |
| **總分錶平衡（Sum Check）** | 比較總錶與分錶加總，找出單一電錶看不出的錯誤 |

---

## 如何發布到 GitHub Wiki

修改 `wiki/` 並推上 `main` 後，GitHub Actions（[wiki.yml](https://github.com/geeksajen/EMS-VEE-POC/blob/main/.github/workflows/wiki.yml)）會自動發布，也可以在 repo 的 **Actions** 分頁手動執行 **Publish wiki to GitHub Wiki**。

- **只修改 `wiki/`。** 直接在 GitHub Wiki 上修改同名頁面，下次發布時會被覆蓋。
- **刪除或改名的頁面**不會自動從 GitHub Wiki 移除，要在 Wiki 上手動刪除。
- GitHub Wiki 是獨立的 Git repository（`<repo>.wiki.git`）。換到新的 repo 時，要先在 **Settings → General → Features** 勾選 **Wikis**，並在 **Wiki** 分頁建立任一頁面。

本資料夾的頁面之間使用**相對 `.md` 連結**，在 VS Code 預覽與 GitHub repo 瀏覽時都能直接跳轉。但 **GitHub Wiki 會把 `.md` 結尾的連結導向原始 Markdown 檔（raw.githubusercontent.com），而不是渲染後的頁面**（2026-12-19 實測），所以發布流程會把 Wiki 那份的內部連結改成不帶副檔名。

原始碼連結使用指向 `main` 分支的完整 GitHub URL，不受上述轉換影響，在 Wiki 中也能直接開啟。

---

**下一章 ➡** [01 · EMS 資料清洗基礎](01-EMS-Data-Cleaning-Basics)
