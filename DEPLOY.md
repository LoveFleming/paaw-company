# PAAW 公司更新包 — deploy35（2026-12-11）

- 來源：tPAAW `dev` @ `25994fa9e`
- 內容：`packages/**` 全量 397 檔 + 本文件
- **無依賴變更 → 不用 `npm install`**
- **無 UI 變更 → 不用 `npm run build`**，蓋檔後重啟 server 即可
- 前一包：deploy34（`34636b056`）
- 差異：deploy34 之後只有 3 支 server 檔變更（無新增／刪除檔案）

---

## 這次修兩個東西

### 1️⃣ Release Info 卡在「AI 產製中」不會結束（PAAW 重啟後）

**問題：** 正在製作 Release Info 時把 PAAW 停掉換版，重開後畫面還一直顯示「製作中」，
但背後其實什麼都沒在跑；而且「重做」鈕被鎖住按不下去。

**根因：** Release Info build 與三份 AI 文件的產生流程都是「同一個 process 內的背景 job」，
狀態寫在 `.paaw/release-info/{RR}/status.json` 與 `docs.json`。PAAW 停掉後記憶體裡的 job 消失，
但檔案還寫著 `running: true` → UI 的轉圈與 5 秒輪詢永遠不停。

**修正：** 兩個狀態檔寫入時蓋一個「本次啟動識別碼」（`__boot`）。讀到 `running` 但 boot 不是
這次啟動（或記憶體已無此 job）→ 自動標成中斷：

- `status.json`：`running:false` + `interrupted:true` + `step:"interrupted"`
  + 訊息「上次產生流程中斷（停在「cu」階段，PAAW 停止或重啟）— 請按重新產生重做」
- `docs.json`：`status:"error"` + `interrupted:true` → 「產生中」消失、輪詢停止、重做鈕恢復可按

殘留狀態不用手動改檔，進 Release Manager tab 就會自動收尾。

### 2️⃣ CU api-map 分批再切細 + 逾時自動對半切批

**問題：** 公司端 CU api-map 只切成 4 批，其中一批還是 gateway timeout → 那批的 entries 全掉，
只能人工重跑。

**修正：**

1. 預設批次收緊：每批 40 → **20 routes**、15000 → **10000 chars**、非 route 輔助批上限 4 → 6 批
2. 新增「單檔 route 太多（>12）按檔內切段」— 巨型 `routes/index.ts`（一檔上百條 route）
   不再自成一個巨型批（通常是 timeout 元兇）
3. 新增**逾時自動對半切批**：某批 timeout / 504 / socket 斷線 / 輸出被截斷（JSON 解析失敗）
   → 當場對半切成兩批重跑，最多 4 層（1→2→4→8→16）；切到最小單位（一檔一 route）還失敗
   才記失敗，讓你只重跑那一批
4. 批次參數可用 `.env` 調（改完重啟生效，不用改 code / 重 build）：

   | 環境變數 | 預設 | 說明 |
   | --- | --- | --- |
   | `PAAW_API_MAP_MAX_ROUTES` | 20 | 每批 route 上限（再 timeout 就降到 12） |
   | `PAAW_API_MAP_MAX_CHARS` | 10000 | 每批原始碼 condensed 字元上限 |
   | `PAAW_API_MAP_MAX_ROUTES_PER_FILE` | 12 | 單檔超過就按檔內切段 |
   | `PAAW_API_MAP_MAX_MISC` | 6 | 非 route 輔助批上限 |
   | `PAAW_API_MAP_TIMEOUT_MS` | 300000 | 每批 LLM timeout |
   | `PAAW_API_MAP_RETRIES` | 2 | 每批重試次數 |
   | `PAAW_API_MAP_AUTO_SPLIT` | `1` | 設 `0` 可關掉自動切批 |

---

## 覆蓋清單（3 檔，全部 server）

- `packages/server/src/lib/release-info-builder.mjs` — M（`__boot` 蓋章 + 中斷殘留修復 + build key normalize）
- `packages/server/src/lib/release-docs.mjs` — M（`docs.json` 中斷殘留修復）
- `packages/server/src/lib/api-map-batch.mjs` — M（批次收緊 + 檔內切段 + 逾時自動切批 + .env 旋鈕）

> 本 branch 仍附整包 `packages/` 全量 397 檔（與 deploy34 同檔案集），要整包蓋也可以，結果一樣。

---

## 部署步驟

1. 覆蓋上列 3 檔（或整包 `packages/`）到 tPAAW 專案根目錄
2. 重啟 server（*不用* `npm run build`、*不用* `npm install`）

---

## 驗收

**① Release Info 中斷殘留**

1. 開某個 RU → Release Manager → 製作 Release Info，跑到一半把 PAAW 停掉 → 重開
2. 回到 Release Manager：那張 RR 應該顯示「❌ 錯誤：上次產生被中斷（…）— 請按「重做」重新產生」
   （不是一直「產生中」）
3. 「重做」鈕可以按，按下會重跑

**② API Map 分批**

1. CU → api-map：log／進度訊息會顯示
   `API Map 分批：共 N 批，本次跑 N 批（每批 20 routes / 10000 chars 上限 · timeout 5 分 · 逾時自切開）`
2. 若有批 timeout，會看到
   `✂️ 批次 k 失敗（…）→ 自動對半切成兩批重跑（第 1 層）`
   然後原本會失敗的那批 entries 會由兩個小批補回來
3. 批次面板（批次籤）會多出切出來的批；失敗批仍可只重跑該批

---

## 回復方式

任一檔有問題 → 從 `deploy34` 取回同路徑檔案覆蓋 → 重啟 server（同樣不用 build）。
