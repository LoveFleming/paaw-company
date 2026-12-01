# deploy29 — CU 每日定時全量改制（來源 tPAAW dev 05f2e8031，2026-12-01）

**主題：CU（Code Understanding）排程改制 — 每日定時全量 + delta 只在 import/開專案觸發**

- cu-background-watcher: 移除 4h interval 巡檢 → 每日 HH:MM 一次全量 sweep（ai-initial?force=1 + 首次 CU + 文件保鮮），時間 UI 可設（預設 00:00）
- 新增 `/api/coding-project/cu-schedule` GET/POST（設定存 `data/config/cu-schedule.json`，改完即時 re-arm）
- cu-status 的機械層重掃 / 智慧層增量重跑改為 `?auto=1` 才觸發（UI 輪詢不觸發）
- EMDashboard：開專案第一次 cu-status 帶 auto=1；CU 視窗加 🌙 每日定時全量排程設定（時間 + 啟用 + 儲存）
- RuOnboardingModal：import 流程帶 auto=1
- i18n：cu.schedule.* 四語系

## Delta vs deploy28（8 檔修改，0 新增，0 刪除）

```
M  packages/server/src/lib/cu-background-watcher.mjs
M  packages/server/src/routes/coding.mjs
M  packages/ui/src/components/EMDashboard.tsx
M  packages/ui/src/components/RuOnboardingModal.tsx
M  packages/ui/src/i18n/locales/en.json
M  packages/ui/src/i18n/locales/ja.json
M  packages/ui/src/i18n/locales/zh-mix.json
M  packages/ui/src/i18n/locales/zh.json
```

## 依賴變更

**無** — package.json / package-lock.json 未動，**不需要 npm install**。

## 更新步驟（已裝 deploy28 者）

1. 蓋上 8 個檔案（相對路徑即 tPAAW 路徑）
2. `npm run build`
3. 重啟 server

## 全新安裝（沒裝過 deploy 系列）

clone -b deploy29 → `npm install` → `npm run build` → 重啟 server。

---

packages/ 全量 391 檔（不含 `packages/server/.paaw/`、`packages/server/temp/`、`packages/server/data/` 個人 runtime 檔）。
