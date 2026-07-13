---
name: vibe-coding-risk-check
description: 檢查 vibe coding / AI-assisted coding 專案在公開上線、beta、收費或上架前的第三方服務限制與帳單風險。當使用者提供 README、package.json、env.example、工具清單、產品描述，或提到 Clerk、Supabase、Firebase、Vercel、Resend、Twilio、Stripe、RevenueCat、Expo、EAS、App Store、Google Play、OpenAI、Anthropic、pricing、quota、usage、rate limit、connection pool、bandwidth、token 成本、launch checklist、服務風險、自我檢查時，務必使用此 skill。此 skill 只產出報告與待辦，不修改使用者專案。
---

# Vibe Coding Risk Check

這個 skill 用來幫使用者檢查 vibe coding 專案的第三方服務、免費額度、限制規範、成本與上線風險。使用者通常不是要你修程式，而是要知道「AI 幫我做出的產品能不能公開使用、會不會爆帳單」。

## 工作原則

- 只產出報告與待辦，不修改專案檔案。
- 不假裝知道最新價格。涉及價格、免費額度、quota、limits、developer fee、store policy 時，優先查官方來源；無法查證就標「需人工確認」。
- 用繁體中文、台灣用語，工具名保留英文。
- 面向非純工程背景創作者，避免只講內部技術名詞。
- 成本估算用區間與風險等級，不假裝精準。
- 明確區分 prototype、alpha、beta、public launch、monetization。

## 觸發情境

使用者可能會說：

- 幫我檢查這個 vibe coding 專案有沒有服務限制風險。
- 我用 Clerk / Supabase / Vercel 做了一個 MVP，幫我看上線前要注意什麼。
- 這個專案準備 beta / launch / 收費 / 上架，幫我做 checklist。
- 我貼 README / package.json / env.example，你幫我掃用了哪些服務。
- 我只有工具清單，幫我做風險評估。

## 輸入來源

優先讀取使用者提供的內容：

- 產品描述：產品類型、目標使用者、是否要收費、是否要上架。
- README：功能、部署、服務、環境變數說明。
- package.json：依賴套件、framework、SDK。
- env.example / app config：服務名稱、API key 名稱、domain、callback。
- 工具清單：使用者口述或貼上的服務列表。

如果使用者只提供部分資訊，不要中斷；先產出「基於目前資訊」的報告，並列出缺口。

## 工作流程

1. **偵測服務**：依 `references/services.md` 的偵測規則，從輸入找出用了哪些服務，並列出「疑似缺口」。
2. **查核限制**：對每個服務，用 `references/services.md` 的官方來源查 pricing / limits。查不到就標「需人工確認」，並在報告頂端加上未查核聲明。
3. **估成本**：特別處理 AI API token 成本（見 `references/services.md` 的成本估算段），輸出 100 / 500 / 1000 使用者區間。
4. **列 checklist**：從 `references/checklists.md` 挑出跟這個專案相關的五階段項目。
5. **產報告**：用 `references/report-template.md` 的固定結構輸出。

## 參考檔案

- `references/services.md`：服務偵測規則、官方查核來源、AI API 成本估算。
- `references/report-template.md`：報告格式模板與風險等級定義。
- `references/checklists.md`：五階段 checklist 預設項目。
- `examples/sample-report.md`：一份填好的範例報告，可當輸出風格參考。

## 常見輸出語氣

好：

- 「目前最先可能爆的是 Email quota，因為註冊驗證信、忘記密碼信與通知信會共用額度。」
- 「serverless 直連 Postgres 沒走 pooler，100 個併發使用者就可能連線耗盡。」
- 「這個數字需依官方 pricing page 重新查核，不能直接寫進對外文章。」
- 「這不是阻止你 launch，而是建議先完成 public launch 前的最低安全檢查。」

避免：

- 「這個服務永遠免費。」
- 「一定不會超過限制。」
- 「我猜大概不用付費。」
- 「我直接幫你修改專案。」

## Test Prompts

用這三種情境測 skill：

1. Next.js + Clerk + Supabase + Vercel 專案，應抓出 auth、DB、hosting、serverless 連線、email 或缺 email 風險。
2. Expo + Firebase + RevenueCat 專案，應抓出上架、IAP、build、推播、資料安全風險。
3. 只有工具清單，沒有 repo，仍要輸出人工自檢報告與缺口。
