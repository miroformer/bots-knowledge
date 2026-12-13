# playbook — Яндекс Метрика

Рутины загрузки броней и выручки. Кто владеет наборами — [`_shared/data-contracts.md`](../_shared/data-contracts.md). Кто каким API ходит — [`_shared/access-rules.md`](../_shared/access-rules.md). Как читать Reporting API — `instructions.md`, раздел 5; его правила семплирования и схема вывода здесь не копируются.

Id счётчика `48045371`, ключ Рентпрог и токен Метрики — в доступах, не в репозитории. В файлы `results/` и в чат не писать токен, ключ, телефоны и имена. Хэши телефонов в лог не копировать.

Статусы RentProg и отсев `technical=true` — `amigo-direct/product.md`, «Продажа и статусы броней RentProg». Список статусов здесь не копируется. В файл Метрики скрипт пишет `PAID`, `IN_PROGRESS`, `CANCELLED`. Выручка — по `revenue_rule` (раздел `conversions_revenue_link`). В агрегат выручка попадает только при `PAID`.

## Рутины сбора и загрузки конверсий

Бот создаёт рутины ниже. Загрузку в Метрику запускает только этот бот. Директ скрипт не вызывает.

Расписание, срок и текст промпта каждой рутины — `plan.md` → `## Регулярное`. Здесь только шаги операций. Порядок в понедельник по Калининграду (в четверг — то же без `goals_reference_sync`): 04:00 `goals_reference_sync`, 06:00 `simple_orders_upload`, затем `conversions_revenue_link`.

С 12.12.2026 загрузка и агрегат идут по понедельникам и четвергам (решение владельца 12.12.2026, `decisions.md`; до этого — раз в неделю по понедельникам). Директ читает результат позже: 09:00 недельный разбор (`rentprog`), 10:00 `direct_weekly_attribution_check`.

### `simple_orders_upload`

Канал — упрощённые заказы `simple_orders`, `merge_mode=SAVE`, окно 30 дней по дате создания брони, каждый понедельник и четверг. Офлайн-конверсии (`/offline_conversions/upload`) не вызывать. `weekly_upload.sh` не запускать (окно 90 дней).

Источник броней — REST RentProg через `export_rentprog.py` (ключ `RENTPROG_API_KEY` в окружении; решение владельца 12.12.2026: «если API удобнее, можно его»). MCP `user-rentprog` — для разовых сверок: у него лимит около 30 вызовов в минуту, а дата создания и источник есть только в карточках, поэтому полная выгрузка через MCP занимает около 30 минут. В Рентпрог не писать.

Скрипт и файлы: `/workspace/amigo-direct/metrika-crm/` (`export_rentprog.py`, `build_aggregates.py`). Выход — `out-YYYY-MM-DD/` рядом со скриптом, вне git.

Колонки CSV: `id`, `create_date_time` (Europe/Kaliningrad = пояс счётчика), `client_uniq_id`, `client_ids`, `phones_md5`, `emails_md5`, `order_status`, `revenue`, `currency`. Строка попадает в файл, если есть телефон или почта. `revenue` — по `revenue_rule` (ниже), у `CANCELLED` пусто. `client_ids` — ClientID посетителя Метрики для броней, созданных сайтом (`booking.source == "Amigorent"`), решение владельца 12.12.2026; у остальных строк пусто. Скрипт берёт визиты через Logs API за окно выгрузки + 2 дня (дата окончания — вчера), находит срабатывания цели «Успешная отправка бронирования» (455466183) и сопоставляет бронь с ближайшим срабатыванием в пределах ±10 с; время в логе читается как UTC+3 (не пояс счётчика). ClientID 0 пропускается; если два разных ClientID отличаются от лучшего меньше чем на 1 с — бронь пропускается; один ClientID у нескольких броней допустим. Запрос Logs API всегда удаляется (`clean`). Если Logs API недоступен, совпадений нет или медиана дельт вне ±2 с, CSV пишется без значений `client_ids`, печатается `clientids_skipped=<причина>`, а загрузка идёт как обычно по телефонам и почтам. Отключить подбор: `--no-client-ids`.

Порядок:
1. `cd /workspace/amigo-direct/metrika-crm && python3 export_rentprog.py --selftest`. Не OK — стоп, флаг `selftest_failed`.
2. `python3 export_rentprog.py --days 30` без `--upload`.
3. В лог `amigo-metrika/results/simple_orders/YYYY-MM-DD.log`: `window_days=30`, строк в `metrika_simple_orders_30d.csv` всего и по `PAID` / `IN_PROGRESS` / `CANCELLED`, строк с `emails_md5`. Пустой файл — API Метрики не вызывать, `empty_window=true`. Строку вывода `clientids …` записать как есть; `clientids_skipped=<причина>` — флаг и уведомление, загрузку не отменять. ClientID в лог не писать.
4. Строк больше нуля: `python3 export_rentprog.py --upload --i-confirm-upload --upload-path out-YYYY-MM-DD/metrika_simple_orders_30d.csv --merge-mode SAVE`. В лог код ответа; не 200 — `upload_failed` и уведомление.
5. `python3 export_rentprog.py --status` → `last_uploadings` в лог, токен вырезан.
6. `sharp_drop`: строк меньше предыдущего лога более чем на 50 % — флаг и уведомление, загрузку не отменять.

#### Файл для бота «Вебвизор Амиго»: `site_bookings_clientids_15d.csv`

Для разбора записей Вебвизора (записи хранятся 15 дней) бот «Вебвизор Амиго» получает файл броней, созданных сайтом (`booking.source == "Amigorent"`), за 15 календарных дней по Калининграду, заканчивающихся вчера: `/workspace/amigo-metrika-data/webvisor/site_bookings_clientids_15d.csv`, рядом служебный `site_bookings_clientids_15d.meta.json` (`generated_at`, окно, окно Logs API, число броней сайта, строк всего и по статусам, `unmatched` / `cid_zero` / `ambiguous`, медиана дельт, правило сопоставления). Колонки CSV: `client_id` (ClientID посетителя Метрики), `visit_datetime` (время срабатывания цели «Успешная отправка бронирования» 455466183, Europe/Kaliningrad), `metrika_status` (`PAID` / `IN_PROGRESS` / `CANCELLED` по текущему статусу брони в RentProg), `matched_delta_sec` (время создания брони минус время цели, секунды). В файл попадают только брони с однозначно найденным ClientID; id брони, телефоны, почты, имена, хэши и суммы не пишутся. Сопоставление то же, что для `client_ids` в `simple_orders`: ближайшее срабатывание цели в пределах ±10 с, время лога как UTC+3, ClientID 0 и неоднозначные пары пропускаются. Файл строится в том же запуске `export_rentprog.py`, что и выгрузка для `simple_orders`, из той же выгрузки Logs API (второго запроса нет): к шагу 2 добавляются флаги `--webvisor-out --webvisor-days 15`. Обновление — каждый понедельник и четверг вместе с `simple_orders_upload`, перерыв не больше 4 дней (сейчас Пн→Чт 3 дня, Чт→Пн 4 дня). Файлы пишутся атомарно (временный файл + переименование), каталог и файлы доступны на чтение другим ботам на этом компьютере. Если Logs API недоступен, совпадений нет или медиана дельт вне ±2 с, прежние файлы не перезаписываются, печатается `webvisor_skipped=<причина>`; выгрузка и загрузка идут как обычно, в лог — строка `webvisor …` как есть, при `webvisor_skipped` — флаг. CSV и meta вне git, в репозиторий не коммитить. ClientID в логи и чат не писать.

### `conversions_revenue_link`

После `simple_orders_upload` того же дня. Нет лога загрузки за сегодня — агрегаты не строить, сообщить в чат бота.

`python3 build_aggregates.py --meta out-YYYY-MM-DD/bookings_meta_no_pd.csv --results <клон>/amigo-metrika/results --upload-log amigo-metrika/results/simple_orders/YYYY-MM-DD.log`

Пишет два файла (ПД, телефонов и хэшей нет). Коммит — по `brief.md`, только `amigo-metrika/results/`. В лог: строк, строк с `revenue`.

`revenue_rule` (оба файла и колонка `revenue` в CSV Метрики): полная стоимость брони без залога = сумма полей REST RentProg `rental_cost + hours_cost + delivery + delivery_end + equipment + addons_cost + add_drivers_cost + insurance + clean_payment + gas + damage + fine + hours_cost_end + mileage_cost` (аренда, доп. часы, доставка и приём, оборудование, доп. услуги, доп. водители, страховка, мойка, топливо, повреждения, штрафы, пробег). Совпадает с `money.total` карточки брони MCP. Поле REST `total` для этого не годится: иногда не включает страховку, доставку при возврате или мойку, иногда уже включает мойку, иногда хранит сумму до скидки. Сверка 12.12.2026: 298 из 298 неслужебных броней, 382 из 385 вместе со служебными (3 служебные брони, у которых в MCP `total` = 0; в выгрузку они не попадают). В агрегатах выручка — только при `metrika_status=PAID`.

`source_rule` (с 13.12.2026): `client.source` (техническая метка с сайта, затем ручное значение); если пусто — канал `booking.source`: Amigorent → «Сайт без метки», vseprokaty.ru → своя группа, Сотрудник → «источник не указан». «Яндекс»/«Google» без технической метки → «Яндекс (не уточнено)» / «Google (не уточнено)».

**`results/conversions_revenue/YYYY-MM-DD.json`** (для Директа):
```
{ "generated_at": ISO, "window_days": 30, "upload_log": "amigo-metrika/results/simple_orders/YYYY-MM-DD.log",
  "revenue_rule": "...", "source_rule": "...",
  "rows": [ { "booking_id": int, "created": "YYYY-MM-DD HH:MM", "state": "<статус RentProg>",
              "metrika_status": "PAID|IN_PROGRESS|CANCELLED", "client_source": str, "source_group": str, "direct_campaign": str|null, "revenue": number|null } ] }
```
`revenue` — только у `PAID`, иначе `null`. `CampaignId` не подставлять.

**`results/bookings_by_source/YYYY-MM-DD.json`** (Директ, Авитолог, Маркетолог; только счётчики, без id броней):
```
{ "generated_at": ISO, "source_rule": "...", "revenue_rule": "...",
  "channel_values": { "site": ..., "employee": ..., "other": ..., "mixed": ... },
  "notes": { "Авито": "нижняя граница ...", "Яндекс (не уточнено)": "...", "Google (не уточнено)": "...", "Директ": "...", "источник не указан": "..." },
  "windows": { "7d": W, "30d": W } }
W = { "days": 7|30, "from": "YYYY-MM-DD HH:MM", "to": "...",
      "totals": C, "groups": { "Авито": C, "Директ": C, "Яндекс (не уточнено)": C, "Google (не уточнено)": C,
        "Карты и справочники": C, "2ГИС": C, "Рекомендации": C, "Сайт без метки": C, "vseprokaty.ru": C, "Прочее": C, "источник не указан": C },
      "direct_campaigns": { "direct-mk|direct|direct-brand|direct-rf|direct-rt|rsy-rf|rsy-kld|Директ: прочее": C + { "campaign_id", "campaign_name", "label" } },
      "by_source": { "<значение источника>": C + { "channel": "site|employee|other|mixed", "channel_counts": {...} } },
      "share_empty_client_source": 0..1 }
C = { "bookings", "paid", "in_progress", "cancelled", "revenue_paid" }
```
Группы (с 13.12.2026): Авито — «авито»/«avito»; Директ — метки `direct*`, `rsy*`; «Яндекс (не уточнено)» — «Яндекс»/«Yandex» без технической метки (любое написание), в Директ, Карты и Поиск не относится; «Google (не уточнено)» — «Google»/«Гугл» без технической метки; Карты и справочники — `yabiz*`, `googbiz*`, `googlemap`, `ЯКарты*`, `yamaprk*`; 2ГИС — `2gis*`, «2Гис*»; Рекомендации — «Рекомендация»; Сайт без метки — Amigorent/Амигорент/Сайт/website и бронь с каналом Amigorent при пустом `client.source`; vseprokaty.ru — метка или канал; «источник не указан» — `client.source` пуст и канал «Сотрудник». Директ по кампаниям (`direct_campaigns`): `direct-MK` → «Amigo МК от 27.11.24» (116164014), `direct` → Поиск (118451722), `direct-brand` → Бренд (716793412), `direct-rf` → Туристы РФ (716826933), `direct-rt` → Ретаргет (717019733), `rsy-rf` → Сети-РФ (705260591), `rsy-kld` → Сети-Кгд (45014174), остальные → «Директ: прочее». Переименование «Яндекс (все каналы Яндекса, не только Прокат)» → «Яндекс (не уточнено)»: потребителям (Авитолог, Директ, Маркетолог) обновить ключ. Остальные имена групп и полей не менять.

### `goals_reference_sync`

`GET /management/v1/counter/{counterId}/goals`, scope `metrika:read`. В файл — `id` и `name` из ответа. Цель, которой нет в ответе, в файл не добавлять. Файл перезаписывается. Загрузка `simple_orders` этот файл не ждёт.
