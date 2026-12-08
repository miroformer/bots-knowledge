# Права доступа

Кто каким API пользуется и что имеет право менять. Владелец набора — в [`data-contracts.md`](data-contracts.md). Перед записью в общую таблицу или в чужую папку `results/` сверься с этим файлом.

Токен в репозиторий, в чат и в эти файлы не пишется. Путь к токену и приватная ссылка кабинета — тоже нет.

## API и scope

| Кто | API | Scope | Читать | Писать |
|---|---|---|---|---|
| `amigo-metrika` | Reporting API, `GET https://api-metrika.yandex.net/stat/v1/data` ([справка](https://yandex.com/dev/metrika/en/stat/openapi/data)) | `metrika:read` ([справка](https://yandex.ru/dev/metrika/ru/intro/quick-start)) | Отчёты и агрегаты, в том числе конверсии по целям | В API Метрики этим контрактом не пишет. Агрегаты публикует у себя. Чужие листы и чужой `results/` не перезаписывает |
| `amigo-metrika` | Management API, список целей `GET /management/v1/counter/{counterId}/goals` ([справка](https://yandex.ru/dev/metrika/ru/management/openapi/goal/goals)) | `metrika:read` | Справочник целей, чтобы не выдумывать `goal_id`. Публикует `results/goals_reference.json` | Цели не создаёт и не меняет. `metrika:write` для чтения не нужен |
| `amigo-metrika` | Загрузка офлайн-конверсий `POST /management/v1/counter/{counterId}/offline_conversions/upload` ([справка](https://yandex.ru/dev/metrika/ru/management/openapi/offline_conversions/upload_1)) | `metrika:offline_data` | Статус своей загрузки | Только рутина `offline_conversions_upload`: CSV оплаченных броней Рентпрог. Остальные боты этот scope не используют. `amigo-direct` его не использует |
| `amigo-metrika` | API Рентпрог | нет OAuth Метрики; ключ вне репозитория | Брони и выручка, только чтение, рутина `rentprog_revenue_sync` | В Рентпрог не пишет. Если API не отвечает — читает Google Sheets, которую обновляет человек. Ссылку на лист и ключ в репозиторий не писать. «Обновить токен» в Рентпрог не нажимать |
| `amigo-direct` | API Директа v5: Reports и методы управления кампаниями, группами, ставками и бюджетами | `direct:api` ([справка](https://yandex.ru/dev/direct/doc/en/concepts/register)) | Структура аккаунта, расход, клики, CTR и прочие поля отчётов Директа | Ставки, бюджеты и объекты кабинета — только если канон направления уже дал право записи и выполнены его условия («да», лимиты, журнал). Конверсии не пишет |
| `amigo-direct` | Reporting API Метрики | нет | Конверсии не запрашивает сам и не складывает в свою копию. Берёт агрегаты, которые опубликовала Метрика | Нет |
| Вебвизор (данные собирает `amigo-metrika`) | Штатного API сырых записей нет | нет | Плеер в интерфейсе Метрики, не API | В Google Sheets как общую базу не пишет. Сырой JSON Директ не читает |
| Человек | Нет API. Ручной справочник целей и сегментов | нет | — | Единственный, кто правит этот лист. Боты его не перезаписывают |

`metrika:write`, `metrika:expenses` и `metrika:user_params` в этот контур не входят. Пока их нет в таблице выше, бот их не использует. `metrika:offline_data` есть только у `amigo-metrika` для рутины `offline_conversions_upload`. `amigo-direct` его не использует.

Загрузка офлайн-конверсий: тело `multipart/form-data`, файл CSV в UTF-8, не больше 1 ГБ. Лимита на число строк справка не даёт ([частые вопросы](https://yandex.ru/dev/metrika/ru/faq)). Обработка — до 3 часов ([метод загрузки](https://yandex.ru/dev/metrika/ru/management/openapi/offline_conversions/upload_1)). В ответе `client_id_type`: `CLIENT_ID`, `YCLID`, `USER_ID`. Это поле ответа, не колонка CSV. Колонки файла — в `amigo-metrika/playbook.md`; здесь список не копируется.

## Вебвизор

Сырые записи Вебвизора штатным API не выгружаются. Они не лежат в Google Sheets как общая база для других ботов. Как устроен доступ и какой JSON считается нормализованным — в инструкции Вебвизора в `amigo-metrika/`, здесь это не повторяется.

`amigo-direct` сырые записи не читает. Если ему нужен сегмент Вебвизора, он берёт агрегат, который опубликовала Метрика.

## Общая таблица

Пишет только владелец набора из [`data-contracts.md`](data-contracts.md). Читатель таблицу не правит. Нет строки в реестре — нет права записи.

## Выгрузки `amigo-metrika/results/`

Выгрузки в `amigo-metrika/results/` доступны другим ботам и человеку только для чтения. Перезаписывает их только `amigo-metrika`. Папки в репозитории может ещё не быть: её создаёт рутина в день первого запуска, пустые каталоги сюда не коммитить.
