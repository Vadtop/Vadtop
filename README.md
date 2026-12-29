[![Vadim Titov · Business Automation & AI](https://raw.githubusercontent.com/Vadtop/Vadtop/main/profile.svg)](https://titov-ai.ru/?utm_source=github&utm_medium=referral&utm_campaign=profile)

**English** · [Russian (RU)](./README.ru.md)

# Vadim Titov · Business Automation & AI Engineer

I start by mapping the steps people do by hand and finding where someone needs to make a decision.
I build with AI and check the result against a routine case and an exception. Staff make the final call on exceptions.

I have a degree in economics and over six years of experience in marketing and analytics.
I've been building software and services since 2023.

[Portfolio](https://titov-ai.ru/?utm_source=github&utm_medium=referral&utm_campaign=profile) · [Case studies](https://titov-ai.ru/cases/?utm_source=github&utm_medium=referral&utm_campaign=profile)

## Selected work

### Document search

I built a [search service for SaaS support](https://titov-ai.ru/cases/rag-mikroservis-tehpodderzhki/?utm_source=github&utm_medium=referral&utm_campaign=profile). I fixed a bug that dropped the original question on short follow-ups and checked the same conversations again.

### AI agents

My [assistant for incoming requests](https://titov-ai.ru/cases/multiagent-obrabotka-zayavok/?utm_source=github&utm_medium=referral&utm_campaign=profile) groups messages into conversations and drafts replies. I review the terms and decide what to send.

### CRM and payments

When a product launch moves, my [Bitrix24 integration](https://titov-ai.ru/cases/bitrix24-zapusk-tovara/?utm_source=github&utm_medium=referral&utm_campaign=profile) recalculates deadlines for dependent tasks. In a separate loyalty module, retrying a points refund leaves the balance unchanged.

### Bots and web apps

My [website chat widget](https://titov-ai.ru/cases/widget/?utm_source=github&utm_medium=referral&utm_campaign=profile) answers questions using company documents and records consent. The [Telegram storefront demo](https://titov-ai.ru/cases/telegram-mini-app-magazin/?utm_source=github&utm_medium=referral&utm_campaign=profile) shows the cart and order status.

### Procurement and data

My [tender screening prototype](https://titov-ai.ru/cases/monitoring-tenderov/?utm_source=github&utm_medium=referral&utm_campaign=profile) matches procurement notices against a supplier's catalog and ranks them for review. A separate tool [drafts DOCX forms](https://titov-ai.ru/cases/zapolnenie-tenderov/?utm_source=github&utm_medium=referral&utm_campaign=profile) for a specialist to check before submission. For marketplace sellers, the [WB + Ozon procurement demo](https://vadtop.github.io/wb-ozon-procurement-demo/) ([repo](https://github.com/Vadtop/wb-ozon-procurement-demo)) calculates stock needs across 3 accounts, builds an order plan with XLSX export, and previews Telegram summaries.

## Two checks you can read

- [Invoice revision](https://github.com/Vadtop/1c-invoice-reconcile-demo/blob/e68cc9253b37ea8d157b7cdd02e3a5b22f10683b/tests/test_duplicates_and_conflicts.py#L98-L113) · A line item's quantity changes while the invoice key and total stay the same. The demo flags the revision for manual review.
- [Double debit in a bank statement](https://github.com/Vadtop/1c-bank-dds-reconcile-demo/blob/d1f83c90378130e490a8179ce84d5acf31fd9f8f/tests/test_reconciler_and_duplicates.py#L501-L528) · The cash flow demo matches the first payment to request ZR-00416 and flags a second debit of RUB 54,000 against that request.

Both 1C demos use fictional data and simulate read-only access to 1C via OData v3.

## Tools and contact

Python, FastAPI, PostgreSQL, Redis, pytest · LangGraph, pgvector, Ragas · JavaScript, TypeScript, React, Next.js

[Message me on Telegram](https://t.me/vadimka163) about a task you do by hand. A fictional example is enough.
