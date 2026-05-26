語言：**繁體中文** | [English](README.md)

# vibe-coding-risk-check

`vibe-coding-risk-check` 是一個 Codex / Claude Code 風格的 Skill，用來檢查 vibe coding 與 AI-assisted coding 專案在 beta、公開上線、開始收費或 App Store / Google Play 上架前，可能忽略的第三方服務限制與營運風險。

它協助非純工程背景的 builder 看懂：AI 做出來的產品依賴哪些第三方服務、哪些免費方案或 quota 可能最先爆、在真實使用者進來前必須檢查什麼。

## 檢查範圍

- Auth：Clerk、Supabase Auth、Firebase Auth、Auth0、Kinde、Better Auth
- Database：Supabase、Firebase、Neon、PlanetScale、Postgres、MongoDB
- Hosting：Vercel、Netlify、Cloudflare、Railway、Render、Fly.io
- Storage：Supabase Storage、Firebase Storage、S3、Cloudinary、R2、UploadThing
- Email：Resend、SendGrid、Postmark、Mailgun、SES、SMTP
- Payment：Stripe、RevenueCat、Apple IAP、Google Play Billing、Paddle、Lemon Squeezy
- Analytics：Sentry、PostHog、Firebase Analytics、Crashlytics、Vercel Analytics
- Mobile：Expo、EAS、React Native、App Store Connect、Google Play Console
- AI API：OpenAI、Anthropic、Gemini、Vercel AI SDK、LangChain、LangGraph

## 輸入資料

當使用者提供以下任一資料時，可以使用這個 Skill：

- 產品描述
- README
- `package.json`
- `env.example`
- 工具或服務清單
- launch / beta / monetization 情境

## 輸出內容

這個 Skill 只輸出檢查報告，不修改使用者專案。

報告內容包含：

- 專案狀態摘要
- 偵測到的服務
- 風險矩陣
- 官方 pricing / limits 查核表
- 100 / 500 / 1000 使用者估算
- Prototype / Alpha / Beta / Public Launch / Monetization checklist
- 缺口與下一步

## Skill 檔案

請見 [`SKILL.md`](SKILL.md)。

## 使用定位

這個 Skill 是 Vibe Coding 教育、onboarding、上線檢查與服務風險稽核可重用的工作流資產。
