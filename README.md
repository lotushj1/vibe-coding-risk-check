<p align="right">
  <strong>English</strong> | <a href="./README.zh-TW.md">繁體中文</a>
</p>

# vibe-coding-risk-check

`vibe-coding-risk-check` is a Codex / Claude Code style skill for auditing vibe coding and AI-assisted coding projects before beta, public launch, monetization, or app store submission.

It helps non-engineering builders understand which third-party services their AI-built product depends on, which free-plan or quota limits may break first, and what must be checked before real users arrive.

## What It Checks

- Auth: Clerk, Supabase Auth, Firebase Auth, Auth0, Kinde, Better Auth, NextAuth
- Database: Supabase, Firebase, Neon, PlanetScale, Turso, Postgres, MongoDB
- Serverless DB connections: pooler / connection-exhaustion risk on serverless + Postgres
- Hosting: Vercel, Netlify, Cloudflare, Railway, Render, Fly.io
- Bandwidth / image optimization: Vercel egress, `next/image`, Cloudinary
- Storage: Supabase Storage, Firebase Storage, S3, Cloudinary, R2, UploadThing
- Email: Resend, SendGrid, Postmark, Mailgun, SES, SMTP
- SMS / OTP: Twilio, Vonage, MessageBird
- Payment: Stripe, RevenueCat, Apple IAP, Google Play Billing, Paddle, Lemon Squeezy
- Realtime / push: Supabase Realtime, Pusher, Ably, Liveblocks, OneSignal, Expo Push
- Background jobs / cron: Inngest, Trigger.dev, QStash, Vercel Cron
- Cache / queue: Upstash Redis, Redis, BullMQ
- Bot protection / rate limit: Cloudflare Turnstile, reCAPTCHA, hCaptcha, Arcjet
- Vector DB / RAG: Pinecone, Weaviate, Qdrant, Upstash Vector, pgvector
- Analytics: Sentry, PostHog, Firebase Analytics, Crashlytics, Vercel Analytics
- Mobile: Expo, EAS, React Native, App Store Connect, Google Play Console
- AI API: OpenAI, Anthropic, Gemini, Vercel AI SDK, LangChain, LangGraph (with token-cost estimation)

## Inputs

Use this skill when the user provides one or more of:

- Product description
- README
- `package.json`
- `env.example`
- Tool or service list
- Launch / beta / monetization context

## Output

The skill outputs a report only. It does not modify the user's project.

Report sections include:

- Project status summary
- Detected services
- Risk matrix
- Official pricing / limits verification table
- 100 / 500 / 1000 user estimate
- Prototype / Alpha / Beta / Public Launch / Monetization checklist
- Gaps and next steps

## Installation

Copy this repo into your agent's skills directory so the skill is discovered automatically:

```bash
# Claude Code
git clone https://github.com/lotushj1/vibe-coding-risk-check.git \
  ~/.claude/skills/vibe-coding-risk-check
```

Then in a session just describe your project (paste a README, `package.json`, `env.example`, or a service list) and ask it to check launch risk — the skill triggers on those inputs.

## Repository Structure

```
SKILL.md                      Workflow and principles (entry point)
references/
  services.md                 Detection rules, official pricing URLs, AI token-cost model
  report-template.md          Report skeleton and risk-level definitions
  checklists.md               Five-stage launch checklist defaults
examples/
  sample-report.md            A filled-in example report
```

`SKILL.md` stays lean; detailed knowledge lives in `references/` and is loaded on demand (progressive disclosure).

## Intended Use

This skill is designed as a reusable workflow asset for Vibe Coding education, onboarding, launch review, and service-risk audits.

## License

MIT — see [`LICENSE`](LICENSE).
