[![Vadim Titov · Business Automation & AI](https://raw.githubusercontent.com/Vadtop/Vadtop/main/profile.svg)](https://titov-ai.ru/?utm_source=github&utm_medium=referral&utm_campaign=profile)

**English** · [Русский](./README.ru.md)

# Vadim Titov · Business Automation & AI Engineer

I build Python backends, RAG services, CRM/ERP integrations, and human-in-the-loop AI workflows for operations teams.
Every integration is verified on both happy paths and edge cases (duplicates, revisions, retries); staff keep the final call on exceptions.

[Portfolio](https://titov-ai.ru/?utm_source=github&utm_medium=referral&utm_campaign=profile) · [Case studies](https://titov-ai.ru/cases/?utm_source=github&utm_medium=referral&utm_campaign=profile) · [Telegram](https://t.me/vadimka163)

## Open Demos & Code

| Project | Links | Focus & Checks | Stack |
| --- | --- | --- | --- |
| **WB + Ozon Procurement** | [Repo](https://github.com/Vadtop/wb-ozon-procurement-demo) · [Live Demo](https://vadtop.github.io/wb-ozon-procurement-demo/) | Multi-account stock planning (3 accounts, 14 SKU), XLSX export, Telegram digest preview · **18 tests** | Python, FastAPI, SQLite, openpyxl, Tabler UI |
| **1C Bank Statement & DDS Reconciler** | [Repo](https://github.com/Vadtop/1c-bank-dds-reconcile-demo) · [Live Demo](https://vadtop.github.io/1c-bank-dds-reconcile-demo/) | Read-only OData v3 simulation, double-debit and split-payment detection, `Decimal` math · **896 tests** | Python, FastAPI, pytest, Decimal, XLSX |
| **1C PDF Invoice Reconciler** | [Repo](https://github.com/Vadtop/1c-invoice-reconcile-demo) · [Live Demo](https://vadtop.github.io/1c-invoice-reconcile-demo/) | PDF parsing vs 1C orders, VAT check, duplicate vs revision detection, formula-free Excel · **172 tests** | Python, FastAPI, pdfplumber, pytest |
| **ERP Procurement Planner** | [Repo](https://github.com/Vadtop/zakupki-plan) · [Live Demo](https://vadtop.github.io/zakupki-plan/) | Stock deficit and surplus calculation from ERP exports with priority filters | Python, pandas, HTML/JS |

## Production Systems (Private / NDA)

- **SaaS support RAG microservice** — multi-tenant hybrid search + MMR + output guard; fixed context loss on short follow-ups; tested HyDE and zero-shot reranker under feature flags via Ragas and rolled both back when evals showed no gain. ([Case](https://titov-ai.ru/cases/rag-mikroservis-tehpodderzhki/?utm_source=github&utm_medium=referral&utm_campaign=profile))
- **Regulatory document search system for a legal firm** — private retrieval service built under NDA.
- **Bitrix24 launch automation** — `OnTaskUpdate` REST integration with cascading deadline recalculation for dependent tasks, stage transitions, and team workload dashboard. ([Case](https://titov-ai.ru/cases/bitrix24-zapusk-tovara/?utm_source=github&utm_medium=referral&utm_campaign=profile))
- **Multi-agent request & messaging pipeline (24/7 VPS)** — 4 Docker containers with no exposed ports, LLM routing + self-critique, Telegram Business secretary with message batching, strict human-in-the-loop approval before sending. ([Case](https://titov-ai.ru/cases/multiagent-obrabotka-zayavok/?utm_source=github&utm_medium=referral&utm_campaign=profile))
- **Website RAG chat widget & tender tools** — company-doc chat widget with consent logging ([Case](https://titov-ai.ru/cases/widget/?utm_source=github&utm_medium=referral&utm_campaign=profile)), 44-FZ/223-FZ tender screening and DOCX form autofill ([Case](https://titov-ai.ru/cases/monitoring-tenderov/?utm_source=github&utm_medium=referral&utm_campaign=profile)), and an idempotent loyalty points module.

## Stack

- **Backend & Data:** Python, FastAPI, PostgreSQL, SQLite, Redis, SQLAlchemy, pandas, pytest, 1C OData v3, Bitrix24 / amoCRM APIs
- **AI & RAG:** LangGraph, pgvector, Ragas, OpenRouter / OpenAI / Anthropic / YandexGPT APIs, structured outputs, evals
- **Frontend & Ops:** TypeScript, React, Next.js, Astro, Docker, Nginx, Linux VPS, GitHub Actions

## Contact

[Telegram @vadimka163](https://t.me/vadimka163) · [titov-ai.ru](https://titov-ai.ru/?utm_source=github&utm_medium=referral&utm_campaign=profile) — send a manual workflow or a fictional sample case.
