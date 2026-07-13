# 服務偵測規則與官方查核來源

這份檔案是 `vibe-coding-risk-check` 的偵測知識庫。SKILL.md 需要判斷「用了哪些服務、去哪查限制」時讀這裡。

## 服務偵測規則

從產品描述、README、`package.json`、`env.example` 與工具清單中，找這些類別的訊號。

| 類別 | 常見服務 | 偵測訊號（依賴、env、關鍵字） |
|---|---|---|
| Auth | Clerk、Supabase Auth、Firebase Auth、Auth0、Kinde、Better Auth、NextAuth / Auth.js | `@clerk/*`、`NEXT_PUBLIC_CLERK_*`、`AUTH_SECRET`、`NEXTAUTH_URL`、`@auth0/*` |
| Database | Supabase、Firebase、Neon、PlanetScale、Turso、Prisma、Drizzle、Postgres、MongoDB | `DATABASE_URL`、`@prisma/client`、`drizzle-orm`、`@neondatabase/*`、`mongodb` |
| **Serverless DB 連線** | Supabase / Neon / PlanetScale + serverless runtime | serverless（Vercel / Netlify Functions）+ 直連 Postgres 且**未用 pooler**（`?pgbouncer=true`、`-pooler` host、Data Proxy 缺席） |
| Hosting | Vercel、Netlify、Cloudflare Pages/Workers、Railway、Render、Fly.io | `vercel.json`、`netlify.toml`、`wrangler.toml`、`fly.toml`、`render.yaml` |
| **Bandwidth / 圖片優化** | Vercel egress、`next/image`、Cloudinary、imgix | 大量圖片 / 影片、`next/image`、`cloudinary`、image transformation |
| Storage | Supabase Storage、Firebase Storage、S3、Cloudinary、R2、UploadThing、Blob | `@aws-sdk/client-s3`、`uploadthing`、`@vercel/blob`、`cloudinary` |
| Email | Resend、SendGrid、Postmark、Mailgun、SES、SMTP | `resend`、`@sendgrid/mail`、`postmark`、`nodemailer`、`SMTP_*` |
| **SMS / OTP** | Twilio、Vonage、MessageBird、AWS SNS | `twilio`、`@vonage/*`、`TWILIO_*`、簡訊驗證 / OTP 流程 |
| Payment | Stripe、RevenueCat、Apple IAP、Google Play Billing、Paddle、Lemon Squeezy | `stripe`、`@revenuecat/*`、`STRIPE_SECRET_KEY`、`react-native-iap` |
| **Realtime / 推播** | Supabase Realtime、Pusher、Ably、Liveblocks、OneSignal、Expo Push、FCM | `pusher`、`ably`、`@liveblocks/*`、`onesignal`、`expo-notifications` |
| **背景工作 / cron** | Inngest、Trigger.dev、QStash、Vercel Cron、Supabase Cron | `inngest`、`@trigger.dev/*`、`@upstash/qstash`、`vercel.json` 的 `crons` |
| **Cache / Queue** | Upstash Redis、Redis、BullMQ | `@upstash/redis`、`ioredis`、`bullmq`、`REDIS_URL` |
| **Bot 防護 / rate limit** | Cloudflare Turnstile、reCAPTCHA、hCaptcha、Arcjet | `@marsidev/react-turnstile`、`react-google-recaptcha`、`@arcjet/*` |
| **Vector DB / RAG** | Pinecone、Weaviate、Qdrant、Upstash Vector、pgvector | `@pinecone-database/*`、`weaviate-*`、`qdrant`、`@upstash/vector`、`vector` extension |
| Analytics / 監控 | Sentry、PostHog、Firebase Analytics、Crashlytics、Vercel Analytics、LogRocket | `@sentry/*`、`posthog-js`、`@vercel/analytics`、`SENTRY_DSN` |
| Mobile | Expo、EAS、React Native、App Store Connect、Google Play Console | `expo`、`eas.json`、`react-native`、`app.json` |
| AI API | OpenAI、Anthropic、Gemini、Vercel AI SDK、LangChain、LangGraph、Replicate | `openai`、`@anthropic-ai/sdk`、`ai`（Vercel AI SDK）、`langchain`、`replicate` |

偵測時：先列**明確有訊號**的服務；再列**產品描述暗示但沒看到設定**的服務（例如「會員系統」卻沒看到 auth 依賴），標為「疑似缺口」。

## 官方查核來源

價格、免費額度、quota、limits、developer fee、store policy 一律**優先查官方頁**，不要憑記憶寫數字。以下為常見入口：

| 服務 | 官方 URL |
|---|---|
| Clerk | https://clerk.com/pricing |
| Supabase | https://supabase.com/pricing |
| Firebase | https://firebase.google.com/pricing |
| Vercel | https://vercel.com/docs/limits |
| Neon | https://neon.tech/pricing |
| Expo EAS | https://docs.expo.dev/billing/plans/ |
| GitHub Codespaces | https://docs.github.com/en/billing/concepts/product-billing/github-codespaces |
| Resend | https://resend.com/docs/knowledge-base/account-quotas-and-limits |
| Twilio | https://www.twilio.com/en-us/pricing |
| Apple Developer Program | https://developer.apple.com/programs/ |
| Google Play Console | https://support.google.com/googleplay/android-developer/answer/6112435 |
| Stripe | https://stripe.com/pricing |
| RevenueCat | https://www.revenuecat.com/pricing/ |
| Sentry | https://sentry.io/pricing/ |
| PostHog | https://posthog.com/pricing |
| Pusher | https://pusher.com/channels/pricing/ |
| OneSignal | https://onesignal.com/pricing |
| Upstash | https://upstash.com/pricing |
| Pinecone | https://www.pinecone.io/pricing/ |
| Cloudflare | https://www.cloudflare.com/plans/ |
| OpenAI | https://openai.com/api/pricing/ |
| Anthropic | https://www.anthropic.com/pricing |
| Google Gemini API | https://ai.google.dev/pricing |

> **查核日期規則**：報告的「官方資訊查核」表一定要填「查核日期：YYYY-MM-DD」。上面這些是**入口連結**，不是即時價格。每次產報告都要當作價格可能已變動，重新開頁確認；不能把上一份報告的數字直接複製。

如果當下不能連網查核，在報告最前面明確寫：

> 以下為基於使用者提供資料與一般風險模型的初步檢查，價格與限制需依官方頁重新查核，不能直接對外引用。

## AI API 成本估算（vibe coding 最常見的帳單黑洞）

多數 vibe coding 產品靠 LLM 運作，AI API 成本通常是**第一個失控**的項目，值得單獨估。估算時說清楚假設，用區間，不假裝精準：

1. **每次操作的 token 量**：input（含 system prompt、RAG 塞進去的 context、對話歷史）+ output。RAG 與長對話歷史會讓 input 暴增。
2. **每位使用者的操作頻率**：一天幾次、每次幾輪。
3. **模型單價**：查官方 pricing（input / output 分開計價，通常 output 較貴）。
4. **成本 = 使用者數 × 頻率 × (input tokens × input 單價 + output tokens × output 單價)**。

要特別提醒使用者的風險：

- **沒有 rate limit / 用量上限** → 單一使用者或 bot 可以灌爆帳單。建議加 per-user quota 與 spending cap。
- **context 越堆越大** → 長對話或大 RAG 讓每次呼叫變貴，成本非線性成長。
- **key 放前端** → 直接被盜刷。務必 server-side 呼叫。
- **免費 credit 用完** → 很多人試用期沒感覺，正式上線才發現要綁卡。

輸出成本時用「100 / 500 / 1000 使用者」三檔區間，並標明「數字依官方 pricing 重新查核」。
