# deploy32 — API Map 分批生成（504 修正）

- **來源**: tPAAW dev `da313fdf7`（2026-12-08）
- **packages/ 全量 394 檔**（orphan branch，路徑 = tPAAW 相對路徑，照舊一檔一檔下載覆蓋）

## 主題

公司端 API Map 一直 504（單次 LLM 全量輸出巨型 JSON，provider gateway timeout）。改制：

- **分小批**：tree-sitter 信號分批（route 優先，約 40 routes / 15k chars 一批），每批一次 LLM，輸出小不撞 504
- **批次狀態持久化**：`.paaw/cu-batches/api-map.json` + 每批結果檔；某批失敗**不丟整體**，其他批照常落庫（api_features / fileApiMap / api-map.json 寫入方式同舊版）
- **只重跑某部分**：CU 視窗 api-map 卡片顯示批次籤（`1✓ 2✗ 3✓`），點失敗批只重跑那一批；另有「🔁 重跑失敗批」「🔄 重跑全部批」
- **timeout 可調**：卡片上「每批 timeout（分）」輸入（預設 5 分鐘）
- 原始碼變更時自動重規劃批次，但檔案集相同的批保留舊結果（不重燒 token）

## delta vs deploy31（8 檔 = 1 新 + 7 改；DEPLOY.md 不算）

```
A  packages/server/src/lib/api-map-batch.mjs
M  packages/server/src/routes/coding.mjs
M  packages/ui/src/components/EMDashboard.tsx
M  packages/ui/src/i18n/locales/en.json
M  packages/ui/src/i18n/locales/ja.json
M  packages/ui/src/i18n/locales/zh-mix.json
M  packages/ui/src/i18n/locales/zh.json
```

**無依賴變更（不用 npm install）**。已裝 deploy31 者只需蓋上面 7 檔。

## 更新步驟

1. 照清單覆蓋檔案（tPAAW 相對路徑）
2. `npm run build`
3. 重啟 server

## 測試紀錄（Mac mini, 2026-12-08）

- 假專案（PAAW-style routes）port 4999 實跑：分批 → GLM 2 秒 → 2 entries 正確落 api_features ✓
- 失敗批模擬：標 error → 只重跑該批 ✓；指定批重跑 ✓；原始碼變更自動重規劃 ✓
- tsc 全綠、UI build ✓（9.94s）
