<p align="right">
  <strong>English</strong> | <a href="./README.zh-TW.md">繁體中文</a>
</p>

# vibe-coding-risk-check

`vibe-coding-risk-check` is a Codex / Claude Code style skill for auditing vibe coding and AI-assisted coding projects before beta, public launch, monetization, or app store submission.

It helps non-engineering builders understand which third-party services their AI-built product depends on, which free-plan or quota limits may break first, and what must be checked before real users arrive.

## What It Checks

- Auth: Clerk, Supabase Auth, Firebase Auth, Auth0, Kinde, Better Auth
- Database: Supabase, Firebase, Neon, PlanetScale, Postgres, MongoDB
- Hosting: Vercel, Netlify, Cloudflare, Railway, Render, Fly.io
- Storage: Supabase Storage, Firebase Storage, S3, Cloudinary, R2, UploadThing
- Email: Resend, SendGrid, Postmark, Mailgun, SES, SMTP
- Payment: Stripe, RevenueCat, Apple IAP, Google Play Billing, Paddle, Lemon Squeezy
- Analytics: Sentry, PostHog, Firebase Analytics, Crashlytics, Vercel Analytics
- Mobile: Expo, EAS, React Native, App Store Connect, Google Play Console
- AI API: OpenAI, Anthropic, Gemini, Vercel AI SDK, LangChain, LangGraph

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

## Skill File

See [`SKILL.md`](SKILL.md).

## Intended Use

This skill is designed as a reusable workflow asset for Vibe Coding education, onboarding, launch review, and service-risk audits.
