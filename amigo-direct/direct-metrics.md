# Метрики Директа

Общие правила достоверности (наблюдаемое vs предполагаемое, фиксация атрибуции, запрет выдуманных ID) — в [`_shared/`](../_shared/) и [`_global/`](../_global/README.md). Здесь только отчёты и запись API Директа.

Формулы CPA, ДРР и ROMI — в `metrics.md`. Конверсии по целям принадлежат Метрике: [`_shared/data-contracts.md`](../_shared/data-contracts.md). Метрики `ym:s:`, семплирование Reporting API и `goal_id` Метрики — в `amigo-metrika/`, сюда не переносятся.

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

## Goals и AttributionModels

Оба параметра — в той же спецификации отчёта.

`Goals` — массив идентификаторов целей Метрики, не больше 10. Это не список, который Директ ведёт сам. Если параметр передан, вместо общих `ConversionRate`, `Conversions`, `CostPerConversion`, `GoalsRoi` и `Revenue` приходят поля вида `<поле>_<goal_id>_<модель>`.

`AttributionModels`: `FCCD`, `LC`, `LSCCD`, `AUTO`. По умолчанию `LC`. Несколько моделей — отдельные столбцы. Устаревшие `LSC`, `FC`, `LYDC`, `LYDCCD` не передавать: API подменяет их (`LSC` → `LSCCD`, `FC` → `FCCD`, `LYDC` и `LYDCCD` → `AUTO`) и возвращает предупреждение. Какую пару фиксировать в отчёте этого направления — `instructions.md` → `## 7. Цели, звонки, CRM, атрибуция`, здесь не копируется.

```json
{
  "params": {
    "Goals": ["<goal_id>"],
    "AttributionModels": ["AUTO"]
  }
}
```

Фрагмент вкладывается в тот же объект `params`, рядом с `FieldNames` и `ReportType`.

## ConversionRate и CostPerConversion

`ConversionRate` и `CostPerConversion` имеют смысл только если на счётчике Метрики настроены цели: справка считает их по данным Метрики. Нет целей — эти поля не о чём не говорят и не заменяют расход, клики и CTR.

Конверсии брать из агрегатов Метрики, а не из своей таблицы. Столбец отчёта Директа — не вторая база и не источник истины. Владелец и читатели — [`_shared/data-contracts.md`](../_shared/data-contracts.md).

## Запись: ставки и бюджеты

Чтение отчёта права на запись не даёт.

Если бот меняет ставки или бюджеты, лимиты этого файла не задают. Границы — канон направления:

- когда нужно «да» — `brief.md` → `## Запреты` и `instructions.md` → `## Когда спрашивать владельца`;
- правила ставок и бюджетов — `instructions.md` → `## 6. Стратегии: правила и лимиты` и `## 9. Ставки, гео, время`;
- суммы и потолки — `product.md` → «Сейчас» или «Тактика».

Каждое такое изменение логируется до того, как считать его сделанным. В записи: дата, объект (`<campaign_id>` или `<adgroup_id>`), что менялось, было → стало, основание. Место записи — `decisions.md`. Токен и приватная ссылка кабинета в журнал не попадают.
