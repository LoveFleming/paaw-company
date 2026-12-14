# PAAW 公司更新包 — deploy37（2026-12-14）

- 來源：tPAAW `dev` @ `2b4db4094`
- 內容：`packages/**` 全量 398 檔 + 本文件
- **無依賴變更 → 不用 `npm install`**
- **有 UI 變更 → 要 `npm run build`**，然後重啟 server
- 前一包：deploy36（`50fd96f96`，來源 dev `4df896265`）
- 差異：deploy36 之後新增 1 檔（`packages/server/src/lib/api-tests-link.mjs`）、改 6 檔

> ⚠️ deploy37 是 deploy36 的**超集**。若公司還沒裝 deploy36，直接裝 37 就好（含 36 全部內容）。

---

## 這次修什麼：重跑 API Map 之後，Release Manager 證據矩陣 Unit Test 全部 ✗

**症狀：** 在 CU 重跑 `api-map` 之後，Release Manager 的 ⚖️ 證據矩陣裡，
「Unit Test」欄從原本一堆 ✓ 變成整片 ✗。

**根因（兩個）：**

1. **`tests` 被洗成空**
   - CU api-map 的 prompt schema 是 `"tests": []` — LLM 只負責入口點/流程/驗證，不填測試檔
   - 而 `saveApiFeatures()` 是**全量替換**（DELETE + INSERT）
   - → 重跑一次 = 把所有 API 的 `tests` 清空 → 矩陣 Unit Test 全部 ✗

2. **apiId 每次重編**
   - 舊版 id 用 `A<今天日期>-NNN` 重新派號
   - 重跑就全部換號 → RR / review board / task 的參照會對不上

**修正（事實靠程式，不靠 LLM）：**

- 新增 `packages/server/src/lib/api-tests-link.mjs`
  - `linkTestsToApis()` — 讀 `.paaw/code-intelligence/test-code-map.json`（沒有就 fallback
    `test-intelligence.json`），把 `testFile → productionFile` join 回每個 API 的 `tests`
    - 只補不覆蓋、去重、排序
    - 這份 map 是 tree-sitter 掃出來的既有事實，不需要 LLM
  - `preserveApiIds()` — 以 `entry` 為 key 沿用舊 apiId（重跑不再換號）
  - `relinkApiTests()` — **不重跑 LLM 的一鍵修復**（給已經被洗掉的專案用）
- 三條落庫路徑全部接上：
  - `lib/api-map.mjs`（單發 generateApiMap）
  - `lib/api-map-batch.mjs`（分批 mergeAndSaveApiMap）
  - `routes/coding.mjs`（CU inline api-map step）
- 新增 API：`POST /api/coding-releases/relink-api-tests?path=<專案路徑>`
- Release Manager 證據矩陣標題列新增 **「🔗 重連測試」** 按鈕
  - 按下去 → 重連 → 自動重載矩陣 → toast 顯示「已重連：x/y API 有測試（補 n 筆）」

---

## 公司升級後怎麼做

1. 蓋 `packages/**` → `npm run build` → 重啟 server
2. 開 Release Manager → 證據矩陣（⚖️）
3. 按 **🔗 重連測試**
   - 若專案是「已經重跑過 api-map、tests 被洗掉」→ 這一下就補回來，不用再花 LLM 重跑 api-map
   - 補的來源是 `.paaw/code-intelligence/test-code-map.json`
4. 之後再重跑 api-map 也不會再洗掉 tests（落庫前自動 join）

**若按了之後 toast 顯示「補 0 筆」：**
表示 `test-code-map.json` 本身沒有對應關係（不是被洗掉，而是 CU 沒掃到測試）。
處理：重跑 CU 的 **test-code-map / code-intelligence 掃描**（不是 api-map），再按一次「🔗 重連測試」。

---

## 這次動到的檔案（7 檔）

```
A packages/server/src/lib/api-tests-link.mjs
M packages/server/src/lib/api-map.mjs
M packages/server/src/lib/api-map-batch.mjs
M packages/server/src/routes/coding.mjs
M packages/server/src/routes/coding-releases.mjs
M packages/ui/src/components/ReleaseManagerPanel.tsx
（+ deploy36 的 14 檔也含在本包）
```

---

## 測試紀錄（Mac mini 本機）

- `npx vitest run` → **99 檔 / 1876 passed / 10 todo**（新增 10 個測試：`tests/unit/api-tests-link.test.mjs`）
- `packages/ui` → `npm run build` 成功
- 實機修復驗證（tPAAW 專案）：
  - 修復前：22 / 67 API 有測試
  - `POST /api/coding-releases/relink-api-tests` → `{"ok":true,"apis":67,"withTests":31,"filled":16,"source":"test-code-map.json"}`
  - 修復後：31 / 67，證據矩陣 Unit Test 欄對應列轉 ✓
- apiId 沿用驗證：`POST /a2a` 重跑後仍是 `A20261207-010`（未換號）
- Windows 路徑（反斜線 / `./` 前綴）normalize 有測試覆蓋
