# 五階段 Checklist 預設項目

產報告的第 6 區塊時，從這裡挑出跟這個專案相關的項目。不是每項都要列，依偵測到的服務裁剪。

## Prototype

- [ ] 記錄 AI 幫忙接上的第三方服務。
- [ ] 每個服務補上 pricing / limits URL。
- [ ] 不用大量假信箱測發信（避免 email reputation 受損）。
- [ ] 不把測試 key 當正式 key。

## Alpha

- [ ] 用 5 到 10 個陌生帳號測註冊、登入、登出、忘記密碼。
- [ ] 檢查 production domain、callback URL、redirect URL。
- [ ] 檢查 secret 沒有放在前端或 public repo。
- [ ] 確認資料權限不是全公開（例如 Supabase RLS、Firebase rules 有開）。
- [ ] serverless + Postgres 有走 connection pooler，避免連線耗盡。

## Beta

- [ ] 預估 100、500、1000 使用者時的成本（含 AI API token 成本）。
- [ ] 測接近 quota 上限時的行為（額度爆掉會擋註冊還是靜默失敗）。
- [ ] 建立 usage dashboard 截圖或紀錄。
- [ ] 加上 error monitoring 與客服回報入口。
- [ ] AI API / SMS / email 有 per-user rate limit 或用量上限。

## Public Launch

- [ ] 設定 billing alert 或 usage alert。
- [ ] 確認資料備份與匯出方式。
- [ ] 補 privacy policy、terms、support email。
- [ ] 加上 bot 防護（Turnstile / reCAPTCHA / rate limit），避免註冊與 API 被灌。
- [ ] 若是 mobile app，補 App Store / Google Play 資料收集、權限、帳號刪除與商店素材。

## Monetization

- [ ] 付款流程有 webhook 驗證（驗簽章，不信任前端回傳）。
- [ ] premium 權限由 server-side 或可信來源判斷，不是前端 flag。
- [ ] 測付款失敗、訂閱取消、refund、trial 到期。
- [ ] 查 Apple / Google / Stripe / RevenueCat 的規則邊界（抽成、外部付款、訂閱規範）。
