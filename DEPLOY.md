# deploy38 — 2026-12-28（v9）

- **來源：** tPAAW dev `HEAD`（orphan branch，packages/ 全量）
- **內容：** deploy35 之後的累積更新 + 今日三修 + My Studio 畫圖品質/創作廣度
- 19:39 修正：chat 程式碼／檔案樹區塊在 studio 黑底黑字 → 深玻璃底＋淺字
- 19:46 v5.2：作品位置與大小全由 LLM 決定（place x/y/w；Director 構圖、漏給用 eventId 雜湊挑角落）
- 21:3x 修：place 雜湊 key 用到不存在的 seed 變數 → UI 不帶 eventId 的創作請求 502（v7 必裝）
- ⚠️ **公司端建議手動改一行**（providers.json 是使用者資料、不隨包走）：`data/config/providers.json` 的 `"studioArtModel": "openrouter/z-ai/glm-5.3-flash"` → 改成 `"openrouter/xiaomi/mimo-v2.6-flash"`（glm-5.3-flash Ionstream 目前 content:null 全壞；不改會退預設模型、品質降）
- 20:10 修「沒有內容輸出」：force 測試不吃每日額度（dayCount 已重置）；glm-5.3-flash（Ionstream）content:null → studioArtModel 改 xiaomi/mimo-v2.6-flash（22s/零重畫/conf74）
- 21:44 印度湖畔/植物牆場景人改名：Priya → 米拉 / 葉青（場景人與 AI crew 無關）
- 21:5x 作品自動收藏＋重播＋清空全部（收藏卡縮圖）
- **delta vs deploy37：** 21 改 + 41 新（studio 元件/資產、workspace-mounts、studio-art-vision、v5 測試），無刪除
- **依賴：無變更（不用 npm install）**；有 UI 變更 → **要 `npm run build`**

## 主題

### 1. 今日三修（Fleming 回報）
- **File Mounts 讀得到**：側邊欄加的目錄（全域 `data/workspaces.json`）與本 RU 的 `data/workspaces.json` **合併讀取**（新 lib `workspace-mounts.mjs`）— RU agent 的 file_read/glob/grep、reference_read、bash 唯讀掛載、系統提示都吃合併後的清單
- **Provider 新增 model 立即可選**：`/api/models`、`GET /api/paaw/providers` 加 `Cache-Control: no-store`；ModelSelector 存檔後訂閱通知重載 + 打開下拉強制重抓 + 「載入中」自我修復
- **`studioArtModel` 選配化**：沒設／設壞（provider 不存在、沒 key）→ 自動退回系統預設模型；指定模型失敗也會段級退回。**公司端什麼都不設也能跑**

### 1.5 作品全畫面顯示（19:35 Fleming 回報）
- 即興作品從「右上小塊」改成**整個畫面都是畫布**（置中放大 min(72%,620px)，在工作區玻璃後透出）；手機跟著上半場景走，不跨到工作面板

### 2. My Studio「我的一角」v2.1–v5.1
- 場景角 AI 即興創作（真 LLM 四段：導演→插畫→動畫→審查）、互動選擇、收藏/重播、裝飾目錄（張忠謀自傳、OpenClaw 紅龍蝦）
- v5 程序化繪圖（fin/petals/chain、真視覺審查、model 旋鈕 `providers.json.studioArtModel`）
- v5.1 畫圖品質：鰭不再浮空（基部扇形＋塌陷修復＋spine 依附＋後掠＋鰭膜）
- **創作廣度（今日最新）**：作品不限畫圖 — Director 可選 `kind:"text"`（短語/小笑話/兩行小詩/溫柔冷知識，插畫只畫極簡小符號）；寫意/極簡風格為合法風格（審查端同步放寬：簡化細部不扣分，剪影認得出、部位不分離即可）

### 3. 其他
- 審批紀錄可清除（`exec-approvals.mjs` clear-history + UI 按鈕）
- coding app 種種修復（詳 GitHub dev log 12-11 ~ 12-28）

## 公司更新步驟

1. 抓本 branch 檔案，依相對路徑覆蓋 tPAAW（或 `git clone -b deploy38`）
2. `npm run build`（有 UI 變更）
3. 重啟 server
4. 驗證：`GET /api/models`（200）、`GET /api/coding/studio/art`（回 `engine:"v5"`）、coding app 側邊欄 File Mounts 加一個目錄 → RU agent `reference_read` list 看得到

## 已知限制（誠實）
- 畫圖品質仍低於手調 SVG 附件的水準（寫意可辨識，但多片尾鰭會交叉、無水墨紙感）——持續改進中
- studioArtModel 未設時用系統預設模型畫圖，品質中等；要好看的圖建議設 `studioArtModel: "openrouter/z-ai/glm-5.3-flash"`（providers.json，需 OR key）
