# deploy30 — CU 全拆自動觸發 + Chat HTML 預覽 + 輸入框自動長高（來源 tPAAW dev 0e56d7130，2026-12-02）

> **v7 更新（2026-12-03，來源 tPAAW dev ab561bb35）：幽靈 agent 修正（coding.spec / 亞歷山大·維爾納）**

> - delta vs v6 = **1 檔修改**：`M packages/server/src/lib/project-crew.mjs`
> - 原因：`coding.spec`（亞歷山大·維爾納）2026-11-15 上架、11-16 revert，但專案 crew 是 add-only sync，
>   公司專案的 `{project}/.paaw/agents/coding.spec.json` + `_config.json` 的 `globalCrewIds` 永遠留著
> - 修正：開專案時 `syncRetiredGlobalCrews()` 會把「已下架且未客製化」的 agent 副本刪掉並清 config；
>   客製化過的保留
> - ⚠️ 手動立即清（不想等下次開專案）：每個 RU 的 `.paaw/agents/` 刪 `coding.spec.json`，
>   並從 `_config.json` 的 `globalCrewIds` 移除 `"coding.spec"`（models/skillBindings 若有也一併刪）→ 重啟
> - 依賴不變，**不需要 npm install**
>
> ---
>
> **v6 更新（2026-12-03，來源 tPAAW dev ac880916d）：bulk edit 純函式化 + 測試補齊**

> - delta vs v5（e12d9b739）= **1 檔修改 + 1 檔新增**：
>   - `A packages/ui/src/utils/headerBulk.ts`
>   - `M packages/ui/src/components/ApiRequestTabSheet.tsx`
> - 內容：Bulk Edit 轉換抽成純函式（行為不變）、placeholder 改 `Bearer <token>`；附 26 個單元測試（測試檔不進更新包）
> - 依賴不變，**不需要 npm install**；已裝 v5 者蓋 2 檔 + `npm run build` + 重啟
>
> ---
>
> **v5 更新（2026-12-03，來源 tPAAW dev e12d9b739）：chat 附件流程抽成共用 util（單一來源）**
>
> - delta vs v4（957f04319）= **5 檔修改 + 1 檔新增**：
>   - `A packages/ui/src/utils/chatAttachments.ts`（新檔）
>   - `M packages/ui/src/components/EMDashboard.tsx`
>   - `M packages/ui/src/components/AgentSideChat.tsx`
>   - `M packages/ui/src/components/AgentConsole.tsx`
>   - `M packages/ui/src/pages/CodingIDE.tsx`
>   - `M packages/ui/src/pages/ChatView.tsx`
> - 內容：🖼️ 貼圖 / 📄 文字檔上傳與組訊息邏輯五處重複 → 抽成 `utils/chatAttachments.ts`（uploadPendingImages / buildUploadedFileBlocks / composeMessageText）；ChatView 泡泡補檔案 chip
> - 依賴不變，**不需要 npm install**；已裝 v4 者蓋 6 檔 + `npm run build` + 重啟
>
> ---
>
> **v4 更新（2026-12-03，來源 tPAAW dev 957f04319）：EM 大總管 chat 輸入列改用共用 ChatInputBar**
>
> - delta vs v3（6da6b7b8c）= **1 檔修改**：`packages/ui/src/components/EMDashboard.tsx`
> - 內容：EM chat 補上 🖼️ 貼圖 / 📄 上傳檔案 / 拖放貼上 / 輸入框自動長高（~10 行），跟 ChatView / AgentSideChat 同一份 ChatInputBar；貼圖走 `/api/uploads` → a2a image parts（vision 路由）
> - 依賴不變，**不需要 npm install**
> - 已裝 v3 者只需蓋上 1 檔 + `npm run build` + 重啟
>
> ---
>
> **v3 更新（2026-12-03，來源 tPAAW dev 6da6b7b8c）：API Tester Bulk Edit Headers**
>
> - delta vs v2（0e56d7130）= **5 檔修改，0 新增，0 刪除**：
>   - `packages/ui/src/components/ApiRequestTabSheet.tsx`
>   - `packages/ui/src/i18n/locales/{zh,en,ja,zh-mix}.json`
> - 功能：API Tester Headers 區新增 ✎ Bulk Edit / ✎ Key-Value Edit 切換（Postman 式）；每行 `key:value`，行首 `//` = 停用；切回 Key-Value Edit 即套用
> - 依賴不變，**不需要 npm install**
> - 已裝 v2 者只需蓋上 5 檔 + `npm run build` + 重啟
> - ⚠️ v2 或更舊者請看下方「Delta vs deploy29」一次蓋齊 15 檔（10+5）

## 主題一：CU 一律不自動觸發 — 只有「每日定時全量」和「手動按鈕」會跑

Fleming 2026-12-02 回饋：公司 deploy29 後 refresh 進 coding app 還是會跑 CU — **不要**。

- cu-status（server）：移除 `?auto=1` 機械層自動重掃 + 智慧層自動增量重跑，**整段拆除** — cu-status 純查狀態（已實測：帶 auto=1 也只有狀態 JSON，無觸發）
- EMDashboard / RuOnboardingModal：開專案、import 不再帶 auto=1
- 每日定時全量（cu-background-watcher）**不變**，照舊排程跑（cu-schedule API 已驗證）

## 主題二：Chat UI HTML 活預覽 — agent 規劃階段直接出畫面

- agent 回覆中的 ` ```html ` 圍欄 → chat UI **直接顯示沙箱 iframe 畫面**（跟 mermaid 圖同款，右上有 圖/碼 切換）
- 安全 + 防呆（程式保證，不靠 agent 自律）：
  - `sandbox="allow-scripts"` 無 same-origin，碰不到外層 DOM/storage
  - 內容不是 HTML（空 / JSON / tool 結果被包錯）→ 自動退回一般 code block，不會出空白框（已單元測試 8 案例全過）
- agent system prompt 收緊：html 圍欄只放完整 HTML 畫面；tool 結果一律 json 圍欄或純文字

## 主題三：Chat 輸入框自動長高（ChatGPT 式）

- `useAutoGrowTextarea` 共用 hook：1 行起跳、~10 行封頂後內部捲動
- 覆蓋：ChatInputBar（主聊天 + 所有 side chat）、CodingIDE crew chat、AgentConsole

## 測試紀錄（Mac mini，port 4399 冒煙）

- server boot ✓、dist index ✓、cu-schedule GET ✓（排程回傳正常）
- cu-status × 2（帶/不帶 auto=1）→ 純狀態、mechanicalAutoRescan 欄位已移除、無背景重掃 log ✓
- bundle 內含 HtmlPreview / htmlpv-height / auto-grow 邏輯 ✓
- isHtml 防呆 regex 8 案例全過 ✓
- `npm run build` ✓

## Delta vs deploy29（10 檔修改，0 新增，0 刪除）

```
M  packages/server/src/lib/cu-background-watcher.mjs
M  packages/server/src/lib/paaw-agent-loop.mjs
M  packages/server/src/routes/coding.mjs
M  packages/ui/src/components/AgentConsole.tsx
M  packages/ui/src/components/ChatInputBar.tsx
M  packages/ui/src/components/EMDashboard.tsx
M  packages/ui/src/components/MermaidBlock.tsx
M  packages/ui/src/components/RuOnboardingModal.tsx
M  packages/ui/src/components/ui/shared.tsx
M  packages/ui/src/pages/CodingIDE.tsx
```

## 依賴變更

**無** — 不需要 npm install。

## 更新步驟（已裝 deploy29 者）

1. 蓋上 10 個檔案
2. `npm run build`
3. 重啟 server

---

packages/ 全量 391 檔（不含 `packages/server/.paaw/`、`temp/`、`data/` 個人 runtime 檔）。
