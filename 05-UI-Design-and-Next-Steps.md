[🏠 Home](Home) › **05 · UI 設計與未來發展**

# 05 · UI 設計與未來發展

> **本章目標**：解析前端覆核後台的 UX 設計重點（異常佇列、ECharts 多圖層疊加與框選、編輯對話框、稽核抽屜）；並回顧這個 POC 走向商業級 EMS 已完成的改造，以及還沒做的事。
>
> **對應程式碼**：[`App.tsx`][src-app]、[`ExceptionQueue.tsx`][src-queue]、[`TimeSeriesChart.tsx`][src-chart]、[`EditToolbar.tsx`][src-toolbar]、[`EditDialog.tsx`][src-dialog]、[`AuditDrawer.tsx`][src-audit]、[`KpiBar.tsx`][src-kpi]、[`theme.ts`][src-theme]、[`reporting.py`][src-reporting]

---

## 1. 畫面配置與元件關係

登入後，頂部是功能分頁：

| 分頁 | 內容 | 誰看得到 | 詳見 |
|---|---|---|---|
| 開始使用 | 首次設定引導，四步驟都完成或略過後自動收起 | 操作員、管理員 | [08](08-Platform-and-Operations) |
| VEE 覆核 | 異常佇列、時序圖、編輯與稽核；左側可切換到「總分錶平衡」 | 所有人 | 本章、[07](07-Reports-Closing-and-Billing) |
| 補傳比對 | 補傳資料與現有值不一致的區間 | 所有人（操作員以上可決定） | [06](06-Import-and-Backfill) |
| 資料體檢 | 上傳檔案、診斷、匯入 | 所有人（操作員以上可上傳） | [06](06-Import-and-Backfill) |
| 月報與匯出 | 月報、電費試算、月結、下載 | 所有人 | [07](07-Reports-Closing-and-Billing) |
| 設定 | 電錶、規則、契約、行事曆、自動匯入 | 所有人（只有管理員可修改） | [08](08-Platform-and-Operations) |
| 使用者 | 帳號管理 | 管理員 | [08](08-Platform-and-Operations) |

本章說明最核心的「VEE 覆核」。它的配置如下（`App.tsx` 的主區塊為 `grid-cols-[340px_minmax(0,1fr)]`）：

```text
+------------------------------------------------------------------------+
| Header : tabs | Validate | Auto-estimate | Reset | Theme | Account     |
+------------------------------------------------------------------------+
| KpiBar : [Scope] [Completeness] [Estimated] [Edited] [Unresolved]      |
+-------------------+----------------------------------------------------+
| Points | Balance  | Chart toolbar: meter | kW / kWh | layers | brush   |
| ExceptionQueue    +----------------------------------------------------+
|  toggles, filters |                                                    |
|  event cards      |            TimeSeriesChart (ECharts)               |
|  ...              |                                                    |
|                   +----------------------------------------------------+
|                   | EditToolbar: selection summary | actions           |
+-------------------+----------------------------------------------------+
     EditDialog = modal                AuditDrawer = slides in from right
```

覆核頁的共享狀態集中在 `App.tsx`，子元件只透過 props 與 callback 溝通：

```mermaid
flowchart LR
    subgraph STATE["App.tsx 狀態"]
        S1["selection<br/>選取區間"]
        S2["focus<br/>縮放視窗"]
        S3["layers · brushMode"]
        S4["refreshKey<br/>操作後重新載入"]
    end

    Q["ExceptionQueue"] -->|"onPick → focusOn()"| S1
    Q -->|"onPick → focusOn()"| S2
    CH["TimeSeriesChart"] -->|"onSelect"| S1
    S1 --> CH
    S2 --> CH
    S3 --> CH
    S1 --> TB["EditToolbar"]
    TB -->|"onAction"| DLG["EditDialog"]
    DLG -->|"onSubmit → api.edit()"| S4
    S4 -->|"重新抓資料"| Q
    S4 -->|"重新抓資料"| CH
    S4 -->|"重新抓資料"| KPI["KpiBar"]
    AD["AuditDrawer"] -->|"onFocus → focusOn()"| S2
```

一次典型的覆核操作是一個閉環：**看 KPI → 點佇列事件 → 圖表自動聚焦並選取 → 比對原始與生效值 → 選擇動作 → 填理由送出 → 稽核抽屜確認 → 跳回圖上**。

---

## 2. 異常佇列（ExceptionQueue）

### 2.1 以「事件」而非「資料點」為處理單位

驗證後有 52 個異常區間，但覆核人員看到的是 **7 件事件**。合併發生在後端 `reporting.py` 的 `build_events()`：同一條序列上**時間連續、狀態相同**的點會被合併成一件事件。

```python
    for r in db.scalars(stmt):
        contiguous = (
            cur is not None
            and cur["meter_id"] == r.meter_id
            and cur["metric_type"] == r.metric_type
            and cur["status"] == r.vee_status
            and r.time - cur["end"] == INTERVAL
        )
        if contiguous:
            cur["end"] = r.time
            cur["codes"].append(r.quality_code)
        else:
            close()
            cur = dict(meter_id=r.meter_id, metric_type=r.metric_type, status=r.vee_status,
                       start=r.time, end=r.time, codes=[r.quality_code])
    close()

    order = {VeeStatus.FAILED_UNRESOLVED.value: 0, VeeStatus.ESTIMATED.value: 1}
    events.sort(key=lambda e: (order.get(e.vee_status, 2), -e.start_time.timestamp()))
```

| 設計 | 效果 |
|---|---|
| 連續區間合併 | 一次斷線 = 一件事件，而不是 9 張卡片 |
| 未解決優先、再依時間新到舊 | 最需要處理、最新發生的排在最上面 |
| 佇列同時包含 `ESTIMATED` | 自動推估的結果仍需人工確認，以橘色卡片留在佇列中 |
| 事件 ID = `meter\|metric\|start\|status` | 狀態改變後會變成新事件，前端選取狀態自然重置 |

### 2.2 卡片資訊設計

每張卡片回答覆核人員的四個問題：

| 問題 | 卡片上的資訊 | 來源 |
|---|---|---|
| 嚴重嗎？ | ▲ 未解決 / ◆ 推估（顏色 + 圖示 + 文字） | `vee_status` |
| 影響多大？ | 「2 時 15 分 · 9 筆」 | `durationLabel(point_count)` |
| 哪顆電錶、什麼時候？ | 電錶名稱、指標、時間範圍 | `meter_name`、`fmtRange()` |
| 什麼問題、怎麼處理的？ | 異常 chip（缺值、斷線恢復尖峰…）+「→ 同類日平均」處理 chip | `anomalies`、`methods` |

上方的篩選列可依狀態（toggle）、電錶、指標、異常類型過濾，對應 `GET /api/exceptions?meter_id=&metric_type=&anomaly=&status=`。

### 2.3 點一下就聚焦

點擊卡片會呼叫 `App.tsx` 的 `focusOn()`：切換到該電錶與指標、**自動選取事件區間**，並把圖表縮放到事件**前後各 24 小時**：

```tsx
  const focusOn = useCallback((m: string, mt: MetricType, start: string, end: string) => {
    setMeterId(m);
    setMetric(mt);
    setSelection({ start, end });
    setFocus({ start: new Date(start).getTime() - DAY, end: new Date(end).getTime() + DAY, key: Date.now() });
  }, []);
```

> [!TIP]
> **前後 24 小時是刻意的選擇。** 判斷一段資料是否異常，最好的參考就是「昨天同一時間長什麼樣子」。前後各一天的視窗讓覆核人員一眼看到相鄰兩天的負載型態，不用自己拖曳縮放。選取區間已經自動設定好，可以直接按下方的動作按鈕。

---

## 3. ECharts 多圖層疊加（TimeSeriesChart）

### 3.1 圖層設計

這張圖的核心任務是讓人**同時看到「電錶說了什麼」和「我們相信什麼」**。`TimeSeriesChart.tsx` 把一條序列拆成多個 ECharts series 疊加：

| 圖層開關（`Layers`） | series `id` | 型態 | 視覺 | 目的 |
|---|---|---|---|---|
| 原始資料 `raw` | `raw` | line | 灰色虛線 | 電錶原本回報的值 |
| 當前生效 `effective` | `eff-RAW_VALID`、`eff-ESTIMATED`、`eff-EDITED` | line × 3 | 藍 / 橘 / 紫實線，非正常點加圓點 | 目前採信的值，顏色表示來源 |
| 未解決異常 `unresolved` | `failed-area` | markArea | 淡紅色底 | 標出未解決區段，**包含沒有數值可畫的缺值** |
| 未解決異常 `unresolved` | `failed-points` | scatter ▲ | 紅色三角形，畫在原始值位置 | 指出可疑的原始讀值 |
| 未解決異常 `unresolved` | `out-of-scale` | scatter pin | 釘在 y 軸上下緣 +「↑ / ↓ 原始 xxx」 | 極端值不會把整張圖壓扁 |
| 額定上限 `limit` | `limit` | markLine | 紅色虛線 | 超限判斷的視覺參考 |
| （永遠顯示） | `selection` | markArea | 靛色框 | 目前選取的區間 |

工具列的圖層開關用刪除線表示關閉狀態，每個開關旁有對應的線型樣本，等於內建圖例（因此 ECharts 原生 legend 設為 `show: false`）。

### 3.2 讓不同狀態的線段接得起來

生效值依狀態拆成三條 series，但這會造成一個問題：狀態切換處會斷開。解法是**每條 series 都把相鄰的點也畫進來**：

```tsx
          // include the neighbouring point so each coloured run joins the line around it
          data: points.map((p, i) => {
            const on =
              p.vee_status === status ||
              points[i - 1]?.vee_status === status ||
              points[i + 1]?.vee_status === status;
            return [times[i], on && p.value !== null ? p.value : null];
          }),
```

搭配 `connectNulls: false`，結果就是一條連續的線，在推估區段變成橘色、編輯區段變成紫色，而 `FAILED_UNRESOLVED`（`value = NULL`）的地方會真的斷開，並由淡紅色底標示。

### 3.3 穩健的 y 軸：不讓 −483,709 壓扁整張圖

HVAC 換表的差分是 −483,709 kWh，而正常值只有 50 kWh 左右。如果 y 軸直接用最大 / 最小值，正常曲線會被壓成一條直線。`computeScale()` 用 **P95 分位數**決定合理的刻度範圍：

```tsx
/** Robust y-range so a -480 000 kWh rollover doesn't flatten the whole chart. */
function computeScale(points: TelemetryPoint[], limit: number | null) {
  const eff = points.map((p) => p.value).filter((v): v is number => v !== null);
  const raw = points.map((p) => p.raw_value).filter((v): v is number => v !== null);
  const ref = quantile([...(eff.length ? eff : raw)].sort((a, b) => a - b), 0.95) || 1;
  const hiCap = Math.max(5 * ref, (limit ?? 0) * 1.6);
  const loCap = -0.5 * ref;
  const inScale = (v: number) => v >= loCap && v <= hiCap;
  ...
}
```

超出範圍的原始值不會消失，而是以 `out-of-scale` 圖釘釘在圖表邊緣，並標上真實數值。**資訊不丟失，但也不干擾閱讀**。

### 3.4 框選與點選

| 操作 | 實作 | 結果 |
|---|---|---|
| 點擊資料點 | `chart.getZr().on("click")`，以像素反推時間並吸附到最近的 15 分鐘格點 | 選取單一區間 |
| Shift + 點擊 | 取現有選取與新點的最小 / 最大時間 | 延伸選取範圍 |
| 開啟「⬚ 框選」後拖曳 | ECharts `brush`（`brushType: "lineX"`），`brushEnd` 事件 | 選取拖曳範圍內所有格點 |

框選完成後，程式會把範圍**吸附到實際存在的資料點**，然後清掉 ECharts 的 brush 框，改由 `selection` markArea 統一呈現：

```tsx
    chart.on("brushEnd", (params: unknown) => {
      const areas = (params as { areas?: { coordRange: [number, number] }[] }).areas;
      const range = areas?.[0]?.coordRange;
      if (!range) return;
      const { points: pts, times: ts, onSelect: cb } = latest.current;
      const idx = ts.map((t, i) => [t, i] as const).filter(([t]) => t >= range[0] && t <= range[1]);
      chart.dispatchAction({ type: "brush", areas: [] });
      if (!idx.length) return cb(null);
      cb({ start: pts[idx[0][1]].time, end: pts[idx[idx.length - 1][1]].time });
    });
```

> [!NOTE]
> **為什麼用 `latest.current`？** ECharts 的事件處理器只在元件初始化時註冊一次（`useEffect(..., [])`），如果直接引用 props，會一直拿到第一次 render 時的舊值（stale closure）。把最新的 `points`、`onSelect`、`brushMode` 存進 `useRef`，處理器就能永遠讀到最新狀態。

### 3.5 其他細節

- **縮放保持**：`zoomRef` 記住使用者目前的縮放範圍；只有 `focus.key` 改變（例如點了新事件）時才會覆蓋。重新整理資料後畫面不會跳回全覽。
- **Tooltip 一次看完一個區間的全貌**：原始值、電度暫存器讀數（kWh）、生效值、狀態、品質旗標（中文）、版本號。
- **顏色不是唯一線索**：`theme.ts` 的配色經過色覺辨識（CVD）與對比度驗證，而且每個狀態都同時有圖示：● 正常、◆ 推估、✎ 人工編輯、▲ 未解決。`theme.ts` 的註解寫道：*Colour always ships with a text label / icon; it is never the only cue.*
- **單位與額定**：電錶沒有填額定功率時，不會畫出額定上限。
- **深色模式**：`STATUS_COLORS` 分別定義 `light` / `dark` 兩組色票，切換時保存在 localStorage。

---

## 4. 編輯工具列與編輯對話框

### 4.1 EditToolbar：先確認選了什麼

選取區間後，工具列會顯示「已選取 12/15 13:00 – 15:00 · 9 筆」，並依狀態統計（例如「▲ 未解決 9」）。動作按鈕在沒有選取時是停用的，「Σ 依電錶總量分攤」只在選取範圍包含 kWh 斷線時出現，檢視角色則不會看到按鈕；滑鼠移上去有說明（例如「誤判：將原始值改回 RAW_VALID」）。

### 4.2 EditDialog：讓每次修改都經過思考

| 設計 | 實作 | 目的 |
|---|---|---|
| 動作說明 | `DESCRIPTION[action]` | 送出前清楚知道這個動作會做什麼 |
| 逐點預覽表 | `preview()`：核准原始值與手動修改在前端即時計算；推估顯示「由引擎計算」 | 看到「原始值 / 目前生效值 / 新值」再決定 |
| reason_code 必選、**不預選** | 只顯示「建議：…（點擊套用）」 | 避免一路按 Enter 送出，強迫做出有意識的判斷 |
| comment 至少 3 字 | `canSubmit` 檢查 + 後端 `EditRequest` 再檢查一次 | 前端提升體驗、後端才是真正的防線 |
| 顯示操作人員 | 顯示登入者的名稱與帳號，不能修改 | 後端以登入身分寫入 `actor_id`，無法冒用他人 |
| 不可逆提醒 | 底部「所有變更將寫入 telemetry_audit_log，無法刪除。」 | 讓使用者意識到行為會被記錄 |
| 錯誤顯示 | `api.ts` 把 FastAPI 的 422 `detail` 轉成可讀訊息，顯示在對話框內 | 不必看瀏覽器主控台 |

建議 reason code 的設計在 `theme.ts` 有明確註解：

```ts
/** Suggested reason code per anomaly – shown as a hint, never pre-selected. */
export const SUGGESTED_REASON: Record<string, string> = {
  MISSING: "COMM_FAILURE",
  SPIKE: "COMM_FAILURE",
  NEGATIVE_DELTA: "METER_EXCHANGE",
  FLATLINE: "DEVICE_MALFUNCTION",
  OUT_OF_RANGE: "CT_RATIO_ERROR",
};
```

> [!IMPORTANT]
> **「建議但不預選」是稽核品質的關鍵。** 如果 reason code 預設就填好，大部分人會直接送出，稽核紀錄裡的理由就只是「系統預設值」，失去了意義。多點一下的成本很低，換來的是每一筆理由都經過人的確認。

---

## 5. 稽核抽屜（AuditDrawer）

點「🕘 查看歷史」會從右側滑出稽核時間軸：

| 設計 | 實作 | 效果 |
|---|---|---|
| 以「操作」為單位 | 依 `batch_id` 分組成 `Batch` | 一次框選 24 筆的編輯 = 一張卡片，而不是 24 張 |
| 時間軸 + 顏色 | `ACTION_COLOR`：自動推估橘、人工編輯與規則變更紫、人工核准與補傳更新藍 | 搭配動作名稱，分辨這次變更的性質 |
| 卡片內容 | 動作、時間、👤 actor、指標、範圍、reason_code + 中文、comment | 回答「誰、何時、為何、改了哪裡」 |
| 單筆直接顯示前後值 | `StatusTag` + 舊值 → 新值 + 版本 | 不用展開 |
| 多筆可展開明細 | 每點的舊值、新值、狀態圖示、版本 | 需要時才看細節 |
| 「在圖上查看」 | `onFocus` → `focusOn()` | 從歷史紀錄跳回圖表，形成閉環 |
| 範圍篩選 | 全部指標 / 目前指標、「僅顯示選取區間」 | 對應 `/api/audit?start=&end=` 的 `target_time` 過濾 |

```tsx
  const batches = useMemo<Batch[]>(() => {
    const map = new Map<string, AuditRecord[]>();
    for (const r of records) {
      const k = r.batch_id ?? `a${r.audit_id}`;
      if (!map.has(k)) map.set(k, []);
      map.get(k)!.push(r);
    }
    ...
  }, [records]);
```

---

## 6. KPI 列（KpiBar）

四個 KPI 由後端 `compute_kpi()` 計算，可切換「全部電錶」或「目前電錶」：

| KPI | 定義 | 驗證後 | 自動推估後 |
|---|---|---|---|
| 資料完整率 Completeness | (總區間 − `FAILED_UNRESOLVED`) / 總區間 | 98.71% | 100% |
| ↳ 原始到達率（副標） | (總區間 − 帶 `MISSING` 位元) / 總區間 | 99.50% | 99.50% |
| 推估資料佔比 Estimated | `ESTIMATED` / 總區間 | 0% | 1.29% |
| 人工編輯佔比 Edited | `EDITED` / 總區間 | 0% | 0% |
| 待處理異常 Unresolved | 只計 `FAILED_UNRESOLVED` 的事件數 | 7 件（52 區間） | 0 件 |

> [!WARNING]
> **完整率 100% ≠ 資料品質 100%。** 只看完整率，按一下「自動推估」就能讓它變成 100%。所以 KPI 列刻意把「推估佔比」「人工編輯佔比」放在完整率旁邊，副標再列出原始到達率。這三個數字一起看，才能回答「這份資料有多可信」。

---

## 7. UX 設計原則總結

| 原則 | 在本專案中的體現 |
|---|---|
| **以事件為處理單位** | 52 個點合併成 7 件事件；稽核依 `batch_id` 分組 |
| **原始與生效並列** | 灰色虛線（raw）與彩色實線（effective）疊在同一張圖 |
| **異常不能被看漏** | 缺值沒有點可畫，就用淡紅色底標示；極端值用圖釘標示 |
| **上下文就是證據** | 點事件自動帶出前後 24 小時 |
| **修改前先預覽** | EditDialog 的逐點預覽表 |
| **理由不能偷懶** | reason code 不預選、comment 必填 |
| **處處可追溯** | 稽核抽屜可跳回圖表、Tooltip 顯示版本號 |
| **不只靠顏色** | 每個狀態都有圖示 + 文字 |

---

## 8. 從 POC 走向商業級 EMS

這份 Wiki 的第一版列出四個改造方向。前三個已經完成，第四個完成了 PostgreSQL 的部分：

| 方向 | 解決的問題 | 狀態 | 實作 |
|---|---|---|---|
| ① 延遲補傳（Backfill） | 斷線恢復後補傳的資料被忽略 | 檔案匯入已完成；即時串流尚未支援 | `validate_imported_series()`、「補傳比對」，見 [06](06-Import-and-Backfill) |
| ② 總分錶平衡（Sum Check） | 單顆電錶看起來正常，但總表與分表對不起來 | 已完成 | `vee/balance.py`，見 [07](07-Reports-Closing-and-Billing) |
| ③ 關帳鎖定（Period Lock） | 已出帳、已申報的數字被事後修改 | 已完成 | `reports/closing.py`、`vee/freeze.py`，見 [07](07-Reports-Closing-and-Billing) |
| ④ PostgreSQL / TimescaleDB | SQLite 無法承受大量電錶與多年資料 | PostgreSQL 已完成；TimescaleDB 尚未採用 | `compose.yaml`、`migrations/`，見 [08](08-Platform-and-Operations) |

另外也完成了：依電錶總量分攤、各電錶的規則、假日行事曆、登入與角色、月報與電費試算、Excel 與任意欄位匯入、資料夾自動匯入與通知。

### 8.1 實作和當初構想的差別

| 主題 | 當初的構想 | 實際的做法 | 為什麼 |
|---|---|---|---|
| 總分錶平衡 | 每 15 分鐘比較，並新增 quality 位元 | 以「天」為單位即時計算，只保存人的判斷 | 單一區間雜訊太大；而且不平衡是多顆電錶之間的關係，不屬於任何一顆 |
| 關帳鎖定 | 在 `apply_change()` 開頭檢查 | 寫入前先查，再由 SQLAlchemy 的 `before_flush` 事件把關 | 新增區間（INSERT）不經過 `apply_change()`，也必須擋下 |
| 關帳後修正 | 記到當期的「前期調整」 | 管理員填寫原因解鎖，修正後重新送審與核准 | 流程較簡單，而且每個核准過的版本都保留 |
| 補傳衝突 | 放進異常佇列提醒重新確認 | 獨立的「補傳比對」分頁，並排顯示兩邊的值 | 要做的是二選一，和處理異常不同 |

### 8.2 還沒做的事

| 改進 | 說明 |
|---|---|
| 串流接入 | 以 MQTT / Kafka 接收即時資料，驗證改為增量串流處理；目前最接近的是每 20 秒檢查一次的匯入資料夾 |
| TimescaleDB | 自動分割、欄式壓縮與 continuous aggregate。主鍵已包含 `time`，`schema_postgres.sql` 有參考設計。以 1,000 顆電錶 × 2 指標計算，每年約 7,000 萬列（1,000 × 2 × 35,040） |
| 依異常類型限制動作 | 例如 `NEGATIVE_DELTA` 禁止「核准原始值」（見 [03](03-Anomaly-Patterns-and-Detection)） |
| kW / kWh 交叉驗證 | `kWh ≈ 平均 kW × 0.25`，矛盾時標記（見 [03 · 超限值](03-Anomaly-Patterns-and-Detection)） |
| 天氣正規化 | 空調負載以氣溫為自變數推估 |
| 單筆修改的第二人核准 | 目前只有月結需要第二人核准 |
| 規則版本與生效日期 | 規則變更會記錄人員、時間與內容，但一律套用到整段未鎖定的資料 |
| 帳號整合 | 沒有「忘記密碼」信件或單一登入 |

> [!NOTE]
> **日後若採用 TimescaleDB**：補傳資料若落在已壓縮的 chunk，寫入成本較高。一個自然的搭配是「**月結後才壓縮**」：月結前資料還會變動，月結後才進入壓縮。

---

## 📌 重點回顧

1. **異常佇列**以事件為單位（52 點 → 7 件），未解決優先，點擊後自動選取並聚焦前後 24 小時。
2. **ECharts 多圖層**把原始（灰虛線）與生效（依狀態著色）疊在一起；淡紅底標示缺值、圖釘標示超出刻度的極端值；P95 穩健刻度避免圖表被壓扁。
3. **框選與點選**都會吸附到 15 分鐘格點；`useRef` 解決 ECharts 事件處理器的 stale closure。
4. **編輯對話框**提供逐點預覽、reason code 建議但不預選、comment 必填，並提醒變更不可刪除。
5. **稽核抽屜**依 `batch_id` 分組、以顏色區分系統與人為行為，可一鍵跳回圖表。
6. **完整率要和推估佔比、原始到達率一起看**。
7. **演進**：補傳、總分錶平衡、月結鎖定與 PostgreSQL 都已完成；它們能低成本加入，正是因為本專案從一開始就堅持「唯一寫入路徑」。

### 🧠 自我檢測

<details>
<summary>Q1：為什麼生效值要拆成三條 series，而不是一條 series 再用 visualMap 依狀態著色？</summary>

拆成三條 series 可以各自控制線型、圖示（`showSymbol`）與 z 順序，也能讓 `FAILED_UNRESOLVED` 的 NULL 自然斷線。代價是狀態切換處會斷開，所以用「把相鄰點也畫進來」的技巧讓線段接起來。這是一種取捨，visualMap 也是可行的做法。
</details>

<details>
<summary>Q2：月結鎖定為什麼不能只在 <code>apply_change()</code> 檢查？</summary>

因為 `apply_change()` 只處理「修改」。驗證新讀值時會直接新增區間，不經過它；如果只在這裡檢查，已月結的月份仍可能多出新的區間，讓總量改變。所以寫入前先用 `frozen_months()` 排除已鎖定的月份，再由 `before_flush` 事件作為最後一道防線。
</details>

<details>
<summary>Q3：Backfill 補傳了總表斷線期間的 kWh 暫存器讀值，除了缺值的 8 個區間，還有哪個區間必須重新驗證？</summary>

恢復當下（15:00）那個區間。它原本的差分是「15:00 讀值 − 斷線前最後一筆讀值」，涵蓋 9 個區間；補傳後應該變成「15:00 讀值 − 14:45 讀值」，是一個正常的單一區間差分，原本的 `SPIKE` 標記也要跟著解除。
</details>

---

**⬅ 上一章** [04 · 推估與稽核軌跡](04-Estimation-and-Audit-Trail) ｜ [🏠 Home](Home) ｜ **下一章 ➡** [06 · 資料匯入與補傳](06-Import-and-Backfill)

[src-app]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/frontend/src/App.tsx
[src-queue]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/frontend/src/components/ExceptionQueue.tsx
[src-chart]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/frontend/src/components/TimeSeriesChart.tsx
[src-toolbar]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/frontend/src/components/EditToolbar.tsx
[src-dialog]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/frontend/src/components/EditDialog.tsx
[src-audit]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/frontend/src/components/AuditDrawer.tsx
[src-kpi]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/frontend/src/components/KpiBar.tsx
[src-theme]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/frontend/src/theme.ts
[src-reporting]: https://github.com/geeksajen/EMS-VEE-POC/blob/main/backend/app/vee/reporting.py
