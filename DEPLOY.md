# DEPLOY 28 — 2026-11-30

來源：tPAAW dev `7f646292`（orphan commit，本 branch 無歷史）。packages/ 全量 **391 檔**。
delta vs deploy27 = **38 改 + 2 新**，無刪除、**無依賴變更（不用 npm install）**。

## 主題（deploy27 之後 11 個 commit）

1. 🔴 **TASKS.json 淘汰 — coding.db 為 task 唯一真相**（Phase B db-first，Fleming 2026-11-29 定調）
   - 30+ 讀取處全改 coding.db；新檔 `task-store.mjs`（統一安全讀寫：per-project 鎖 + 寫前備份輪替 + 原子寫 + parse 失敗不覆寫 — 根治 TASKS.json 覆寫事故）、`task-source.mjs`
   - agent 雜項檔導 `.paaw/misc/`
2. **Prod Spec：FR schema 加 References 區塊**（2026-11-30 Fleming）
   - ADR-XXX / TASK-XXX 編號不得寫進需求內文，一律收在各條 FR 的 **References** 區塊
   - 規則優先於「人貼內容原汁原味收錄」；Requirement 改條列式（一個要點一行）
3. **chat UI 清理**：model 徽章整個拿掉（2026-11-30 Fleming；`_models` 紀錄保留，報表不受影響）
4. 其餘：chat 用量入 Agent Usage Report（ToolEngine usage 證據鏈）、裸 mermaid 自動補圍欄、EM Dashboard info 事件不加 ℹ️ 前綴

## 變更檔案（38 M + 2 A，相對 deploy27）

```
M  packages/server/src/lib/auto-dispatch-manager.mjs
M  packages/server/src/lib/auto-dispatch-shared.mjs
M  packages/server/src/lib/coding-db/reads.mjs
M  packages/server/src/lib/coding-db/verify.mjs
M  packages/server/src/lib/coding-task-cost.mjs
M  packages/server/src/lib/dispatch-catalog.mjs
M  packages/server/src/lib/doc-evidence.mjs
M  packages/server/src/lib/em-orchestrator.mjs
M  packages/server/src/lib/em-task-store.mjs
M  packages/server/src/lib/llm-utils.mjs
M  packages/server/src/lib/overnight-runner.mjs
M  packages/server/src/lib/paaw-agent-exec.mjs
M  packages/server/src/lib/paaw-agent-loop.mjs
M  packages/server/src/lib/paaw-agent-tools.mjs
M  packages/server/src/lib/project-md.mjs
M  packages/server/src/lib/release-evidence-snapshot.mjs
M  packages/server/src/lib/release-requests.mjs
M  packages/server/src/lib/release-unit/cost.mjs
M  packages/server/src/lib/release-unit/handover-state.mjs
M  packages/server/src/lib/release-unit/qa.mjs
M  packages/server/src/lib/task-retrofit.mjs
A  packages/server/src/lib/task-source.mjs
A  packages/server/src/lib/task-store.mjs
M  packages/server/src/lib/tool-engine/index.mjs
M  packages/server/src/lib/tool-engine/provider.mjs
M  packages/server/src/routes/a2a.mjs
M  packages/server/src/routes/chat.mjs
M  packages/server/src/routes/coding-auto-dispatch-config.mjs
M  packages/server/src/routes/coding-crew-routes.mjs
M  packages/server/src/routes/coding-evidence.mjs
M  packages/server/src/routes/coding-handover.mjs
M  packages/server/src/routes/coding-releases.mjs
M  packages/server/src/routes/coding-tasks.mjs
M  packages/server/src/routes/coding-trouble.mjs
M  packages/server/src/routes/coding.mjs
M  packages/server/src/routes/release-unit.mjs
M  packages/server/src/tools/index.mjs
M  packages/ui/src/components/EMDashboard.tsx
M  packages/ui/src/pages/CodingIDE.tsx
M  packages/ui/src/pages/coding-ide-helpers.tsx
```

## ⚠️ 公司手動清理（deploy27 誤帶的 Mac mini runtime 檔，這版已排除）

deploy27 誤含 `packages/server/data/audit/audit-*.jsonl`（9 檔）與 `packages/server/temp/payload-*/stream-*`（44 檔）。
已裝 deploy27 的請手動刪除這兩個目錄下的殘留檔（tPAAW 的 `packages/server/data/`、`packages/server/temp/` 本身是 runtime 目錄，整個目錄內容都可清）。

## ⚠️ TASKS.json 淘汰注意

升級後 task 讀寫走 coding.db（task-store 統一入口）。既有的 `.paaw/tasks/TASKS.json` 不會再被讀寫；首次啟動系統會自動從舊檔把 task 匯入 coding.db（db-first 遷移），舊檔保留不刪，出問題可回溯。

## 公司更新 SOP

已裝 deploy27：
1. 抓上面 40 個檔案覆蓋 tPAAW 對應路徑（git clone -b deploy28 全抓也行，本 branch = 乾淨全量）
2. （可選）清掉 `packages/server/data/`、`packages/server/temp/` 的 runtime 殘留
3. `npm run build` → 重啟 server

全新安裝：`git clone -b deploy28 https://github.com/LoveFleming/paaw-company.git` → `npm install` → `npm run build` → 重啟。

## 驗證（Mac mini，2026-11-30）

- 全套測試：**94 檔 / 1814 tests 全綠**（含 security-kernel-matrix、project-md-spec、task-store 相關）
- `npm run build` UI 建置通過；PAAW production 重啟正常（54 route modules + scheduler）
