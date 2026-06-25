# 清大停車費 一鍵繳費 — API 分析筆記

目標：把「輸入車牌 + 校友證號 → 套校友優惠券折到 0 元 → 結帳」做成手機一鍵工具（捷徑/書籤）。

## 基本資訊

- 前端網頁（Vue SPA）：
  `https://mitwit-line-web-server.herokuapp.com/service/temporary/agency/S26B841C/search/`
- 後端 API base：
  `https://mitwit-line-web-server.herokuapp.com/mw-park-api/api/v1`
- 商家代碼 (bID)：`S26B841C`
- 車牌格式：含橫線（例 `AAA-1234`，API 接受這個格式）
- 付款方式：校友優惠券折抵到 0 元（**無真實刷卡金流**）
- API 不需要 token / 特殊 header（至少查詢這步不用）
- **CORS：`Access-Control-Allow-Origin: *`（對所有網域開放）** ← 已實測 2026-06-25
  → 純網頁（GitHub Pages）可直接呼叫 API，不需要 proxy。給別人用、跨系統皆可。

## 流程與 endpoints（從 app.js 解出）

`{bid}` = S26B841C, `{plate}` = 車牌, `{code}` = 校友證號

1. 查車牌（唯讀）
   `GET /parking/{bid}/slip/plate/{plate}`
   - 車不在場回傳：`{"in_park": false}`   ← 已實測 2026-06-25
   - 車在場的回傳格式：**尚未取得**（要等車進去、有費用時測）

2. 套用校友優惠券
   `POST /parking/{bid}/coupon/nthu`
   - body：`{ plate: 車牌, code: 校友證號, amount: null, Phone:"", Tax:"", Email:"", PaymentType:null, CarrierType:null }`
   - 校友證號 = coupon 的 `code`，格式驗證 `/^[a-zA-Z0-9-]{7,...}/`（英數+橫線, 7碼以上）
   - 回傳尚未取得（要等有費用的單時測）

3. 結帳（折到 0 後）
   - 付款：`POST /parking/{bid}/slip/plate/{plate}/checkout`  (header: x-mitwit: btoa(plate))
   - 或 confirm：`POST /parking/cust/aps/plate/{plate}/checkout`
   - 成功回傳通常帶一個 url（前端會 location.replace 過去）

## 其他 endpoints（參考）

- 刪除優惠券：`DELETE /parking/cust/aps/plate/{plate}/coupon/{code}`
- 發票查詢：`GET /invoice/{bid}/plate/{plate}/phone/{phone}`
- 罰單發票：`GET /invoice/{bid}/fine/plate/{plate}/phone/{phone}`

## 待辦（等車在場、有費用時）

- [ ] 測 `GET /parking/S26B841C/slip/plate/{車牌}` 在 in_park=true 時的完整回傳（看費用、單號欄位）
- [ ] 測 coupon POST 的真實回傳（成功折抵長怎樣）
- [ ] 確認結帳那步是否需要、回傳什麼
- [ ] 全鏈實跑一次確認折到 0、結帳成功
- [ ] 包成手機一鍵工具（iOS 捷徑 / Android / 書籤）

## 安全原則

- 這是別人營運的正式繳費系統，只做正常單次操作，不反覆掃描/壓測。
- 真實的繳費請求由使用者本人觸發或明確授權後才送。
