# PAAW 公司更新包 — deploy36（2026-12-14）

- 來源：tPAAW `dev` @ `4df896265`
- 內容：`packages/**` 全量 397 檔 + 本文件
- **無依賴變更 → 不用 `npm install`**
- **有 UI 變更 → 要 `npm run build`**，然後重啟 server
- 前一包：deploy35（`4372b3f99`，來源 dev `25994fa9e`）
- 差異：deploy35 之後 `packages/` 只動 14 檔（11 改 + 4 locale 改），**無新增／刪除檔案**

---

## 一、這次修什麼（5 個主題）

### 1️⃣ LLM API Log 只看得到最近 200 筆 → 改成真分頁（`a00c52735`）

**問題：** 報表永遠只顯示 200 筆，footer 的筆數也把 200 當總數。

**修正：** `/api/llm-logs` 回傳 `total`，UI 分頁可翻完整歷史；footer 顯示原始筆數（不再被 `formatTokens` 縮成 2.3K）。

### 2️⃣ 三張報表成本數字不對 → 改吃 provider 實計（`7248bb51b`、`05e91d189`）

- 成本改以 provider 回傳的實際 cost 為準，不再用本地估算
- 牌價更新為官方價
- **cache read 與一般 input 分開計價**（原本 cache 命中被當全價算，成本偏高）
- 清掉測試留下的假 log

### 3️⃣ LLM Log 加 model / status 篩選（`c0c387f06`）

**問題：** Fleming 反映「昨天很多 deepseek 的 log 都沒看到，很明顯筆數錯了」。查證後資料沒漏 —
12/13 共 986 calls，其中 418 筆是 GLM 429 失敗，集中在少數幾小時；列表 newest-first、每頁 200，
第一頁只涵蓋 4 分鐘，要翻 5 頁才看到 deepseek。

**修正：**

- `GET /api/llm-logs` 支援 `?model=` 與 `?status=ok|error`
- 回傳 `availableModels`（下拉選單用全量清單，不受目前篩選影響）
- `LlmLogTab` 加「All Models / 全部結果 / 只看成功 / 只看失敗」下拉
- 切換篩選自動回第一頁

### 4️⃣ 選 deepseek 卻一直先打 glm（`172c3882f`）— 兩個 bug

**Bug A：vision 路由把 model 換掉**

`resolveVisionLlmConfig()` 只要歷史含圖，就把本輪 model 換成 `providers.json` 的 `visionModel`
（公司目前是 `zai/glm-4.6v`）。GLM 週/月額度用完 → 429 → fallback `glm-5.1` 也 429
→ 最後才輪到 deepseek。每步白燒 2 次 429。

**Bug B：429 時把「主 model」誤標限流**

舊版把 `primaryKey`（deepseek）寫進 `_rateLimitCache` 5 分鐘，之後每一輪都「跳過 deepseek 直接打 glm」
——方向剛好相反。

**修正：**

- `llm-utils` 新增通用 model 冷卻表：`markModelThrottled()` / `isModelThrottled()`
  - 一般 429 → 冷卻 5 分鐘
  - 含 `Limit Exhausted` / `Weekly/Monthly` / `quota` → 冷卻 15 分鐘
- 只記「真正失敗的那個 model」，不再誤標 primary
- fallback 鏈會 `continue` 跳過冷卻中的 model
- vision model 冷卻中 → 不換模型（用原 model + 圖片佔位文字），避免每輪白打 429

### 5️⃣ 只是上傳檔案，為什麼每輪都 vision 路由？（`81fc41af0`）

**問題：** Fleming：「我只是上傳檔案 不是圖，為什麼要 vision 路由？」

**真因：不是使用者上傳。** agent 自己用 `browser_screenshot` 拍的圖（12/13 learning-space 11 次）
以 `image_url` 訊息永久留在 history → `hasImages(messages)` 之後**每一輪都 true**
→ 每輪都換 visionModel（glm-4.6v，額度已爆）→ 429；
而且 base64 圖每輪重送（該對話 prompt 每輪約 **147k tokens**）。

使用者上傳的文字檔走文字內嵌，本來就不會變 `image_url` — 這條路沒問題。

**修正：**

- 系統附圖（screenshot）標記 `_ephemeralImage`，**只給下一輪 LLM 看**
- 下一輪之後自動降級成 `[先前附圖已省略]`（新增 `degradeUsedImages()`）
- agent loop（stream + 非 stream）每輪呼叫 LLM 前先降級
- 使用者自己貼的圖（A2A / chat）不受影響（沒標 ephemeral 就照舊保留）
- agent 若還要看畫面 → 再截一次圖就好（工具沒動）

**效果：** 一張截圖只影響下一輪 → 不再永久 vision 路由，context 也瘦身。

---

## 二、這次動到的檔案（14 檔）

```
M packages/server/src/lib/agent-exec-logger.mjs
M packages/server/src/lib/llm-utils.mjs
M packages/server/src/lib/paaw-agent-loop.mjs
M packages/server/src/lib/ru-resolver.mjs
M packages/server/src/lib/vision-content.mjs
M packages/server/src/routes/agent-logs.mjs
M packages/server/src/routes/llm-logs.mjs
M packages/ui/src/components/AgentLogs.tsx
M packages/ui/src/components/LlmLogTab.tsx
M packages/ui/src/components/UsageReportPanel.tsx
M packages/ui/src/i18n/locales/en.json
M packages/ui/src/i18n/locales/ja.json
M packages/ui/src/i18n/locales/zh-mix.json
M packages/ui/src/i18n/locales/zh.json
```

---

## 三、升級步驟

1. 照路徑覆蓋 `packages/**`（或整包覆蓋 — 這次是 packages 全量）
2. `npm run build`（UI 有改，這步不能省）
3. 重啟 server
4. 驗收：
   - LLM API Log 可翻頁、footer 筆數正確
   - 篩選 `model=deepseek/deepseek-v4.1-flash-1017` + `只看成功` 能看到完整筆數
   - 用 model selector 選 deepseek 跑一個 coding 對話 → 不應再看到 `[callLLM] 429` 後才成功
   - 對話中按截圖後，log 只在那一步有 `images>0`，之後的請求 `images` 應為 0

---

## 四、測試紀錄（Mac mini 本機）

- `npx vitest run` → **99 檔 / 1866 passed / 10 todo**（新增 11 個測試：`tests/unit/vision-ephemeral-images.test.mjs`）
- 舊版 vision 專項測試（手動腳本）
  - `vision-phase3.test.mjs` → 22 passed
  - `vision-phase4.test.mjs` → 12 passed
  - `vision-array-content.test.mjs` → 16 passed
  - `a2a-images.test.mjs` → 10 passed
- `packages/ui` → `npm run build` 成功（bundle 正常產出）
- 實機驗證 429 冷卻：server log 出現
  `[callLLM] skip throttled fallback zai/glm-5.1` → 直接切 deepseek 成功（不再每輪白打 GLM）
- 實機驗證降級函式：`hasImages` 第一輪 true → 第二輪降級後 false
