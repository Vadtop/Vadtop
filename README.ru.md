[![Вадим Титов · Инженер по автоматизации бизнеса и внедрению ИИ](https://raw.githubusercontent.com/Vadtop/Vadtop/main/profile.svg)](https://titov-ai.ru/?utm_source=github&utm_medium=referral&utm_campaign=profile)

Автоматизирую продажи, закупки и поддержку. Мои сервисы на Python считают суммы и остатки, проверяют реквизиты и отсекают дубли. ИИ ищет ответы в документах и готовит черновики для проверки перед отправкой.

Я экономист по образованию. Больше шести лет занимался интернет-рекламой и аналитикой, руководил небольшой командой. Перед разработкой выясняю, где теряются заявки и во сколько обходится ручная работа.

<div align="right"><a href="https://github.com/Vadtop">English</a> · <strong>Русский</strong></div>

[Сайт](https://titov-ai.ru/?utm_source=github&utm_medium=referral&utm_campaign=profile) · [Все кейсы](https://titov-ai.ru/cases/?utm_source=github&utm_medium=referral&utm_campaign=profile) · [Написать в Telegram](https://t.me/vadimka163)

## Что я автоматизирую

| Направление | Пример работы |
| --- | --- |
| Продажи и CRM | [Заявка с сайта](https://titov-ai.ru/cases/zayavki-v-crm-bez-dublej/?utm_source=github&utm_medium=referral&utm_campaign=profile) попадает в CRM один раз. Менеджер [меняет статус сделки](https://titov-ai.ru/cases/amocrm-telegram-bot/?utm_source=github&utm_medium=referral&utm_campaign=profile) в Telegram. |
| Поддержка | [Поиск по документации SaaS](https://titov-ai.ru/cases/rag-mikroservis-tehpodderzhki/?utm_source=github&utm_medium=referral&utm_campaign=profile) сохраняет контекст, даже если клиент уточняет вопрос парой слов. |
| Финансы и учёт | [Сверка с 1С](https://titov-ai.ru/cases/sverka-schetov-1c/?utm_source=github&utm_medium=referral&utm_campaign=profile) выявляет завышенную цену до оплаты. В выписке сервис находит повторные списания. |
| Закупки и тендеры | По выгрузке ERP закупщик видит, что пора заказать. [Тендерный отдел](https://titov-ai.ru/cases/monitoring-tenderov/?utm_source=github&utm_medium=referral&utm_campaign=profile) получает список подходящих закупок. |
| Маркетинг и данные | [Парсер цен](https://titov-ai.ru/cases/parser-cen-konkurentov/?utm_source=github&utm_medium=referral&utm_campaign=profile) обновляет таблицу и сообщает в Telegram, что подорожало или пропало из продажи. |
| Управление задачами | При переносе даты запуска товара [Битрикс24](https://titov-ai.ru/cases/bitrix24-zapusk-tovara/?utm_source=github&utm_medium=referral&utm_campaign=profile) пересчитывает сроки связанных задач. |
| Документы и согласия | [Бот на YandexGPT](https://titov-ai.ru/cases/rag-bot-yandexgpt/?utm_source=github&utm_medium=referral&utm_campaign=profile) отвечает по документам учебного заведения. [Чат на сайте](https://titov-ai.ru/cases/widget/?utm_source=github&utm_medium=referral&utm_campaign=profile) ведёт журнал согласий. |

## Демо в браузере

Кейсы и демо на русском. Обе сверки работают на вымышленных данных и имитируют чтение из 1С/ERP через OData v3.

| Демо | Что посмотреть | Код |
| --- | --- | --- |
| [План закупок](https://vadtop.github.io/zakupki-plan/) | Каких товаров может не хватить до следующей поставки? | [Python](https://github.com/Vadtop/zakupki-plan) |
| [Счета в PDF](https://titov-ai.ru/demo-sajty/1c-sverka/) | В заказе цена за штуку 100 ₽, в счёте 115 ₽. Отчёт выделяет расхождение. | [172 теста](https://github.com/Vadtop/1c-invoice-reconcile-demo) |
| [Выписка](https://vadtop.github.io/1c-bank-dds-reconcile-demo/) | Почему платёж № 515 отмечен как повторное списание? | [896 тестов](https://github.com/Vadtop/1c-bank-dds-reconcile-demo) |

[Выгрузить каталог в CSV](https://titov-ai.ru/parser/?utm_source=github&utm_medium=referral&utm_campaign=profile) · [Проверить сайт](https://titov-ai.ru/proverka/?utm_source=github&utm_medium=referral&utm_campaign=profile) · [Узнать, кого рекомендует ИИ](https://titov-ai.ru/neyroset/?utm_source=github&utm_medium=referral&utm_campaign=profile)

<details>
<summary><strong>Деньги и интеграции</strong> · повторные вебхуки, возвраты и проверка счетов</summary>

В демо с amoCRM сервис сохраняет событие в PostgreSQL до ответа на вебхук. Если Telegram недоступен, сервис повторяет отправку из очереди. Повторный вебхук не создаёт вторую карточку сделки.

Номер, дата и сумма счёта совпали, а количество товара в строке изменилось. [Этот автотест](https://github.com/Vadtop/1c-invoice-reconcile-demo/blob/main/tests/test_duplicates_and_conflicts.py#L98-L113) проверяет, что система отличит новую версию от дубля и отправит счёт на ручную проверку.

В обоих демо 1С суммы считаю через `Decimal`, отчёты выгружаю в XLSX без формул. Через MCP результаты доступны только для чтения. В таблице указано число тестов pytest.

В бонусном движке повторный запрос на возврат не меняет баланс второй раз. За это отвечают идемпотентная обработка транзакций и ограничение уникальности в PostgreSQL (`UniqueConstraint`).

</details>

<details>
<summary><strong>Коммерческие проекты</strong> · поиск, каталоги, Битрикс24 и документы</summary>

- Для техподдержки SaaS я собрал RAG-микросервис с разделением данных клиентов, гибридным поиском и MMR. Исправил потерю контекста в коротких уточнениях. HyDE и zero-shot реранкер откатил после замеров в Ragas. На контрольной выборке они не дали прироста.
- Для учебного заведения развернул RAG-бота на YandexGPT в российской инфраструктуре.
- При аудите каталога выяснил, почему система предлагает неподходящие товары. Ошибки возникали уже после текстового поиска, при подборе аналогов по характеристикам.
- В Битрикс24 через REST API настроил каскадный пересчёт сроков по `OnTaskUpdate`, переходы между стадиями и дашборд загрузки команды.

Другие сданные работы

- система поиска по нормативным актам для юридической компании
- автоматическая проверка сайта по базовым требованиям Роскомнадзора
- ассистент для подготовки ответов на деловые письма

</details>

<details>
<summary><strong>Мои системы</strong> · LLM-агенты, чат, поиск по сайту и маркетинг</summary>

Мои агенты отбирают заявки и готовят черновики ответов. Я могу проверить и поправить текст перед отправкой. Ассистент в Telegram Business объединяет сообщения, которые приходят подряд, и отсеивает повторные ответы.

Встраиваемый чат-виджет отвечает по базе знаний компании и ведёт журнал согласий на обработку данных по 152-ФЗ. Для поиска по сайту я добавил API-ключи, квоты и повторное ранжирование через `bge-reranker-v2-m3`.

[Краулер](https://titov-ai.ru/cases/crawler/?utm_source=github&utm_medium=referral&utm_campaign=profile) по очереди пробует несколько способов извлечь основной текст страницы. Для заказчика я собрал из каталога оборудования структурированную базу знаний.

Для блога я сделал [сервис на основе Wordstat API](https://titov-ai.ru/cases/seo-stati-wordstat/?utm_source=github&utm_medium=referral&utm_campaign=profile). Он подбирает темы и блокирует публикацию, если заголовок или адрес статьи уже занят.

</details>

<details>
<summary><strong>Закупки и тендеры</strong> · расчёт потребности и подготовка документов</summary>

Python рассчитывает объёмы заказа по выгрузке ERP с учётом сезонности. Языковую модель можно подключить для пояснений. Если в тексте появляется лишнее число или дата, сервис подставляет пояснение по шаблону.

```mermaid
flowchart LR
    A["Расчёт по данным ERP"] --> B["План заказов"]
    A --> C{"Цифры и даты в тексте ИИ совпали?"}
    C -->|Да| D["Текст модели"]
    C -->|Нет| E["Шаблон"]
```

Прототип для тендерного отдела собирает закупки по 44-ФЗ и 223-ФЗ, фильтрует их по номенклатуре и даёт первичную оценку. Отдельный инструмент [заполняет формы DOCX](https://titov-ai.ru/cases/zapolnenie-tenderov/?utm_source=github&utm_medium=referral&utm_campaign=profile) данными поставщика. Перед подачей документы проверяет человек. [Код](https://github.com/Vadtop/tender-autofill)

</details>

<details>
<summary><strong>Открытый код</strong> · RAG, LoRA, GraphRAG и вызов инструментов</summary>

- [Гибридный поиск](https://github.com/Vadtop/sql-rag-pipeline) объединяет поиск по словам в PostgreSQL с векторным поиском в Qdrant. В ответе указаны источники.
- [Дообучение Qwen](https://github.com/Vadtop/llm-finetuning-demo) позволяет через FastAPI сравнить ответы базовой модели и версии с LoRA.
- [GraphRAG](https://github.com/Vadtop/graphrag-demo) извлекает связи из текста и переводит вопросы в запросы на Cypher к Neo4j.
- [Ассистент поддержки](https://titov-ai.ru/cases/bot-podderzhki-fintech/?utm_source=github&utm_medium=referral&utm_campaign=profile) выбирает между поиском по FAQ и калькулятором платежей по кредиту. [Код](https://github.com/Vadtop/support-assistant-function-calling)

</details>

## Стек

- **Бэкенд и данные** · Python, FastAPI, PostgreSQL, Redis, pandas, Playwright, Docker, pytest
- **ИИ и поиск** · LangGraph, Ragas, pgvector, Qdrant, Neo4j, PyTorch, LoRA
- **Интеграции** · 1С / ERP через OData, Битрикс24, amoCRM, Telegram, n8n, MCP

## Контакты

[Напишите мне в Telegram](https://t.me/vadimka163), что сейчас делаете вручную и какой результат нужен. Можно прислать обезличенный пример. [titov-ai.ru](https://titov-ai.ru/?utm_source=github&utm_medium=referral&utm_campaign=profile)
