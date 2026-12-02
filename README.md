# Привет, я Богдан

Backend-разработчик на Go. Ищу удалённую позицию **Junior+ / Middle Go Backend Developer**.

Разрабатываю API и интеграции для платёжных и торговых систем. Больше всего мне интересны задачи, где важны согласованность данных, безопасные повторы и предсказуемая работа при сбоях. Изучаю прикладную математику и информатику, в том числе численные методы и теорию вероятностей. Интерес к системному программированию и x86 Assembly привёл меня к Go.

## Продуктовые проекты

- **[Anonymus Bot](https://github.com/BogdanPozhidaev/anonymus-bot)** — self-hosted Telegram-бот и веб-панель для работы с обращениями. Пересылает текст, фото и голосовые сообщения. Для доставки использовал transactional outbox в PostgreSQL, для входа операторов — TOTP. Подготовил Docker Compose, образы GHCR для amd64 и arm64 и проверил установку и восстановление из резервной копии. Операторы видят содержимое переписки. [Релиз v0.1.0](https://github.com/BogdanPozhidaev/anonymus-bot/releases/tag/v0.1.0)
- **[Cashflow Forecast](https://github.com/BogdanPozhidaev/cashflow-forecast)** — приложение для Windows на Go и Wails. Прогнозирует кассовые разрывы по данным из CSV, позволяет сравнивать сценарии оплаты, формировать печатные отчёты и сохранять зашифрованные резервные копии. [Установщик и сведения о выпуске](https://github.com/BogdanPozhidaev/cashflow-forecast/releases/tag/v0.2.0-beta)
- **[TODO Tracker](https://github.com/BogdanPozhidaev/TODO_Tracker)** — веб-планировщик на Go и SQLite. Реализовал правила повторения по дням недели и числам месяца, поиск и авторизацию через JWT и middleware.

## Опыт

- **Платёжный провайдер (PSP, NDA).** Реализовал идемпотентность REST API для мерчантов с ключом запроса и ограничением уникальности в PostgreSQL. Исправил ошибки в транзакционной логике, настроил структурированные логи и оповещения, участвовал в разборе инцидентов.
- **Grape Trade.** Разработал Go-модуль для алгоритмической торговли. Интегрировал T-Invest API для получения рыночных данных и работы с заявками. Связал Go-модуль с аналитикой и риск-модулем через gRPC и Protobuf, использовал Kafka для обновлений рыночных данных.

## Стек

- **Бэкенд и API** — Go (Gin), SQL, REST, OpenAPI, gRPC, Protobuf, gRPC Gateway, WebSocket, JWT.
- **Данные и инфраструктура** — PostgreSQL, Redis, SQLite, Kafka, Linux, Git, Docker, Docker Compose, Nginx, GitHub Actions, GHCR.
- **Тестирование и мониторинг** — Testcontainers, Playwright, k6, Prometheus, Grafana.
- **Интерфейсы** — React, TypeScript, Wails.

## Контакты

[Telegram @pzbgdn](https://t.me/pzbgdn) · [bpozidaev@gmail.com](mailto:bpozidaev@gmail.com)
