# 看盤助手 V2 原型

## 部署
將本資料夾內的 `index.html`、`manifest.webmanifest`、`sw.js` 上傳到獨立的 GitHub Pages repository 或獨立資料夾。不要覆蓋 V1。

## 行情代理
預設 Worker：
`https://still-cloud-1f9cstock-assistant-api.jaoyo0000.workers.dev`

前端只呼叫 `/api/candles`，不包含 Fugle API Key。Key 應留在 Cloudflare Worker Secret `FUGLE_API_KEY`。

## 本機資料
使用 `localStorage` key `stock-helper-v2`，與 V1 的 `stock-helper-v1` 分開。設定頁可匯出/匯入 JSON 備份。

## 注意
這是第一版整合原型。歷史 K 線請求目前以最多 180 日區間查詢；即時報價/WebSocket 尚未接入。上線前需完成分 K 時間戳、跨日資料、CORS/濫用限制及行動裝置測試。
