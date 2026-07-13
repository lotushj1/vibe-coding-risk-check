# 範例報告

這是 `vibe-coding-risk-check` 的一份範例輸出，情境為「Next.js + Clerk + Supabase + Vercel + Resend 的 SaaS MVP，準備開 beta」。用途是示範輸出風格與結構，**內容為示意，價格與限制皆需依官方頁重新查核**。

---

> 以下為基於使用者提供資料與一般風險模型的初步檢查，價格與限制需依官方頁重新查核，不能直接對外引用。

# Vibe Coding 服務風險檢查報告

## 1. 摘要

- 專案狀態：beta 前
- 主要風險：Email 驗證信共用額度、serverless 直連 Postgres 連線耗盡、AI API 無用量上限
- 最先可能爆的限制：Resend 免費方案的每日 / 每月寄信量
- 是否適合 public launch：尚未，建議先補 rate limit、connection pooler、billing alert

## 2. 偵測到的服務

| 類別 | 服務 | 偵測依據 | 用途 | 查核狀態 |
|---|---|---|---|---|
| Auth | Clerk | `@clerk/nextjs`、`NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | 註冊 / 登入 | 需查方案 MAU 上限 |
| Database | Supabase (Postgres) | `DATABASE_URL`、`@supabase/supabase-js` | 主資料庫 | 需查免費方案容量 / 連線數 |
| Serverless DB 連線 | Supabase + Vercel Functions | 直連 host 無 `-pooler` | 疑似未走 pooler | 高風險，需人工確認 |
| Hosting | Vercel | `vercel.json`、`next` | 部署 | 需查 bandwidth / function 限制 |
| Email | Resend | `resend`、`RESEND_API_KEY` | 驗證信 / 通知信 | 需查免費寄信量 |
| AI API | OpenAI | `openai`、`OPENAI_API_KEY` | 產生內容 | 無 rate limit，需人工確認 |

疑似缺口：未見 error monitoring（Sentry / PostHog）、未見 bot 防護。

## 3. 風險矩陣

| 風險等級 | 類別 | 問題 | 為什麼重要 | 建議動作 |
|---|---|---|---|---|
| 高 | Serverless DB | 直連 Postgres 未走 pooler | 併發一高就連線耗盡、註冊登入全掛 | 改用 Supabase pooler（`?pgbouncer=true`）或 connection string 換 `-pooler` host |
| 高 | AI API | OpenAI 無 per-user 用量上限 | 單一使用者或 bot 可灌爆帳單 | 加 per-user quota、spending cap，key 只在 server 端 |
| 中 | Email | 驗證信 / 忘記密碼信 / 通知信共用 Resend 額度 | 額度爆掉會擋新註冊 | 拆寄信用途、監控用量、預留付費升級 |
| 中 | 監控 | 無 error monitoring | 線上出錯無感知 | 接 Sentry 或 PostHog |
| 低 | 安全 | 未見 bot 防護 | 註冊 / API 可能被灌 | public launch 前加 Turnstile 或 rate limit |

## 4. 官方資訊查核

查核日期：（產報告時填入實際日期）

| 服務 | 官方 URL | 目前可引用的限制摘要 | 需人工確認 |
|---|---|---|---|
| Clerk | https://clerk.com/pricing | 依查核當日為準 | ✅ MAU 上限 |
| Supabase | https://supabase.com/pricing | 依查核當日為準 | ✅ 容量 / 連線數 |
| Vercel | https://vercel.com/docs/limits | 依查核當日為準 | ✅ bandwidth / 函式時間 |
| Resend | https://resend.com/docs/knowledge-base/account-quotas-and-limits | 依查核當日為準 | ✅ 每日 / 每月寄信量 |
| OpenAI | https://openai.com/api/pricing/ | 依查核當日為準 | ✅ 模型單價 |

## 5. 100 / 500 / 1000 使用者估算

| 規模 | 可能先爆的限制 | 成本區間 | 建議 |
|---|---|---|---|
| 100 使用者 | serverless DB 連線、Resend 免費寄信量 | 多數服務仍在免費層，AI API 依用量 | 先開 pooler、監控寄信量 |
| 500 使用者 | Clerk MAU、Resend 額度、OpenAI 成本 | 部分服務進付費層 | 設 billing alert、AI 用量上限 |
| 1000 使用者 | Supabase 容量 / 連線、Vercel bandwidth、AI API | 多項服務付費，AI 成本為大宗 | 全面設 spending cap、評估升級方案 |

> 成本數字需依各服務官方 pricing 重新試算，此處僅為相對風險排序。

## 6. 上線前 Checklist

### Beta
- [ ] serverless + Postgres 走 connection pooler
- [ ] AI API / email 有 per-user rate limit 或用量上限
- [ ] 加上 error monitoring 與客服回報入口
- [ ] 預估 100 / 500 / 1000 使用者成本

### Public Launch
- [ ] 設定 billing alert 或 usage alert
- [ ] 補 privacy policy、terms、support email
- [ ] 加上 bot 防護（Turnstile / reCAPTCHA / rate limit）

## 7. 缺口與下一步

- 確認 Supabase 連線字串是否已走 pooler（目前疑似未走，最高優先）。
- 幫 OpenAI 呼叫加上 per-user 用量上限與 server-side key。
- 補 error monitoring（Sentry / PostHog）。
- 到各官方 pricing 頁填入實際數字後，再更新第 4、5 區塊。
