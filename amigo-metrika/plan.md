# План: Автопрокат Амиго / Яндекс Метрика

Дальнейшие шаги, разовые даты и отложенные вопросы. Одна строка на пункт и ссылка на файл с подробностями.

Шаги операции — `playbook.md`. Причина решения — `decisions.md`.

Пункт в списке — открытая работа. После выполнения строка снимается. Раздел «Сделано» не веди: итог — одна строка в `decisions.md` (решение) или `results/_index.md` (выгрузка).

Ежедневная проверка открывает раздел «Разовые даты» и выполняет пункт на сегодня.

## Далее

Порядок по очереди:

1. [ ] Пробный прогон без загрузки: `python3 export_rentprog.py --days 30` без `--upload`, на компьютере ботов. В отчёт: окно, число строк `PAID` / `IN_PROGRESS` / `CANCELLED`, строк в файле. Без телефонов, имён, хэшей и токенов — `playbook.md` → `### simple_orders_upload`
2. [ ] Проверка токена Метрики на чтение, без вывода токена: список целей счётчика `48045371` (Management API) и один запрос Reporting API. В отчёт: коды ответов и «токена достаточно / не хватает права `metrika:read`». Не хватает — вопрос владельцу через Маркетолога — `_shared/access-rules.md`
3. [ ] Завести рутины из раздела «Регулярное» ниже: `goals_reference_sync`, `simple_orders_upload`, `conversions_revenue_link`. Первый боевой запуск — понедельник 14.12.2026
4. [ ] Подготовить черновик `instructions.md` по `_template/standard/README.md` и отправить владельцу через Маркетолога на «да» — `_global/escalation.md`. Канон без «да» не вносить

## Регулярное

Время — Калининград (UTC+2). Решение владельца 12.12.2026: загрузка и агрегат по понедельникам и четвергам (`decisions.md`; 10.12 было раз в неделю). Шаги операций — `playbook.md`. Рутины живут в боте; здесь расписание и текст промпта.

| Рутина | Расписание | Результат |
|---|---|---|
| `goals_reference_sync` | `CRON_TZ=Europe/Kaliningrad 0 4 * * 1` — понедельник 04:00 (05:00 МСК) | `amigo-metrika/results/goals_reference.json` |
| `simple_orders_upload` | `CRON_TZ=Europe/Kaliningrad 0 6 * * 1,4` — понедельник и четверг 06:00 (07:00 МСК) | `amigo-metrika/results/simple_orders/YYYY-MM-DD.log` |
| `conversions_revenue_link` | `CRON_TZ=Europe/Kaliningrad 30 6 * * 1,4` — понедельник и четверг сразу после загрузки (около 06:30) | `amigo-metrika/results/conversions_revenue/YYYY-MM-DD.json` |

Директ читает результат позже: в 09:00 рутина `rentprog`, в 10:00 `direct_weekly_attribution_check` (`amigo-direct/plan.md`).

### `goals_reference_sync`

- Расписание: `CRON_TZ=Europe/Kaliningrad 0 4 * * 1` — понедельник 04:00
- Время срабатывания: гибкое, ±15 мин
- Срок: бессрочно

Текст рутины:

````
Прочитай bots-knowledge/amigo-metrika/brief.md и playbook.md, раздел «goals_reference_sync». Выполни его: список целей счётчика через Management API (scope metrika:read) запиши в amigo-metrika/results/goals_reference.json, только id и name из ответа, файл перезаписывается. Цель, которой нет в ответе, в файл не добавляй. Токен не печатай и не коммить. Ничего в Метрике и Рентпрог не менять. Владельцу пиши только при ошибке API.
````

### `simple_orders_upload`

- Расписание: `CRON_TZ=Europe/Kaliningrad 0 6 * * 1,4` — понедельник и четверг 06:00
- Время срабатывания: гибкое, ±15 мин
- Срок: бессрочно
- Примечание: Окно 30 дней, `merge_mode=SAVE`. Первый боевой запуск — 14.12.2026, до него пробный прогон без загрузки (раздел «Далее»).

Текст рутины:

````
Прочитай bots-knowledge/amigo-metrika/brief.md и playbook.md, раздел «simple_orders_upload». Выполни порядок из этого раздела: скрипт export_rentprog.py с окном 30 дней сначала без загрузки, затем загрузка simple_orders с merge_mode SAVE, код ответа и статус последних загрузок в лог amigo-metrika/results/simple_orders/YYYY-MM-DD.log. Офлайн-конверсии не вызывай. weekly_upload.sh не запускай. Брони и CSV в git не коммить. Телефоны, имена, хэши, суммы и токены не пиши ни в лог, ни в чат. При флагах sharp_drop или upload_failed отправь уведомление в чат этого бота по формату из playbook.md. Ничего в Рентпрог не писать.
````

### `conversions_revenue_link`

- Расписание: `CRON_TZ=Europe/Kaliningrad 30 6 * * 1,4` — понедельник и четверг сразу после загрузки
- Время срабатывания: гибкое, ±15 мин
- Срок: бессрочно

Текст рутины:

````
Прочитай bots-knowledge/amigo-metrika/playbook.md, раздел «conversions_revenue_link». Выполни его после simple_orders_upload этого же дня: возьми bookings_meta_no_pd.csv того же запуска и запиши amigo-metrika/results/conversions_revenue/YYYY-MM-DD.json с полями из раздела. Выручка только у строк со статусом PAID. CampaignId не подставляй. Телефонов и хэшей в файле нет. Если лога загрузки за сегодня нет, агрегат не строй и сообщи об этом в чат этого бота. Папку results/ коммить только по правилам из brief.md.
````

## Разовые даты

- 2026-12-14 — первый боевой запуск трёх рутин в понедельник: проверить лог `simple_orders`, число строк, наличие `conversions_revenue/2026-12-14.json` и `goals_reference.json` — `playbook.md`
- 2026-12-14 — убедиться, что Директ пересоздал рутину `rentprog` и не запускает старую загрузку — `amigo-direct/plan.md`, рутина `rentprog`

## Отложенные вопросы

- Контур B (Вебвизор) с 12.12.2026 ведёт бот «Вебвизор Амиго» (решение владельца 12.12.2026; инструкция — `../amigo-webvisor/source-instruction.md`). Метрика даёт ему воронку, замер эффекта и ClientID броней сайта.
- Главная метрика направления — `product.md` → «Постоянное» (сейчас [ЗАПОЛНИТЬ]).
