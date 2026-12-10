# PAAW 公司更新包 — deploy34（2026-12-10）

- 來源：tPAAW `dev` @ `27da1fe2c`
- 內容：`packages/**` 全量 397 檔 + 本文件
- **無依賴變更 → 不用 `npm install`**，但要 `npm run build`（UI 有改）
- 前一包：deploy33（`89785be9`）

---

## 這次修兩個東西

### 1️⃣ Release Manager 製作文件改用 RM model selector 選的 model

**問題：** 在 Release Manager 選了 model（右上 selector），按「製作 Release Info」／「重做」時，
Prod Spec、DFO、Release Info、差異摘要全部還是用系統預設 model，selector 等於沒作用。

**修正：** 文件生成改吃三層優先序

1. UI 目前選的 model（RM selector，`sideChat.rm`）
2. `data/config/user.json` 的 `preferences["sideChat.rm"]`（自動觸發、selector 收起來時）
3. 系統預設

涵蓋範圍：Release Info 本體（summary/changes/features）、Prod Spec 更新、DFO 更新、與前一版差異摘要。
「重做」單份、「重生 Release Info」、整包「製作」都走同一套。

### 2️⃣ Release Info LLM timeout 2 分鐘 → 10 分鐘

**問題：** 公司端 model 慢，Release Info 生成常常跑超過兩分鐘就 timeout（features 呼叫原本 120 秒）。

**修正：** Release Info 的兩次 LLM 呼叫（summary/changes、features）timeout 統一拉到 **10 分鐘（600000ms）**。
要再調整可用環境變數 `PAAW_RELEASE_INFO_TIMEOUT_MS`（毫秒），不用改碼。

⚠️ 注意：若公司 provider gateway 自己的 idle/response timeout 就在 5 分鐘內切線，
client 端拉到 10 分鐘也救不了（會看到 gateway 的 504）。真的還是斷，把 gateway timeout 一起放寬。

### 3️⃣ 每日定時全量 CU 只跑「有新 commit」的 RU

**問題：** 每天固定時間把所有 release unit 全量重掃，沒改動的也掃，白燒 token。

**修正：** 掃描前先比對 `.paaw/cu-scan.json` 記錄的 `codeCommit` 與目前 HEAD：

- HEAD 沒變 → 跳過（log 會寫「跳過 M（無新 commit）」）
- 有 commit、或上次掃描失敗（ok:false）→ 照跑
- 非 git 專案 → 用檔案樹最大 mtime 判斷
- 想強制全量：環境變數 `CU_SCHEDULE_RUN_UNCHANGED=1`

⚠️ **升級後第一晚**：每個 RU 都還沒有 stamp，會各跑一次建立 baseline；
**第二晚起**沒 commit 就跳過。這是預期行為，不是 bug。

---

## 覆蓋清單（12 檔）

### Server（6）

- `packages/server/src/lib/model-pref.mjs` — **新增**（model 優先序解析）
- `packages/server/src/lib/release-info-builder.mjs` — M（model 傳遞 + timeout 10 分鐘）
- `packages/server/src/lib/release-diff.mjs` — M
- `packages/server/src/lib/release-docs.mjs` — M
- `packages/server/src/lib/cu-background-watcher.mjs` — M（commit-aware 掃描）
- `packages/server/src/routes/coding-releases.mjs` — M

### UI（6）

- `packages/ui/src/components/AgentSideChat.tsx` — M（新增 `onModelChange`）
- `packages/ui/src/components/ReleaseManagerPanel.tsx` — M（記住 selector 選的 model 並帶進請求）
- `packages/ui/src/i18n/locales/zh.json` — M
- `packages/ui/src/i18n/locales/en.json` — M
- `packages/ui/src/i18n/locales/ja.json` — M
- `packages/ui/src/i18n/locales/zh-mix.json` — M

> 也可以整包 `packages/` 全量蓋（本 branch 就是全量 397 檔），結果一樣。

---

## 部署步驟

1. 覆蓋上列檔案（或整包 `packages/`）到 tPAAW 專案根目錄
2. `npm run build`
3. 重啟 server
4. （不用 `npm install`）

---

## 驗收

**① RM model 真的吃到**

1. 進 Coding App → Release Manager
2. 右側 AI 助理的 model selector 選一個「跟預設不同」的 model（例如 `openrouter/deepseek/deepseek-v4.1-flash`）
3. 按「重做」Prod Spec（最快），看 server log：
   ```
   [callLLMWithRetry] spec-fill-all → deepseek/deepseek-v4.1-flash ...
   ```
   出現的是你選的那顆（不是 glm-5.1）就對了
4. DFO 同理會看到 `→` 你選的 model；Release Info 會看到 `[callLLMWithRetry] release-info → ...`

**② CU 只跑有 commit 的**

隔天看 log：

```
[cu-watch] 每日定時全量：跑 N、跳過 M（無新 commit）
```

再看專案裡 `.paaw/cu-scan.json` 是否有 `{ codeCommit, at, ok }`。

---

## 回復方式

任一檔有問題 → 從 `deploy33` 取回同路徑檔案覆蓋 → `npm run build` → 重啟。
