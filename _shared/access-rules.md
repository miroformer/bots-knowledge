# Права доступа

Кто каким API пользуется и что имеет право менять. Владелец набора — в [`data-contracts.md`](data-contracts.md). Перед записью в общую таблицу или в чужую папку `results/` сверься с этим файлом.

Токен в репозиторий, в чат и в эти файлы не пишется. Путь к токену и приватная ссылка кабинета — тоже нет.

## API и scope

| Кто | API | Scope | Читать | Писать |
|---|---|---|---|---|
| `amigo-metrika` | Reporting API, `GET https://api-metrika.yandex.net/stat/v1/data` ([справка](https://yandex.com/dev/metrika/en/stat/openapi/data)) | `metrika:read` ([справка](https://yandex.ru/dev/metrika/ru/intro/quick-start)) | Отчёты и агрегаты, в том числе конверсии по целям | В API Метрики этим контрактом не пишет. Агрегаты публикует у себя. Чужие листы и чужой `results/` не перезаписывает |
| `amigo-metrika` | Management API, список целей `GET /management/v1/counter/{counterId}/goals` ([справка](https://yandex.ru/dev/metrika/ru/management/openapi/goal/goals)) | `metrika:read` | Справочник целей, чтобы не выдумывать `goal_id`. Публикует `results/goals_reference.json` | Цели не создаёт и не меняет. `metrika:write` для чтения не нужен |
| `amigo-metrika` | Загрузка упрощённых заказов, рутина `simple_orders_upload` | Токен приложения «Amigo RentProg Metrika upload»: чтение и запись, как в решении 27.11.2026. Имя scope и URL в этот файл не копируются, они в скрипте | Статус своей загрузки (`--status`) | Только этот бот и только эта рутина. `amigo-direct` загрузку не вызывает |
| `amigo-metrika` | API Рентпрог через `export_rentprog.py` | нет OAuth Метрики; ключ `RENTPROG_API_KEY` вне репозитория | Брони и выручка, только чтение, внутри `simple_orders_upload` | В Рентпрог не пишет. «Обновить токен» не нажимать. MCP из `RP-Amigo` — другой ключ, эта рутина его не вызывает |
| `amigo-direct` | API Директа v5: Reports и методы управления кампаниями, группами, ставками и бюджетами | `direct:api` ([справка](https://yandex.ru/dev/direct/doc/en/concepts/register)) | Структура аккаунта, расход, клики, CTR и прочие поля отчётов Директа | Ставки, бюджеты и объекты кабинета — только если канон направления уже дал право записи и выполнены его условия («да», лимиты, журнал). Конверсии не пишет |
| `amigo-direct` | Reporting API Метрики | нет | Конверсии не запрашивает сам и не складывает в свою копию. Берёт агрегаты, которые опубликовала Метрика | Нет |
| `amigo-webvisor` (бот «Вебвизор Амиго») | Штатного API сырых записей Вебвизора нет; Logs API Метрики для списков визитов | `metrika:read` | Плеер в интерфейсе Метрики (браузер), не API. Цифры воронки и ClientID броней берёт у `amigo-metrika` | В Google Sheets как общую базу не пишет. Сырой JSON Директ не читает |
| Человек | Нет API. Ручной справочник целей и сегментов | нет | — | Единственный, кто правит этот лист. Боты его не перезаписывают |

Запись в Метрику у `amigo-metrika` — только `simple_orders_upload`. `amigo-direct` её не вызывает. `metrika:expenses` и `metrika:user_params` в контур не входят ни у кого. `/offline_conversions/upload` не вызывается.

## Вебвизор

Сырые записи Вебвизора штатным API не выгружаются. Они не лежат в Google Sheets как общая база для других ботов. С 12.12.2026 Вебвизор ведёт `amigo-webvisor`: как устроен доступ и какой JSON считается нормализованным — в `amigo-webvisor/instructions.md`, здесь это не повторяется. `amigo-metrika` даёт ему цифры воронки и ClientID броней. Настройки счётчика бот не меняет: токен только на чтение.

`amigo-direct` сырые записи не читает. Если ему нужен сегмент Вебвизора, он берёт вывод, который опубликовал `amigo-webvisor`.

## Общая таблица

Пишет только владелец набора из [`data-contracts.md`](data-contracts.md). Читатель таблицу не правит. Нет строки в реестре — нет права записи.

## Выгрузки `amigo-metrika/results/`

Выгрузки в `amigo-metrika/results/` доступны другим ботам и человеку только для чтения. Перезаписывает их только `amigo-metrika`. Папки `results/`, `results/simple_orders/` и `results/conversions_revenue/` заведены в репозитории (`.gitkeep`) 10.12.2026.
