# playbook — Яндекс Метрика

Рутины загрузки броней и выручки. Кто владеет наборами — [`_shared/data-contracts.md`](../_shared/data-contracts.md). Кто каким API ходит — [`_shared/access-rules.md`](../_shared/access-rules.md). Как читать Reporting API — инструкция Контура А; её правила семплирования и схема вывода здесь не копируются.

Id счётчика `48045371`, ключ Рентпрог и токен Метрики — в доступах, не в репозитории. В файлы `results/` и в чат не писать токен, ключ, телефоны и имена. Хэши телефонов в лог не копировать.

Статусы RentProg и отсев `technical=true` — `amigo-direct/product.md`, «Продажа и статусы броней RentProg». Список статусов здесь не копируется. В файл Метрики скрипт пишет `PAID`, `IN_PROGRESS`, `CANCELLED`. Выручка — поле `total`. В агрегат выручка попадает только при `PAID`.

## Рутины сбора и загрузки конверсий

Бот создаёт рутины ниже. Загрузку в Метрику запускает только этот бот. Директ скрипт не вызывает.

| Рутина | Когда | Куда |
|---|---|---|
| `simple_orders_upload` | понедельник, 06:00 Калининград (07:00 МСК) | `amigo-metrika/results/simple_orders/YYYY-MM-DD.log` |
| `conversions_revenue_link` | понедельник, сразу после загрузки (около 06:30 Калининград) | `amigo-metrika/results/conversions_revenue/YYYY-MM-DD.json` |
| `goals_reference_sync` | понедельник, 05:00 МСК (04:00 Калининград) | `amigo-metrika/results/goals_reference.json` |

С 10.12.2026 загрузка и агрегат идут раз в неделю по понедельникам (решение владельца 10.12.2026, `decisions.md`). Порядок в понедельник по Калининграду: 04:00 справочник целей, 06:00 загрузка, сразу после неё агрегат, 09:00 недельный разбор Директа (`rentprog`), 10:00 `direct_weekly_attribution_check`. Директ читает результат только после этого порядка.

### `simple_orders_upload`

Канал — упрощённые заказы `simple_orders`, `merge_mode=SAVE`. Это решение 27.11.2026. Окно заменено 08.12.2026 на 30 дней; с 10.12.2026 запуск — каждый понедельник. Офлайн-конверсии (`/offline_conversions/upload`) не вызывать. Второй загрузки тех же броней нет.

Скрипт — `miroformer/amigorent`, `scripts/metrika-crm/export_rentprog.py`. Копия на компьютере ботов: `/workspace/amigo-direct/metrika-crm/`. Адрес API Рентпрог и адрес загрузки в этот файл не копировать: они в скрипте. Ключ — `RENTPROG_API_KEY` в окружении (токен интеграции компании). Токен Метрики — `.metrika_token` или `METRIKA_OAUTH_TOKEN`. MCP из `miroformer/RP-Amigo` (`playbook/rentprog-mcp.md`) — другой ключ и эта загрузка его не использует. В Рентпрог не писать и не нажимать «Обновить токен». `weekly_upload.sh` не запускать: в нём окно 90 дней и это не расписание.

Бронь входит в окно, если дата создания попадает в последние 30 дней. Бронь старше 30 дней этим запуском не обновляется. Поля, которых нет в выгрузке, не выдумывать.

Порядок:

1. `python3 export_rentprog.py --days 30` без `--upload`.
2. В лог: `window_days=30`, число строк `PAID`, `IN_PROGRESS`, `CANCELLED` в файле `metrika_simple_orders_30d.csv`. Файл без строк данных — API Метрики не вызывать, в лог `empty_window=true`. Это не ошибка.
3. Строк больше нуля — `python3 export_rentprog.py --upload --i-confirm-upload --upload-path <этот csv> --merge-mode SAVE`.
4. В лог код ответа. Код не 200 — флаг `upload_failed` и уведомление человеку. Свои `rows_accepted` не подставлять: этот метод их так не отдаёт.
5. `python3 export_rentprog.py --status`. Ответ `last_uploadings` дописать в тот же лог. Токен из ответа вырезать.

`PAID=0` при непустом файле загрузку не отменяет: в Метрику уходят и отмены, и незавершённые. Число строк меньше предыдущего лога более чем на 50 % — флаг `sharp_drop` и уведомление. Предыдущего лога нет — флаг не ставить. Загрузку из-за `sharp_drop` не отменять.

CSV в git не коммитить. Колонки файла задаёт скрипт: `id`, `create_date_time`, `client_uniq_id`, `phones_md5`, `order_status`, `revenue`, `currency`. Колонки `Target` нет. Имя цели для этой загрузки не требуется. Цель сайта «бронь» `455466183` — для стратегий Директа, не для этого CSV.

Уведомление — сообщение в чат этого бота. В тексте: имя рутины, дата, флаг (`sharp_drop` или `upload_failed`) и одно предложение, что проверить. Телефоны, имена, хэши и суммы в уведомление не попадают.

### `conversions_revenue_link`

Берёт `bookings_meta_no_pd.csv` этого запуска. Это файл, который читает `amigo-direct` для выручки и источника. Директ свою копию не пишет.

Поля строки: `booking_id`, `created`, `state`, `metrika_status`, `client_source` (колонка `source` мета-файла). `revenue` — только при `metrika_status=PAID`, из поля `revenue` мета-файла. Без `PAID` поля `revenue` нет. `CampaignId` не подставлять. Телефонов и хэшей в JSON нет.

В лог: сколько строк, сколько с `revenue`.

### `goals_reference_sync`

`GET /management/v1/counter/{counterId}/goals`, scope `metrika:read`. В файл — `id` и `name` из ответа. Цель, которой нет в ответе, в файл не добавлять. Файл перезаписывается. Загрузка `simple_orders` этот файл не ждёт.
