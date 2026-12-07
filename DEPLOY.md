# deploy31 — LLM 回 HTML 不再炸 + API Tester 存 Collection / Save As（來源 tPAAW dev 8e0c1abff，2026-12-07）

> 本包為 **packages/ 全量 393 檔** 的 orphan branch（不含 `packages/server/.paaw/`、`temp/`、`data/` 個人 runtime 檔）。
> 已裝 deploy30 者，只需蓋 **12 個檔案** + `npm run build` + 重啟 server。

## 主題一：LLM 回 HTML 時不再吐 `Unexpected token '<' ... is not valid JSON`

**症狀**：CU（Code Understanding）的 api-map 步驟整步失敗，錯誤只有
`Unexpected token '<', "<!DOCTYPE "... is not valid JSON`，看不出哪一個 provider 出錯。

**根因**：LLM 端點回了 **2xx 但 body 是 HTML**（baseURL 指到網站首頁、或請求被公司代理/防火牆攔截回錯誤頁）。
`llm-utils.mjs` 直接 `resp.json()` → 原始 SyntaxError；而且 fallback 只在 429 / `LLM API error 4xx|5xx` 觸發，
所以一個壞端點就把整個 CU 步驟打死。

**修正**（`packages/server/src/lib/llm-utils.mjs`）：

- 新增 `_describeHtmlBody()` / `_readJsonBody()`：先讀 text 再判斷
  - content-type 是 `text/html` 或 body 開頭是 `<` → 丟出可行動錯誤，訊息含：
    HTTP status、content-type、HTML `<title>`、body 前 200 字、以及「請檢查 providers.json 的 baseURL」提示
  - 錯誤碼 `HTML_RESPONSE` / `INVALID_JSON` / `EMPTY_BODY`
- `fetchWithRetry` 的 `readBodyJson` 分支：非 2xx 的 HTML 直接回 response，讓呼叫端照舊產生 `LLM API error <status>`
- **fallback 觸發條件加入 `HTML_RESPONSE` / `INVALID_JSON`** → 主 provider 壞掉時自動 rotate 到 fallback
- fallback 路徑同樣走 `_readJsonBody()`（不會再在 fallback 上炸同樣的錯）

**實測**（本機，假端點）：

| 情境 | 結果 |
|---|---|
| 200 + HTML（主）→ 有 fallback | `ok-from-fallback`（自動 rotate，CU 步驟不會整步死） |
| 200 + HTML，無 fallback | `LLM API 回 HTML 而非 JSON（HTTP 200, content-type=text/html, title="502 Proxy Error"）…` |
| 502 + HTML | `LLM API error 502: <!DOCTYPE html>…`（維持原本錯誤格式） |

## 主題二：UI 不再硬編 `http://localhost:4097`

5 個元件原本寫死 `localhost:4097`，公司/遠端/非 4097 埠會打到錯的服務（還可能拿到 HTML，就是上面那個症狀）：

- `packages/ui/src/components/ApiMapSidebar.tsx`
- `packages/ui/src/components/ApiTesterTabs.tsx`
- `packages/ui/src/components/CodeIntelPage.tsx`
- `packages/ui/src/components/TestsPage.tsx`
- `packages/ui/src/components/useRuModel.ts`

→ 全部改成 `import API_BASE from "../api"`（同源 / 依實際服務位址）。

## 主題三：API Tester 存 Collection 修好 + Postman 式 Save / Save As

**修掉的 bug**（Fleming 2026-12-07 報案「存入 collection 不 work」）：

1. `saveColName` / `savePayloadName` 是**跨 request tab 共用**的 state → 存完 A 再存 B 會沿用舊名稱，
   按下去變成「同名覆蓋」，B 根本沒新增
2. 從 Collection 載入的 request，存檔 popover 欄位是空的 → 存檔鈕 disabled → 按了沒反應，看起來像壞掉
3. 存檔失敗只顯示「存檔失敗」，看不到 server 回的原因

**現在的行為（跟 Postman 一樣）**：

- **💾 存檔**：已存過的 request → 直接更新原那一筆（不跳對話框、payload id 不變、可改名）
- **💾 ▾ → 另存新檔（Save As）**：預填「`<名稱> copy`」+ 目前 collection，可換 collection / 改名，建立新的一份
- request tab 標題顯示收藏名稱；有未存的修改顯示 **●**
- 從 Collection 載入 payload → tab 帶著收藏身分（之後按存檔就是更新，不是新增）
- 存檔對話框的 collection 欄有 datalist（既有 collection 直接選，也可輸入新名稱）
- 存檔失敗顯示 server 回傳的真正錯誤原因

**server（`packages/server/src/routes/api-tester.mjs`）**：`POST /api/api-tester/collections` 支援 `payload.id`

- 帶 `id` → 更新該筆（可改名，`id` / `createdAt` 保留）
- 沒帶 `id` → 新增（同名才退回舊的覆蓋行為）
- 回傳 `payloads:[{id,name,collection,updated}]` 讓 UI 綁定身分

**UI 驗證**（Mac mini，Playwright 實打真 UI + 真 API）：

- 載入收藏 `a` → tab 顯示 `a`、無 ●；改 URL → 出現 ●；按存檔 → **不跳對話框**、同一個 payload id、url 已更新、筆數不變 ✓
- 另存新檔 → 預填 `_t1` / `a copy` → 存後變 2 筆 ✓
- 全新 request → 按存檔 → 跳對話框、預設帶既有 collection、名稱自動取 URL 最後一段 ✓

## Delta vs deploy30（12 檔修改，0 新增，0 刪除）

```
M  packages/server/src/lib/llm-utils.mjs
M  packages/server/src/routes/api-tester.mjs
M  packages/ui/src/components/ApiMapSidebar.tsx
M  packages/ui/src/components/ApiRequestTabSheet.tsx
M  packages/ui/src/components/ApiTesterTabs.tsx
M  packages/ui/src/components/CodeIntelPage.tsx
M  packages/ui/src/components/TestsPage.tsx
M  packages/ui/src/components/useRuModel.ts
M  packages/ui/src/i18n/locales/en.json
M  packages/ui/src/i18n/locales/ja.json
M  packages/ui/src/i18n/locales/zh-mix.json
M  packages/ui/src/i18n/locales/zh.json
M  packages/ui/src/pages/CodingIDE.tsx
```

## 依賴變更

**無** — 不需要 `npm install`。

## 更新步驟（已裝 deploy30 者）

1. 蓋上上面 12 個檔案（照 `packages/...` 相對路徑）
2. `npm run build`
3. **重啟 server**（`llm-utils.mjs`、`api-tester.mjs` 是 server 端，不重啟不會生效）

## 測試紀錄（Mac mini，4097）

- `npm run build`（tsc -b + vite build）✓
- `node --check` server 兩檔 ✓
- LLM HTML 三情境（上表）✓
- api-tester POST：新增 → 帶 id 更新 + 改名 → 同一 id、單筆、內容已改 ✓
- Playwright 全流程（載入 / Save / Save As / 首次存檔預設值）✓
- 測試資料已清除（rust-api-demo 的 `.paaw/api-tester` 已刪、全域 `data/api-tester-collections.json` 還原 `{}`）

---

packages/ 全量 393 檔（不含 `packages/server/.paaw/`、`temp/`、`data/` 個人 runtime 檔）。
