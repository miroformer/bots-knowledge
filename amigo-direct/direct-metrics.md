# Метрики Директа

Общие правила достоверности (наблюдаемое vs предполагаемое, фиксация атрибуции, запрет выдуманных ID) — в [`_shared/glossary.md`](../_shared/glossary.md), [`_shared/access-rules.md`](../_shared/access-rules.md) и [`_global/`](../_global/README.md). Здесь только отчёты и запись API Директа. Общие правила ниже не повторяются.

## Назначение и границы

Бот Директа читает расход, клики, показы и CTR из Reports API. Справочник кампаний берёт из сервиса кампаний (ниже). Конверсии и выручку берёт из агрегатов `amigo-metrika` ([`_shared/data-contracts.md`](../_shared/data-contracts.md)): файл `amigo-metrika/results/conversions_revenue/`. Свою базу конверсий не создаёт: ни лист, ни выгрузку, ни копию столбца отчёта.

API Рентпрог и загрузку офлайн-конверсий этот бот не вызывает. Это рутины `amigo-metrika` (`amigo-metrika/playbook.md`).

Формулы CPA, ДРР и ROMI — в `metrics.md`. Метрики `ym:s:`, семплирование Reporting API и разбор `goal_id` Метрики — в `amigo-metrika/`, сюда не переносятся.

Идентификаторы в примерах — плейсхолдеры `<campaign_id>`, `<adgroup_id>`, `<goal_id>`.

## Reports API

Сервис отчётов API Директа v5. Запрос — HTTPS POST, тело JSON. Адрес: `https://api.direct.yandex.com/json/v501/reports`. Спецификация — [справка](https://yandex.ru/dev/direct/doc/ru/spec), адрес сервиса — [справка](https://yandex.ru/dev/direct/doc/ru/reports).

В `FieldNames` попадают только поля, которые выбранный `ReportType` принимает. Матрица — [допустимые поля](https://yandex.ru/dev/direct/doc/ru/fields-list).

| Поле | Что это | Куда можно |
|---|---|---|
| `CampaignId` | Идентификатор кампании | Не в `ACCOUNT_PERFORMANCE_REPORT`. В `CAMPAIGN_PERFORMANCE_REPORT`, `ADGROUP_PERFORMANCE_REPORT`, `AD_PERFORMANCE_REPORT`, `CRITERIA_PERFORMANCE_REPORT`, `SEARCH_QUERY_PERFORMANCE_REPORT` — атрибут. В `CUSTOM_REPORT` — сегмент |
| `AdGroupId` | Идентификатор группы | Не в `ACCOUNT_PERFORMANCE_REPORT` и не в `CAMPAIGN_PERFORMANCE_REPORT`. В `ADGROUP_PERFORMANCE_REPORT` и `CRITERIA_PERFORMANCE_REPORT` — атрибут. В `CUSTOM_REPORT` — сегмент |
| `Criteria` | Текст или имя условия показа | Только `CRITERIA_PERFORMANCE_REPORT` (атрибут), `CUSTOM_REPORT` и `SEARCH_QUERY_PERFORMANCE_REPORT` (сегмент). В фильтр и сортировку не ставится. Справка рекомендует `Criterion` вместо `Criteria` ([содержание отчёта](https://yandex.ru/dev/direct/doc/ru/report-format)) |
| `Cost` | Расход | Метрика во всех типах отчёта из матрицы |
| `Clicks` | Клики | Метрика во всех типах отчёта из матрицы |
| `Ctr` | CTR | Метрика во всех типах отчёта из матрицы |
| `AvgCpc` | Средняя цена клика | Метрика во всех типах отчёта из матрицы |
| `Impressions` | Показы | В примере справки по данным Метрики стоит рядом с `Clicks`. В `FieldNames` — только если матрица полей этого `ReportType` его принимает |

`IncludeVAT` в спецификации обязателен: `YES` или `NO`. Ряд с НДС и ряд без НДС не смешивать и не подписывать один другим.

Отчёт по кампаниям за период, без конверсий:

```json
{
  "params": {
    "SelectionCriteria": {
      "DateFrom": "YYYY-MM-DD",
      "DateTo": "YYYY-MM-DD",
      "Filter": [{
        "Field": "CampaignId",
        "Operator": "EQUALS",
        "Values": ["<campaign_id>"]
      }]
    },
    "FieldNames": ["CampaignId", "Cost", "Clicks", "Ctr", "AvgCpc"],
    "ReportName": "campaign-traffic",
    "ReportType": "CAMPAIGN_PERFORMANCE_REPORT",
    "DateRangeType": "CUSTOM_DATE",
    "Format": "TSV",
    "IncludeVAT": "YES"
  }
}
```

`AdGroupId` и `Criteria` в этот `ReportType` не добавлять.

Адрес `json/v5/reports` в запрос не ставить. Справка даёт JSON-адрес сервиса отчётов `json/v501/reports` ([сервис отчётов](https://yandex.ru/dev/direct/doc/ru/reports)).

## Сервис кампаний

Справочник кампаний — сервис `campaigns`, метод `get`. JSON-адрес: `https://api.direct.yandex.com/json/v501/campaigns` ([сервис кампаний](https://yandex.ru/dev/direct/doc/ru/campaigns/campaigns); вид адреса — [формат запроса](https://yandex.ru/dev/direct/doc/en/format)). Адрес в нижнем регистре. Токен в тело не кладётся.

`CampaignId`, `AdGroupId` и `Criteria` не выдумываются. Перед отчётом агент читает `amigo-direct/results/campaigns_reference.json` (рутина `direct_structure_sync`). Если файла нет — сначала справочник, потом отчёт. В запрос и в текст для LLM попадают только id из этого ответа. Группы и условия показа — из своих сервисов API, тем же правилом; отдельную базу под них не заводить.

## Goals и AttributionModels

Оба параметра — в той же спецификации отчёта.

`Goals` — массив идентификаторов целей Метрики, не больше 10. Это не список, который Директ ведёт сам. Если параметр передан, вместо общих `ConversionRate`, `Conversions`, `CostPerConversion`, `GoalsRoi` и `Revenue` приходят поля вида `<поле>_<goal_id>_<модель>`.

`AttributionModels`: `FCCD`, `LC`, `LSCCD`, `AUTO`. По умолчанию `LC`. Несколько моделей — отдельные столбцы, не одна цифра. Устаревшие `LSC`, `FC`, `LYDC`, `LYDCCD` не передавать: API подменяет их (`LSC` → `LSCCD`, `FC` → `FCCD`, `LYDC` и `LYDCCD` → `AUTO`) и возвращает предупреждение ([спецификация](https://yandex.ru/dev/direct/doc/ru/spec)).

В каждом запросе, где есть цели, модель указана явно. В `api_response_summary` записывается та модель, которая ушла в запрос. Отчёты с разными моделями или разными периодами не сравнивать как один ряд и не усреднять.

Пара отчётов направления в `instructions.md` → `## 7. Цели, звонки, CRM, атрибуция` (автоматическая и последний значимый) здесь не копируется. Рутина `direct_weekly_attribution_check` сравнивает `LC` и `LSCCD`. Это другая пара: с отчётами §7.4 её не сопоставлять. `LSC` в эту рутину не подставлять: это устаревшее имя `LSCCD`.

```json
{
  "params": {
    "Goals": ["<goal_id>"],
    "AttributionModels": ["AUTO"]
  }
}
```

Фрагмент вкладывается в тот же объект `params`, рядом с `FieldNames` и `ReportType`.

## Конверсии и выручка

Поля отчёта: `Clicks`, `Impressions`, `Cost`, `Ctr`, `AvgCpc`, `CostPerConversion`, `Conversions`, `ConversionRate`, `Revenue`.

`Clicks`, `Impressions`, `Cost`, `Ctr`, `AvgCpc` — поля Директа. `Conversions`, `ConversionRate`, `CostPerConversion` и `Revenue` справка считает по целям Метрики. Загрузка броней Рентпрог в Метрику — `simple_orders_upload` (`amigo-metrika/playbook.md`). Источник этих четырёх значений — Метрика, не кабинет Директа. Столбец отчёта — не вторая база.

Выручка оплаченной брони и `CostPerConversion` по ней — из агрегата `conversions_revenue`, расход — из отчёта Директа. Поле `Revenue` отчёта Директа эту выручку не подменяет.

Нет цели в `goals_reference.json` — конверсионные поля в запрос не ставить. В ответ не писать `null` вместо `Conversions`. В `handoff_to_metrika` — просьба проверить цели. Пустая ячейка ответа API при уже переданной цели — факт «в ячейке нет числа», не догадка, почему её нет.

## Применение `Revenue` в решениях

Директ выручку не считает. Для оплаченных броней читает `revenue` из агрегата `conversions_revenue`. Расход — из своего отчёта. Столбец `Revenue` отчёта Директа этот агрегат не подменяет.

1. Оценка кампаний. Цена оплаченной брони — расход кампании, делённый на число строк агрегата с `metrika_status=PAID`, которые Директ сопоставил с кампанией по `client_source` и своему справочнику. Это не `CostPerConversion` отчёта по всем конверсиям цели. Нет `revenue` в агрегате — в разбор идут `Conversions` с пометкой «без выручки».
2. Корректировка ставок. Сигнал для разбора в `instructions.md` §15 есть, когда в агрегате есть выручка оплаченных броней и в отчёте есть `CostPerConversion` по модели `LC`. Нет выручки — ставки по одному `ConversionRate` не предлагать, пока статус брони не проверен по агрегату. Этот файл ставки не меняет.
3. Еженедельный обзор. `direct_weekly_attribution_check` сравнивает `ConversionRate` по `LC` и `LSCCD` и отдельно `Revenue` по тем же двум моделям. Пары не усреднять и не смешивать с парой §7.4. `FC` и `LSC` в запрос не ставить: API подменяет их на `FCCD` и `LSCCD`.

## Лимиты Reports

По [ограничениям](https://yandex.ru/dev/direct/doc/ru/restrictions) на 08.12.2026:

- не больше 20 запросов к Reports за 10 секунд на пользователя;
- не больше 5 офлайн-отчётов в очереди на пользователя;
- готовый офлайн-отчёт хранится 5 часов;
- статистика доступна за последние три года от текущего месяца.

Превышение лимита запросов или очереди — HTTP `400`, не `429` ([коды](https://yandex.ru/dev/direct/doc/ru/codes)). Число запросов посчитать до отправки. «Не больше 10 запросов в минуту», «период одного отчёта не больше года» и «при превышении `429`» справка Reports не подтверждает — в расчёт не брать.

## Схема вывода

На каждый отчёт — JSON:

```json
{
  "query_intent": "что измеряется",
  "request": {
    "endpoint": "https://api.direct.yandex.com/json/v501/reports",
    "params": {}
  },
  "api_response_summary": {
    "rows": 0,
    "date_range": "YYYY-MM-DD..YYYY-MM-DD",
    "attribution_model": "LC|LSCCD|FCCD|AUTO|null"
  },
  "interpretation": {
    "measured_fact": "только числа и прямые следствия"
  },
  "limitations": [],
  "handoff_to_metrika": "какой вопрос требует конверсий или выручки, либо null"
}
```

В `measured_fact` нет фраз о причинах: «аудитория выгорела», «объявление не нравится». Принцип тот же, что в `amigo-metrika/instructions.md`, раздел 5; правила семплирования, `ym:s:` и форма из `amigo-metrika/instructions.md`, раздел 5 сюда не копируются.

## Рутины

Бот создаёт эти три рутины. Время — МСК. Калининград на час раньше (UTC+2, без перевода часов).

1. `direct_structure_sync` — каждый день в 05:00 МСК (04:00 Калининград). `campaigns.get` → `amigo-direct/results/campaigns_reference.json`. В файле id и имена из ответа API, без токена.
2. `direct_daily_metrics` — каждый день в 07:00 МСК (06:00 Калининград), после справочника. Вчерашние `CampaignId`, `Clicks`, `Impressions`, `Cost`, `Ctr`, `AvgCpc` по кампаниям из справочника. `ReportType` — `CAMPAIGN_PERFORMANCE_REPORT`, `DateRangeType` — `CUSTOM_DATE`, `Format` — `TSV`, `IncludeVAT` — как в примере выше, один режим на весь файл. Цели и конверсионные поля не запрашивать. Выход: `amigo-direct/results/daily_YYYY-MM-DD.json` схемой из раздела «Схема вывода». Это не база конверсий.
3. `direct_weekly_attribution_check` — каждый понедельник в 11:00 МСК (10:00 Калининград). Прошлая календарная неделя, понедельник–воскресенье. Один отчёт: `AttributionModels` `LC` и `LSCCD`, поля `ConversionRate` и `Revenue`, `Goals` только из `amigo-metrika/results/goals_reference.json`. Нет файла или нет нужной цели — запрос не отправлять, в `handoff_to_metrika` попросить проверку целей. Столбцы моделей не усреднять. `Revenue` с `ConversionRate` не складывать. Флаг `divergence_over_15` — только для `ConversionRate`: если обе цифры есть и модуль разности, делённый на большую из них, больше 0,15. Одна цифра 0, вторая нет — тоже флаг. Обе 0 — флага нет. Выход перезаписывается: `amigo-direct/results/weekly_attribution.json`. Загрузка броней идёт в тот же понедельник в 06:00 Калининград (`simple_orders_upload`), агрегат выручки — сразу после неё; проверка стоит позже, потому что привязка заказов к визитам в Метрике занимает до нескольких часов. Если последнего лога `simple_orders` нет или в нём `upload_failed`, в `limitations` записать, что слой заказов не подтверждён, и не объяснять расхождение причиной. Выручку оплаченных броней для решения брать из агрегата, не из этого столбца.

## Ссылки

- [`_shared/data-contracts.md`](../_shared/data-contracts.md) — кто пишет конверсии, выручку и справочники
- [`_shared/access-rules.md`](../_shared/access-rules.md) — кто каким API ходит
- [`_shared/glossary.md`](../_shared/glossary.md) — цель, сегмент, модель атрибуции
- `amigo-metrika/playbook.md` — рутины загрузки и агрегат выручки
- `metrics.md` — формулы CPA, ДРР, ROMI

## Запись: ставки и бюджеты

Чтение отчёта права на запись не даёт.

Если бот меняет ставки или бюджеты, лимиты этого файла не задают. Границы — канон направления:

- когда нужно «да» — `brief.md` → `## Запреты` и `instructions.md` → `## Когда спрашивать владельца`;
- правила ставок и бюджетов — `instructions.md` → `## 6. Стратегии: правила и лимиты` и `## 9. Ставки, гео, время`;
- суммы и потолки — `product.md` → «Сейчас» или «Тактика».

Каждое такое изменение логируется до того, как считать его сделанным. В записи: дата, объект (`<campaign_id>` или `<adgroup_id>`), что менялось, было → стало, основание. Место записи — `decisions.md`. Токен и приватная ссылка кабинета в журнал не попадают.
