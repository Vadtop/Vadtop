[![Вадим Титов · Автоматизация бизнеса и ИИ](https://raw.githubusercontent.com/Vadtop/Vadtop/main/profile.svg)](https://titov-ai.ru/?utm_source=github&utm_medium=referral&utm_campaign=profile)

[English](./README.md) · **Русский**

# Вадим Титов · Инженер по автоматизации бизнес-процессов и ИИ

Собираю Python-бэкенды, RAG-сервисы, интеграции с CRM/ERP и ИИ-конвейеры с контролем человека (human-in-the-loop).
Каждую интеграцию проверяю на типовом сценарии и исключениях (дубли, ревизии, повторы); в спорных случаях решение принимает сотрудник.

[Сайт](https://titov-ai.ru/?utm_source=github&utm_medium=referral&utm_campaign=profile) · [Кейсы](https://titov-ai.ru/cases/?utm_source=github&utm_medium=referral&utm_campaign=profile) · [Telegram](https://t.me/vadimka163)

## Открытые демо и код

| Проект | Ссылки | Что внутри и проверки | Стек |
| --- | --- | --- | --- |
| **Закупки WB + Ozon** | [Репо](https://github.com/Vadtop/wb-ozon-procurement-demo) · [Демо](https://vadtop.github.io/wb-ozon-procurement-demo/) | План закупок по 3 кабинетам (14 SKU), выгрузка XLSX, превью сводки для Telegram · **18 тестов** | Python, FastAPI, SQLite, openpyxl, Tabler UI |
| **Сверка выписки и ДДС (1С)** | [Репо](https://github.com/Vadtop/1c-bank-dds-reconcile-demo) · [Демо](https://vadtop.github.io/1c-bank-dds-reconcile-demo/) | Имитация read-only OData v3, поиск двойных списаний и частичных оплат, `Decimal` · **896 тестов** | Python, FastAPI, pytest, Decimal, XLSX |
| **Сверка PDF-счетов с 1С** | [Репо](https://github.com/Vadtop/1c-invoice-reconcile-demo) · [Демо](https://vadtop.github.io/1c-invoice-reconcile-demo/) | Разбор PDF и сверка с заказами 1С, проверка НДС, дубль vs ревизия, Excel без формул · **172 теста** | Python, FastAPI, pdfplumber, pytest |
| **Планирование закупок (ERP)** | [Репо](https://github.com/Vadtop/zakupki-plan) · [Демо](https://vadtop.github.io/zakupki-plan/) | Расчёт потребности, дефицита и избытка остатков по выгрузке ERP с фильтрами приоритетов | Python, pandas, HTML/JS |

## Продакшн-системы (Private / NDA)

- **RAG-микросервис техподдержки SaaS** — мультитенантный гибридный поиск + MMR + output guard; убрана потеря контекста на коротких уточнениях; HyDE и zero-shot реранкер проверялись под флагами на метриках Ragas и откачены как не давшие прироста. ([Кейс](https://titov-ai.ru/cases/rag-mikroservis-tehpodderzhki/?utm_source=github&utm_medium=referral&utm_campaign=profile))
- **Система поиска по нормативным актам для юридической компании** — закрытый проект под NDA.
- **Автоматизация Битрикс24** — интеграция через REST API (`OnTaskUpdate`): каскадный пересчёт сроков связанных задач при сдвиге родительской, автопереход стадий, дашборд загрузки команды. ([Кейс](https://titov-ai.ru/cases/bitrix24-zapusk-tovara/?utm_source=github&utm_medium=referral&utm_campaign=profile))
- **Мультиагентная обработка заявок и коммуникаций (VPS 24/7)** — 4 Docker-контейнера без открытых портов, роутинг LLM + шаг самокритики, секретарь в Telegram Business со склейкой сообщений и ручным подтверждением отправки. ([Кейс](https://titov-ai.ru/cases/multiagent-obrabotka-zayavok/?utm_source=github&utm_medium=referral&utm_campaign=profile))
- **Чат-виджет для сайта и тендерные инструменты** — ответы по документам компании и журнал согласий 152-ФЗ ([Кейс](https://titov-ai.ru/cases/widget/?utm_source=github&utm_medium=referral&utm_campaign=profile)), отбор закупок 44-ФЗ/223-ФЗ и черновики форм DOCX ([Кейс](https://titov-ai.ru/cases/monitoring-tenderov/?utm_source=github&utm_medium=referral&utm_campaign=profile)), идемпотентный модуль начисления/возврата баллов.

## Стек

- **Бэкенд и данные:** Python, FastAPI, PostgreSQL, SQLite, Redis, SQLAlchemy, pandas, pytest, 1C OData v3, Битрикс24 / amoCRM API
- **ИИ и RAG:** LangGraph, pgvector, Ragas, OpenRouter / OpenAI / Anthropic / YandexGPT API, structured outputs, evals
- **Фронтенд и эксплуатация:** TypeScript, React, Next.js, Astro, Docker, Nginx, Linux VPS, GitHub Actions

## Связь

[Telegram @vadimka163](https://t.me/vadimka163) · [titov-ai.ru](https://titov-ai.ru/?utm_source=github&utm_medium=referral&utm_campaign=profile) — напишите, какую задачу делаете вручную (вымышленного примера достаточно).
