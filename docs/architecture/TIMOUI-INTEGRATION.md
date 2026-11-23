# TimoUI — единый архитектурный стандарт интерактивных компонентов
Статус: APPROVED (архитектура); IMPLEMENTATION: NOT STARTED
Дата решения: 2026-11-23
Владелец стандарта: экосистема Soft_ICE / Кирюша
Единый источник истины: этот документ в julcapp/soft-ice-platform, ветка main.

## Решение
Развивать общую версионируемую библиотеку **TimoUI** (рабочее имя) для Telegram Bot API 10.4/10.5 и адаптеров MAX/Web/Mini App, не разветвляя бизнес-логику и не создавая независимые копии проектов. Действующие репозитории, основные ветки, CRM, API, авторизация, пользователи, платежи, бонусы, заказы и аппаратная логика сохраняют текущую ответственность. Библиотека представляет UI/transport/adapters, а не отдельную CRM, БД или оркестратор.

## Обязательные компоненты
- core: схемы карточек/команд, версии, ошибки, идемпотентность и корреляция событий;
- telegram-widgets: Widget, sendWidget, sendSharedWidget, WidgetQuery/SharedWidgetQuery, answerWidgetQuery, editMessageWidgetData/editSharedWidgetData;
- telegram-inline: InlineQuery, InputWidgetMessageContent, InputSharedWidgetMessageContent и fallback из стандартных inline-результатов;
- telegram-messaging: обычные сообщения/кнопки, ephemeral-ответы, темы и цитирование с проверкой поддержки клиента;
- templates: task-status, task-approval, loyalty-balance, gift-card, order-status, shift-status, exchange-rate, lesson-card;
- adapters: MAX, web/miniapp, Telegram; функциональная деградация по capability flags;
- security: server-side identity and RBAC, tenant/project isolation, signature/auth validation, anti-replay, rate limits, consent/privacy boundaries;
- telemetry: минимальный аудит действий без секретов и несанкционированной персональной информации;
- testing: contract tests, webhook retry/idempotency, serialization/size, fallback, compatibility, rollback.

## Критические инварианты
1. Одни и те же предметные действия проходят через существующие backend API. Telegram/MAX/Web не создают вторых источников истины.
2. **Никакой выдачи мороженого до достоверного SUCCEEDED платежа** и проверки состояния устройства/заказа. WidgetQuery — команда на проверку, а не гарантия выдачи.
3. Бонусный баланс и приватные заказы не помещать в общедоступные данные shared widgets.
4. Проверять права и принадлежность ресурса к пользователю, даже если Telegram предоставил идентификатор.
5. Короткий widget request содержит только token/action key; полный контекст находится на сервере. Ответ WidgetQuery возвращать оперативно, длительные задания — через очередь и отдельное обновление.
6. Не допускать двойного списания/выдачи/изменения статусов при повторных webhook/callback.
7. Версионировать шаблоны и контракты: опубликованный код HTML widget неизменяем, новые версии отправляются новым виджетом.
8. Применять feature flags, fallback на стандартные Telegram-кнопки/ссылки/Mini App; сначала тест, потом canary, далее production только после интеграционных проверок.
9. **Inline HTML widgets в production не включать до официальной доступности**; сейчас предусмотреть test-only, а обычный inline-режим — с безопасными ссылками и карточками.
10. TON/NFT, цифровые подарки и банковские сущности — опциональные несвязанные с основным платежным контуром модули; не включать без отдельного решения.

## Интеграционная матрица
- soft-ice-platform / Sites_ice_cream / my_soft_creambot: подарки «Стаканчик счастья», бонусы, статус оплаченного заказа, QR/код, согласия, рефералы; все данные из действующей CRM.
- Kira-AI-agent / ai-agent-platform: карточки AI-задач, назначение/статусы агентов, approve/rework, голосовой сценарий через текущий оркестратор; результат через MAX/Telegram/Web.
- Franchase: маркетинговые/демонстрационные карточки и переходы к существующим воронкам, без доступа к заказам.
- PracticAI / new_cours: учебные карточки/тесты/напоминания с текущей авторизацией и прогрессом.
- CRM_project: административные права, журнал действий, версии шаблонов и управление доступом — без дублирования CRM.
- DevHub-Knowledge: индекс архитектурных решений и документации.
- Siberian-fiber-: карточки каталога/AI-консультанта только при отдельном включении интеграции.

## План исполнения (не путать с реализованными функциями)
P0: инвентаризация репозиториев, текущих Telegram SDK/webhook/API; схема интеграций и контрактов; базовые тесты.
P1: prototype TimoUI core + Telegram WidgetQuery, тестовая карточка «Кирюша: задача»; затем «У Тимоши: бонусы/подарок/заказ».
P2: обычный inline; test-only InputWidgetMessageContent/InputSharedWidgetMessageContent; shared widgets, персональные ответы, тематические чаты.
P3: MAX/Web adapters, расширение в остальные проекты по необходимости.
Каждый этап: lint/unit/contract/integration/security tests, manual UAT, rollback plan, релизное описание, подтверждение фактического состояния.

## Управление изменениями
- Не создавать параллельных реализаций TimoUI и временных «вечных» веток; новые работы делать по согласованному процессу main с короткоживущими PR только когда это нужно.
- Новая функция регистрируется здесь и в issue/плане затронутого репозитория, с ссылкой на стандарт и владельца API.
- Не выполнять merge или deployment без успешных тестов. Не менять production конфигурацию в рамках фиксации этого решения.
- Этот документ — принятый план, а не доказательство завершения разработки.

## Официальные источники
- https://core.telegram.org/bots/api-changelog
- https://core.telegram.org/bots/api
- https://core.telegram.org/bots/widgets
