[![Вадим Титов · Автоматизация бизнеса и ИИ](https://raw.githubusercontent.com/Vadtop/Vadtop/main/profile.svg)](https://titov-ai.ru/?utm_source=github&utm_medium=referral&utm_campaign=profile)

[English](./README.md) · **Русский**

# Вадим Титов · Инженер по автоматизации бизнес-процессов и ИИ

Сначала выясняю, какие шаги сотрудники делают вручную и где им нужно принимать решение.
Собираю сервис с помощью ИИ и проверяю его на типовом случае и на исключении. В спорных случаях решение принимает сотрудник.

Я экономист по образованию. Больше шести лет занимался маркетингом и аналитикой.
С 2023 года разрабатываю программы и сервисы.

[Сайт](https://titov-ai.ru/?utm_source=github&utm_medium=referral&utm_campaign=profile) · [Кейсы](https://titov-ai.ru/cases/?utm_source=github&utm_medium=referral&utm_campaign=profile)

## Избранные работы

### Поиск по документам

Собрал [сервис поиска для поддержки SaaS](https://titov-ai.ru/cases/rag-mikroservis-tehpodderzhki/?utm_source=github&utm_medium=referral&utm_campaign=profile). При коротком уточнении сервис терял исходный вопрос. Исправил ошибку и проверил те же диалоги ещё раз.

### ИИ-агенты

Мой [помощник для обработки заявок](https://titov-ai.ru/cases/multiagent-obrabotka-zayavok/?utm_source=github&utm_medium=referral&utm_campaign=profile) объединяет сообщения в диалоги и готовит черновики ответов. Я проверяю условия и решаю, что отправить.

### CRM и оплаты

Когда команда переносит дату запуска товара, [интеграция с Битрикс24](https://titov-ai.ru/cases/bitrix24-zapusk-tovara/?utm_source=github&utm_medium=referral&utm_campaign=profile) пересчитывает сроки связанных задач. В отдельном модуле лояльности повторный запрос на возврат баллов оставляет баланс прежним.

### Боты и веб-приложения

Мой [чат для сайта](https://titov-ai.ru/cases/widget/?utm_source=github&utm_medium=referral&utm_campaign=profile) отвечает по документам компании и ведёт журнал согласий. В [демо магазина в Telegram](https://titov-ai.ru/cases/telegram-mini-app-magazin/?utm_source=github&utm_medium=referral&utm_campaign=profile) видны корзина и статус заказа.

### Закупки и данные

Мой [прототип для тендерного отдела](https://titov-ai.ru/cases/monitoring-tenderov/?utm_source=github&utm_medium=referral&utm_campaign=profile) отбирает закупки по номенклатуре поставщика и расставляет их по приоритету. Отдельный инструмент [готовит черновики форм DOCX](https://titov-ai.ru/cases/zapolnenie-tenderov/?utm_source=github&utm_medium=referral&utm_campaign=profile). Перед подачей их проверяет специалист. Для селлеров [демо закупок WB + Ozon](https://vadtop.github.io/wb-ozon-procurement-demo/) ([репо](https://github.com/Vadtop/wb-ozon-procurement-demo)) считает потребность по 3 кабинетам, собирает план заказа с выгрузкой в XLSX и показывает превью сводки для Telegram.

## Два примера из кода

- [Ревизия счёта](https://github.com/Vadtop/1c-invoice-reconcile-demo/blob/e68cc9253b37ea8d157b7cdd02e3a5b22f10683b/tests/test_duplicates_and_conflicts.py#L98-L113) · Количество в строке изменилось, а ключ и сумма счёта прежние. Демо помечает новую версию для ручной проверки.
- [Двойное списание в банковской выписке](https://github.com/Vadtop/1c-bank-dds-reconcile-demo/blob/d1f83c90378130e490a8179ce84d5acf31fd9f8f/tests/test_reconciler_and_duplicates.py#L501-L528) · Демо сверки ДДС сопоставляет первую оплату с заявкой ЗР-00416 и помечает повторное списание 54 000 ₽ по той же заявке.

В обоих демо 1С данные вымышлены. Доступ к 1С через OData v3 имитируется только на чтение.

## Стек и связь

Python, FastAPI, PostgreSQL, Redis, pytest · LangGraph, pgvector, Ragas · JavaScript, TypeScript, React, Next.js

[Напишите в Telegram](https://t.me/vadimka163), какую задачу сейчас делаете вручную. Вымышленного примера достаточно.
