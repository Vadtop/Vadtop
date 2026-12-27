[![Vadim Titov · Business Automation & AI](https://raw.githubusercontent.com/Vadtop/Vadtop/main/profile.svg)](https://titov-ai.ru/?utm_source=github&utm_medium=referral&utm_campaign=profile)

I automate sales, purchasing and support. My Python services calculate totals and stock levels, verify payment details and prevent duplicates. I use AI to search documents and draft replies for human review.

I have a degree in economics and spent over six years in performance marketing and analytics, including time leading a small team. Before I build a system, I look at where leads get lost and what manual work costs the business.

<div align="right"><strong>English</strong> · <a href="https://github.com/Vadtop/Vadtop/blob/main/README.ru.md">Русский</a></div>

[Portfolio](https://titov-ai.ru/?utm_source=github&utm_medium=referral&utm_campaign=profile) · [Case studies](https://titov-ai.ru/cases/?utm_source=github&utm_medium=referral&utm_campaign=profile) · [Message me on Telegram](https://t.me/vadimka163)

## What I automate

| Workflow | Example |
| --- | --- |
| Sales & CRM | [Website leads](https://titov-ai.ru/cases/zayavki-v-crm-bez-dublej/?utm_source=github&utm_medium=referral&utm_campaign=profile) enter the CRM once. Reps [update deal status](https://titov-ai.ru/cases/amocrm-telegram-bot/?utm_source=github&utm_medium=referral&utm_campaign=profile) in Telegram. |
| Support | [SaaS support search](https://titov-ai.ru/cases/rag-mikroservis-tehpodderzhki/?utm_source=github&utm_medium=referral&utm_campaign=profile) keeps the conversation in context even when a follow-up is just a few words. |
| Finance | [Invoice reconciliation in 1C](https://titov-ai.ru/cases/sverka-schetov-1c/?utm_source=github&utm_medium=referral&utm_campaign=profile) flags price discrepancies before payment. A bank statement check catches duplicate debits. |
| Purchasing & tenders | Using an ERP export, buyers see what to order next. [Bid teams](https://titov-ai.ru/cases/monitoring-tenderov/?utm_source=github&utm_medium=referral&utm_campaign=profile) get a shortlist of relevant tenders. |
| Marketing & data | A [price scraper](https://titov-ai.ru/cases/parser-cen-konkurentov/?utm_source=github&utm_medium=referral&utm_campaign=profile) updates a spreadsheet and sends price increases and stock changes to Telegram. |
| Project management | When a product launch moves, [Bitrix24](https://titov-ai.ru/cases/bitrix24-zapusk-tovara/?utm_source=github&utm_medium=referral&utm_campaign=profile) recalculates deadlines for dependent tasks. |
| Documents & consent | A [YandexGPT bot](https://titov-ai.ru/cases/rag-bot-yandexgpt/?utm_source=github&utm_medium=referral&utm_campaign=profile) answers questions using an educational institution’s documents. A [website chat widget](https://titov-ai.ru/cases/widget/?utm_source=github&utm_medium=referral&utm_campaign=profile) logs consent. |

## Try the demos

The demos and case studies are in Russian. Both 1C demos use fictional data and simulate read-only 1C / ERP access via OData v3.

| Demo | What to look for | Code |
| --- | --- | --- |
| [Purchase plan](https://vadtop.github.io/zakupki-plan/) | Which items could run out before the next delivery? | [Python](https://github.com/Vadtop/zakupki-plan) |
| [PDF invoices](https://titov-ai.ru/demo-sajty/1c-sverka/) | The order lists ₽100 per unit. The invoice says ₽115. The report flags the line. | [172 tests](https://github.com/Vadtop/1c-invoice-reconcile-demo) |
| [Bank statement](https://vadtop.github.io/1c-bank-dds-reconcile-demo/) | Why is payment #515 flagged as a duplicate? | [896 tests](https://github.com/Vadtop/1c-bank-dds-reconcile-demo) |

[Export a catalog to CSV](https://titov-ai.ru/parser/?utm_source=github&utm_medium=referral&utm_campaign=profile) · [Check a website](https://titov-ai.ru/proverka/?utm_source=github&utm_medium=referral&utm_campaign=profile) · [See which companies an AI model recommends](https://titov-ai.ru/neyroset/?utm_source=github&utm_medium=referral&utm_campaign=profile)

<details>
<summary><strong>Payments and integrations</strong> · webhook retries, refunds and invoice checks</summary>

In my amoCRM demo, the service saves the event in PostgreSQL before acknowledging the webhook. A queue retries failed Telegram deliveries. A duplicate webhook won’t create a second deal card.

Two invoices can share a number, date and total even if a line item quantity changed. [This test](https://github.com/Vadtop/1c-invoice-reconcile-demo/blob/main/tests/test_duplicates_and_conflicts.py#L98-L113) checks that the system recognizes the revision and flags it for human review.

Both 1C demos use `Decimal` for money, export formula-free XLSX reports and expose results through read-only MCP servers. The table shows the number of pytest tests in each project.

In my loyalty points system, retrying a refund leaves the balance unchanged. I use idempotent transactions and a PostgreSQL uniqueness constraint (`UniqueConstraint`) to prevent duplicate refunds.

</details>

<details>
<summary><strong>Client work</strong> · search, product catalogs, Bitrix24 and documents</summary>

- I built a multi-tenant RAG service for SaaS support with hybrid search and MMR. I fixed a bug that lost context on short follow-ups. I rolled back HyDE and a zero-shot reranker after Ragas showed no improvement on the evaluation set.
- For an educational institution, I deployed a YandexGPT retrieval bot on infrastructure hosted in Russia.
- A catalog audit traced poor recommendations to the step after text search, where the system matched substitute products by their specifications.
- In Bitrix24, I used the REST API and `OnTaskUpdate` to recalculate dependent deadlines. I also automated stage changes and built a team workload dashboard.

Other delivered projects

- система поиска по нормативным актам для юридической компании
- automated checks for basic Roskomnadzor website requirements
- an assistant that drafts replies to business emails

</details>

<details>
<summary><strong>Systems I run</strong> · LLM agents, chat, site search and marketing</summary>

My agents filter incoming requests and draft replies that I can review and edit before sending. My Telegram Business assistant groups consecutive messages and filters out duplicate replies.

My embeddable chat widget answers questions from a company knowledge base and logs consent for data processing under Russia’s 152-FZ. For site search I added API keys, quotas and reranking with `bge-reranker-v2-m3`.

My [web crawler](https://titov-ai.ru/cases/crawler/?utm_source=github&utm_medium=referral&utm_campaign=profile) tries several extraction methods in sequence to isolate the main text. For a client, I turned an equipment catalog into a structured knowledge base.

For my blog, I built a [Wordstat API tool](https://titov-ai.ru/cases/seo-stati-wordstat/?utm_source=github&utm_medium=referral&utm_campaign=profile) that finds topics and blocks publication if the title or URL is already in use.

</details>

<details>
<summary><strong>Purchasing and tenders</strong> · order quantities and document preparation</summary>

Python calculates order quantities from an ERP export and accounts for seasonal demand. An optional language model explains the plan. If it introduces an extra number or date, the service replaces the explanation with a template.

```mermaid
flowchart LR
    A["Calculation from ERP data"] --> B["Order plan"]
    A --> C{"Do numbers and dates in the AI text match?"}
    C -->|Yes| D["Model output"]
    C -->|No| E["Template"]
```

My prototype collects tenders under Russia’s 44-FZ and 223-FZ, filters them by product range and gives each an initial assessment. A separate tool [fills DOCX forms](https://titov-ai.ru/cases/zapolnenie-tenderov/?utm_source=github&utm_medium=referral&utm_campaign=profile) with supplier details for a person to review before submission. [Code](https://github.com/Vadtop/tender-autofill)

</details>

<details>
<summary><strong>Public code</strong> · RAG, LoRA, GraphRAG and tool calling</summary>

- [Hybrid search](https://github.com/Vadtop/sql-rag-pipeline) combines PostgreSQL keyword matches with Qdrant vector search and returns answers with sources.
- [Qwen fine-tuning](https://github.com/Vadtop/llm-finetuning-demo) lets you compare responses from the base model and the LoRA version through FastAPI.
- [GraphRAG](https://github.com/Vadtop/graphrag-demo) extracts relationships from text and translates questions into Cypher queries for Neo4j.
- [Support assistant](https://titov-ai.ru/cases/bot-podderzhki-fintech/?utm_source=github&utm_medium=referral&utm_campaign=profile) chooses between FAQ search and a loan payment calculator. [Code](https://github.com/Vadtop/support-assistant-function-calling)

</details>

## Stack

- **Backend & data** · Python, FastAPI, PostgreSQL, Redis, pandas, Playwright, Docker, pytest
- **AI & search** · LangGraph, Ragas, pgvector, Qdrant, Neo4j, PyTorch, LoRA
- **Integrations** · 1C / ERP via OData, Bitrix24, amoCRM, Telegram, n8n, MCP

## Contact

[Message me on Telegram](https://t.me/vadimka163) with the step you do manually and the result you need. An anonymized example is enough to start. [titov-ai.ru](https://titov-ai.ru/?utm_source=github&utm_medium=referral&utm_campaign=profile)
