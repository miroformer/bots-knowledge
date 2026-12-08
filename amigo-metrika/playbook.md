# playbook — Яндекс Метрика

Рутины загрузки броней и выручки. Кто владеет наборами — [`_shared/data-contracts.md`](../_shared/data-contracts.md). Кто каким API ходит — [`_shared/access-rules.md`](../_shared/access-rules.md). Как читать Reporting API — инструкция Контура А; её правила семплирования и схема вывода здесь не копируются.

Id счётчика, ключ Рентпрог и токен — в доступах, не в репозитории. В файлы `results/` не писать токен, телефоны и имена. `phone_hash_md5` — только в JSON `rentprog_revenue_sync`, если нет `client_id` и `yclid`. В CSV загрузки его нет.

Бакеты `paid` / `cancelled` / `pending` и отсев `technical=true` — `amigo-direct/product.md`, «Продажа и статусы броней RentProg». Список статусов здесь не копируется. Выручка — поле `total` этой выгрузки. Конверсия без `paid` выручкой не считается.

## Рутины сбора и загрузки конверсий

Бот создаёт рутины ниже. Время — МСК. Калининград на час раньше.

| Рутина | Когда | Куда |
|---|---|---|
| `rentprog_revenue_sync` | каждый день, 04:00 МСК (03:00 Калининград) | `amigo-metrika/results/rentprog/YYYY-MM-DD.json` |
| `goals_reference_sync` | понедельник, 05:00 МСК (04:00 Калининград) | `amigo-metrika/results/goals_reference.json` |
| `offline_conversions_upload` | каждый день, 06:00 МСК (05:00 Калининград) | `amigo-metrika/results/offline_uploads/YYYY-MM-DD.log` |
| `offline_conversions_verify` | каждый день, 10:00 МСК (09:00 Калининград) | `amigo-metrika/results/offline_verify/YYYY-MM-DD.json` |
| `conversions_revenue_link` | каждый день, 11:00 МСК (10:00 Калининград) | `amigo-metrika/results/conversions_revenue/YYYY-MM-DD.json` |

### `rentprog_revenue_sync`

Выгрузка броней за последние 7 дней: в окно входит запись, у которой дата брони или дата оплаты попадает в эти 7 дней. Поля, которых нет в выгрузке, не выдумывать. Бронь старше окна, у которой ни одна из этих дат в окно не попала, в этот запуск не входит.

Источник — API Рентпрог, только чтение, тем же способом, что `export_rentprog.py` (`amigo-direct/playbook.md`, §7.3). URL в этот файл не писать: его в репозитории нет (TODO в `_shared/data-contracts.md`). Если API не отвечает — читать Google Sheets, лист обновляет человек; ссылку не писать. В Рентпрог не писать и не нажимать «Обновить токен».

Поля файла: `booking_id`, `client_id` или `yclid`, `amount`, `status`, `booking_date`, `paid_date`, `client_source` — только если поле есть в выгрузке. `phone_hash_md5` писать в этот JSON, только если нет `client_id` и `yclid`: он нужен для связки брони с визитом и дальше в CSV не копируется. В лог рутины: сколько записей и сколько с `status=paid`.

### `goals_reference_sync`

`GET /management/v1/counter/{counterId}/goals`, scope `metrika:read`. В файл — `id` и `name` из ответа. Цель, которой нет в ответе, в файл не добавлять. Файл перезаписывается.

### `offline_conversions_upload`

Директ к этой загрузке не причастен. После merge PR #18 его рутину `rentprog` пересоздают из `amigo-direct/plan.md`; пока этого нет, старый сценарий в боте Директа может ещё запускаться сам.

Берёт последний `rentprog/YYYY-MM-DD.json`. В CSV только `status=paid`. `Target` — `id` из `goals_reference.json`.

TODO, вопрос человеку: какое `name` из справочника писать в `Target`. Файла `decisions.md` в этой папке нет. Пока имя цели не записано туда, API не вызывать, в лог — `skip_no_target_goal`. Ближайшее по звучанию имя не выбирать.

`DateTime` — Unix-время `paid_date`, только уже наступившее ([передача офлайн-конверсий](https://yandex.ru/dev/metrika/ru/management/offline-conv)). Нет `paid_date` — строку не слать, в лог `skipped_no_paid_date`. Дату брони вместо даты оплаты не подставлять.

Идентификатор выбирается по приоритету: `yclid` → `client_id`. Если ни того, ни другого нет — строка пропускается и логируется (`skipped_no_documented_id`). Колонки `ClientIdType` в CSV нет: `client_id_type` возвращает метод загрузки. Один файл — один тип. Сначала файл колонки `Yclid`. Затем файл колонки `ClientId` для строк без `yclid`. Строка с обоими идёт только в файл `Yclid`.

Остальные колонки: `Target`, `Price` (точка как десятичный разделитель), `Currency` — `RUB`, если колонка пишется. Тело запроса — `multipart/form-data`, UTF-8, файл до 1 ГБ. Адрес и scope — `_shared/access-rules.md`.

Лог за день: `upload_date`, `rows_sent`, `rows_accepted`, `rows_rejected`, `errors`, число пропусков по причинам выше. `rows_accepted` — `line_quantity` ответа, `rows_sent` — `source_quantity`. Если метод не отдал эти числа, не подставлять свои.

Пока человек не ответил, какой канал единственный (`simple_orders` или этот), в лог писать `possible_double_count_with_simple_orders: true`. Второй вызов загрузки тех же броней из этой рутины не делать.

### `offline_conversions_verify`

Через 4 часа после загрузки. Сверять не весь семидневный файл, а строки с `DateTime` за вчера: повторная отправка старых броней не обязана дать столько же новых достижений цели.

Запрос Reporting API — достижения `Target` за вчера. `accuracy` и запрет ложного флага на семпле — Контур А, §7–8. Если цель срабатывает и на сайте, достижений будет больше, чем офлайн-строк: это не флаг. Флаг `divergence_over_5`, если файл принят целиком (`line_quantity` = `source_quantity`) и достижений меньше числа вчерашних принятых строк более чем на 5 %. Вчерашних строк 0 — долю не считать. Файл принят не целиком и по строкам ошибки не разобраны — флаг `incomplete_acceptance`, долю не выдумывать.

Флаг — в JSON за день. Человеку — сообщение в чат этого бота. Вопрос, если он нужен, — карточкой Маркетологу по `_global/escalation.md`.

### `conversions_revenue_link`

Сводит последний файл `rentprog/` и цели из `goals_reference.json`. Это файл, который читает `amigo-direct` для выручки и цены оплаченной брони. Директ свою копию не пишет.

Поля строки: `booking_id`, `status`, `booking_date`, `paid_date`, `identifier_type` (`yclid`, `client_id`, `phone_hash`, `none`), `client_source` если был в выгрузке, `target_goal_id` если цель уже названа человеком. `revenue` — только при `status=paid`, из `amount`. Без `paid` поля `revenue` нет. `CampaignId` Директа сюда не подставлять: метку `client_source` с кампанией сопоставляет Директ по своему справочнику.

В лог: сколько строк, сколько с `revenue`.
