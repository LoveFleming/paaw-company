# DEPLOY — deploy33（2026-12-10）

**主題：Prod Spec / DFO 分段生成 — 修公司端 release 文件跑不完（timeout）**

- 來源：tPAAW `dev` @ `fc4f83b0a`
- 內容：`packages/**` 全量 396 檔（= deploy32 394 檔 + 2 個新檔）
- **不需要 `npm install`**（無依賴變更）
- 需要 `npm run build`（UI 有改）＋重啟 server

---

## 一、這版在修什麼

公司端 release 時「Prod Spec」與「DFO」生成跑不完，原因是同一個：

- **Prod Spec**：8 節循序生成，全部跑完才寫 `PROJECT.md`；每節 120s × retry → 整份最壞 48 分鐘，中途失敗整份白跑。
- **DFO**：**一次** LLM 生 4 節巨型 JSON（600s × retry 2 × 外層 3 次），輸入含 scan / error-codes / c4 / features / TASKS+ADR / git log / **完整檔案樹**。公司 provider gateway 通常 300 秒就切連線 → 永遠等不到結果。
- 這與 2026-12-08 api-map 504（大輸出在生成完成前被 gateway 中斷）是同一個根因。

## 二、改成什麼

**切小塊 + 每塊獨立落盤 + 可只重跑失敗塊**（沿用 api-map 分批模式）：

1. **新增 `lib/doc-gen-job.mjs`** — 通用分段 job runner
   - 每節獨立一次 LLM、循序執行
   - **每節成功立刻寫檔**（Spec → `PROJECT.md`；DFO → `.paaw/dfo/dfo.json`）
   - 狀態持久化：`.paaw/spec/fill-state.json`、`.paaw/dfo/gen-state.json`
   - 單節失敗**不影響其他節**；只重跑失敗節
   - server 重啟打斷 → 狀態標 `interrupted`（不會卡在 running）
2. **新增 `lib/dfo-gen.mjs`** — DFO 分段
   - 證據只蒐一次；**每節只餵相關證據**（overview←C4/scan；operations←package.json/scripts/CHANGELOG；troubleshooting←error-codes 全清單；handover←TASKS/ADR/C4 containers）
   - 單節 prompt + 輸出正規化（模型若仍回 JSON / code fence / 重複節標題都會自動修正）
3. **Spec 逐節落盤** — 8 節各自生成、寫完立刻存檔＋快照；不再「全部跑完才寫」。
4. **API 改背景 job + 狀態輪詢**（不再掛長 HTTP）
   - `POST /api/coding-project/project-md/spec-fill` → **202** + 進度（原本回 200 `written`）
   - `GET  /api/coding-project/project-md/spec-fill/status?path=`
   - `POST /api/coding-dfo/generate` → **202** + 進度
   - `GET  /api/coding-dfo/generate/status?path=`
   - 舊呼叫端要同步結果 → body 加 `"sync": true`（保留相容）
5. **release-docs / doc-autorefresh** 改為啟動 job + 輪詢；單節失敗不再讓整份文件標失敗（會列出失敗節，其他節已寫入）。
6. **UI**
   - Prod Spec / DFO 都顯示 `x/y` 進度、失敗節 ❌、`↻ 重跑失敗節` 按鈕
   - 重新整理頁面會接續追蹤背景 job
7. **每節 timeout 可調**
   - body：`timeoutMs`（30s–30min）
   - 環境變數：`PAAW_SPEC_SECTION_TIMEOUT_MS`（預設 150000）、`PAAW_DFO_SECTION_TIMEOUT_MS`（預設 300000）
   - 公司機器/模型較慢可調大，但**每節仍是小輸出**，不會再出現「一次 600 秒」的巨型呼叫

## 三、覆蓋清單（13 檔，vs deploy32）

新增：
- `packages/server/src/lib/doc-gen-job.mjs`
- `packages/server/src/lib/dfo-gen.mjs`

修改：
- `packages/server/src/lib/project-md.mjs`
- `packages/server/src/lib/release-docs.mjs`
- `packages/server/src/lib/doc-autorefresh.mjs`
- `packages/server/src/routes/coding-dfo.mjs`
- `packages/server/src/routes/coding.mjs`
- `packages/ui/src/components/DfoPanel.tsx`
- `packages/ui/src/components/ProjectMdPage.tsx`
- `packages/ui/src/i18n/locales/zh.json`
- `packages/ui/src/i18n/locales/en.json`
- `packages/ui/src/i18n/locales/ja.json`
- `packages/ui/src/i18n/locales/zh-mix.json`

> 本 branch 是 `packages/**` 全量鏡像（396 檔），照路徑覆蓋即可；上面只是「相對 deploy32 有變的檔」。

## 四、公司安裝步驟

1. 抓本 branch 的 `packages/`（照相對路徑覆蓋）
2. `npm run build`（UI 有改，必做）
3. 重啟 server（`npm start` 或你們的 service 重啟方式）
4. 開一個專案按：
   - Release Manager → 重做 Prod Spec / DFO
   - 或 Prod Spec 頁「✨ AI 填整份」、DFO 頁「🔄 AI 更新」
   → 應看到 `x/8`、`x/4` 進度；失敗節會標 ❌ 並可「重跑失敗節」
5. 進度檔位置（排查用）：
   - `<project>/.paaw/spec/fill-state.json`
   - `<project>/.paaw/dfo/gen-state.json`

## 五、驗證紀錄（Mac mini，真實 LLM，測試專案）

| 項目 | 改前 | 改後 |
|---|---|---|
| DFO 全 4 節 | 一次巨型呼叫（600s 級，公司端被 gateway 切） | **35.5s 完成 4/4**（每節 ~9s） |
| Prod Spec 全 8 節 | 最壞 48 分鐘，最後才落盤 | **57.1s 完成 8/8**，逐節落盤 |
| 單節失敗 | 整份報廢 | 其他節照寫，狀態標 failed，可只重跑該節 |

- `npm run build` ✅
- `npm run typecheck` ✅
- `vitest run tests/unit/doc-gen-job.test.mjs` ✅ 3/3（失敗隔離 / 只重跑失敗節 / 重啟 interrupted）

## 六、回復方式

若公司端有問題，蓋回 deploy32 的這 13 個檔（或整包 deploy32）→ `npm run build` → 重啟即可。
