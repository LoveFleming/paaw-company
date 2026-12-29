# deploy39 — 2026-12-29

- **來源：** tPAAW dev `a64d75ea1`（orphan branch，packages/ 全量）
- **主題：** My Studio 三連升 — ①場景自適應玻璃（coding app 內容在任何場景都好讀）②談心升級（深談質感 + 跨場景記憶 + 訊息 App 畫面）③AI 禮物卡片（對話中自由遞互動 HTML 小卡）

## delta vs deploy38（5 檔：1 新 + 4 改）

- `A packages/ui/src/components/studio/v2/sceneGlass.ts` — 新檔：WCAG 亮度/對比計算
- `M packages/ui/src/components/studio/v2/StudioV2.tsx`
- `M packages/ui/src/components/studio/v2/studioV2.css`
- `M packages/ui/src/pages/CodingIDE.tsx`
- `M packages/server/src/routes/coding-studio-art.mjs`

⚠️ 已排除 tPAAW dev 混入的 runtime 檔（`packages/server/.paaw/`、`packages/server/temp/`、`packages/server/data/audit/`）——公司端不需要。

## 內容說明

### 1. 場景自適應玻璃（coding app 透明底可讀性）
- 問題：工作室 coding app 工作區透明疊在場景上，玻璃色寫死 → 換場景文字對比不足、內容吃力
- `sceneGlass.ts`：依場景背景色算出「文字對比 ≥ 4.5:1」的玻璃濃度下限；換任何場景（含未來新增）不用改程式
- 對話/內容面改淺紙色玻璃（配深字）；tab sheet 補淡紙霧

### 2. 談心升級
- 深談知識層：納瓦爾（判斷力/長期主義/快樂是技能）＋佛學（無常/第二支箭/不執著）＋心理學（命名情緒/自我慈悲），自然融入不說教
- **跨場景共享記憶**：每輪對話落盤 `data/studio/talk-memory.json`，任何場景的夥伴都帶著最近 10 輪記憶接話（⚠️ 此檔為私人對話，已進 .gitignore 不隨包走）
- 禁制式安慰開場（先深呼吸/慢慢來/辛苦了）、先接住事件再給角度
- UX 重做：拿掉三顆按鈕，改訊息 App 畫面（頭像+在場狀態、左右泡泡、時間戳、三點打字動畫、自動滾底、圓角輸入列）

### 3. AI 禮物卡片
- LLM 依對話/記憶/時機**自己決定**何時遞互動 HTML 小卡（非按鈕觸發）：
  情緒波動→breathe（4-7-8 呼吸圈）、太繃→humor（笑話卡）、糾結→insight（納瓦爾/禪意卡）、美好小事→celebrate
- 禮物 = 客製自足 HTML（≤8KB、inline CSS/JS/SVG、必須有互動+溫柔動畫）
- 安全雙層：server sanitizeGiftHtml（禁外部資源/fetch/import/parent）+ 前端沙箱 iframe（sandbox=allow-scripts）
- JSON 截斷保護：salvage 解析，對話框永遠不會出現 raw JSON
- maxTokens 不限縮（吃 default model 設定）

## 依賴

**無變更（不用 npm install）**；有 UI 變更 → **要 `npm run build`**，然後重啟 server。

## 公司端 SOP

蓋 5 個 delta 檔（或抓 packages/ 全量覆蓋）→ `npm install`（這次可跳過）→ `npm run build` → 重啟 server。

## 測試紀錄（Mac mini 實測）

- 場景玻璃：7 個場景實算濃度 0.43–0.50，對比 ≥4.5:1 ✓
- 談心：'今天pm直接改我的程式' → 具體回應事件、無罐頭安慰 ✓
- 禮物：'心還是跳很快' → 自動遞 4-7-8 呼吸圈卡（HTML 完整閉合）✓
