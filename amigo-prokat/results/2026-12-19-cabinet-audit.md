# Аудит кабинета rcadmin.yandex.net и сверка с RentProg — 2026-12-19

Только чтение: в кабинете и RentProg ничего не менялось. RentProg — через MCP `user-rentprog`, филиал 2. Персональных данных клиентов нет.

## Кабинет (снят 18–19.12.2026, версия v292)
- Разделы: Cars (Table, Models — 40 моделей), Bookings (Schedule, List, Payments, Payouts), Signal Center, Users, Settings (Company, Pricing, Payment, Rental).
- В кабинете нет рейтинга, отзывов, отчётов, фото авто (0 изображений) и настроек интеграции с RentProg.
- Компания: ИП Сорокин А. В.; налоговые/юр. данные заполнены, банковские реквизиты пусты.
- Rental: одновременные аренды — вкл; аренды с долгом — вкл; «только статусы Request/Draft/Confirmed» — вкл; grace 0 ч; подготовка авто 6 ч.
- Payment: наличные и карты РФ — вкл, безнал — выкл; возврат залога 3 дня.
- Брони: все с маркетплейса, комиссия 15% (ниже при промо). Причины прошлых отмен: «Долгое время обработки», «Car category not available».

## Доставка и возврат (/settings/company/points)
- Бесплатно: самовывоз/возврат ТЦ «Невский», Калининград, ул. А. Невского, 36В (часы офиса, зазор 6 ч).
- Платно в одну сторону, раб. время Вс–Сб 09:00–19:00 / нерабочее: Аэропорт KGD (Храброво) 1 500 / 3 000 ₽; Калининград 800 / 1 500 ₽; Светлогорск 2 500 / 3 500 ₽; Зеленоградск 2 000 / 3 000 ₽.
- Без цены: Пионерский, Янтарный, Советск, Балтийск, Черняховск.
- «Delivery available (min. days)» и «Free delivery (min. days)» пусты у всех точек.

## Цены (₽/сутки; 1 день = 2+ дня)
Sandero 2012 — 1 900; Largus / Ravon R2 / Logan — 2 000; Almera — 2 300; Rio / Rapid / Solaris — 2 400–2 500; Qashqai / Vesta / Москвич / Granta — 3 500; Omoda C5 / Tiggo — 3 800; K5 / Camry — 4 200–5 000; Highlander — 5 000; Mustang Cabrio — 8 000. Сезоны «Предновый год» (25–31.12) и «Новый Год» (1–10.01), напр. Highlander 6 500, Mustang 9 500.

Предупреждения кабинета:
- Не заполнены ставки у 4 категорий в «Предновый год»: Lada Granta, Largus 2019, Lada Vesta, Vesta SW Cross.
- Не заполнены лимиты пробега у 46 категорий.
- Партнёрские скидки пусты (в бронях работают промокоды площадки, напр. PROKATAVG1 12%).
- Deposits = «None», а в бронях залог 5 000 ₽ (3 000–20 000).

## Сверка 75 машин кабинета с RentProg (по нормализованному госномеру)
- В кабинете: 75 (Available 21, On hold 37, Sold 8, Not available 7, Not ready 2; маркетплейс «—» у 15).
- В RentProg филиал 2: 89 активных (70 «Можно выдавать», 9 долгосрочная аренда, 8 «Не выдавать», 2 обслуживание), 0 неактивных вне архива, 99 в архиве.
- Совпало с активными в РП: 63; с архивными: 11; не найдено: 1.

### 1. Критично: в РП в архиве / «Не выдавать» / нет, а в кабинете не Sold и маркетплейс = true (7)
| Госномер | Модель (rcadmin) | Статус rcadmin | Маркетплейс | RentProg (филиал 2) |
|---|---|---|---|---|
| С 649 АА 39 | Kia Rio 2017 | On hold | true | АРХИВ, КР5 Kia Rio |
| С 414 ВЕ 39 | Skoda Rapid | On hold | true | АРХИВ, ШР3 Skoda Rapid 2018 |
| У 955 АО 39 | Chery Tiggo 8 Pro | On hold | true | НЕТ в РП |
| Т 634 АК 39 | Lada Largus | Not available for rent | true | АРХИВ, ЛЛ5 Lada Largus |
| Р 420 РН 39 | Chevrolet Spark | Not available for rent | true | АРХИВ, ШС7 Chevrolet Spark |
| Т 918 КХ 39 | Kia Rio 2017 | On hold | true | АРХИВ, КР6 Kia Rio |
| С 543 ТР 39 | BMW 318i | On hold | true | активна, state 5 «Не выдавать», БМ3 BMW 318i |

Примечание: У 955 АО 39 (Tiggo 8 Pro) в РП нет, но есть активная У995АО39 ЧТ Chery Tiggo 8 Pro (долгосрочная аренда) — вероятно опечатка номера в одной из систем.

### 2. Sold в кабинете, но маркетплейс = true (7)
| Госномер | Модель (rcadmin) | Статус rcadmin | Маркетплейс | RentProg (филиал 2) |
|---|---|---|---|---|
| Т 067 МС 39 | Lada Vesta SW Cross | Sold | true | АРХИВ, ЛВ1 Lada Vesta SW Cross |
| С 297 КМ 39 | Lada Largus | Sold | true | АРХИВ, ЛЛ4 Lada Largus |
| У 337 АА 39 | Lada Granta | Sold | true | АРХИВ, ЛГ2 Lada Granta |
| Т 913 КЕ 39 | Hyundai Solaris | Sold | true | активна, state 5 «Не выдавать», ХС11 Hyundai Solaris |
| С 323 ММ 39 | Nissan Almera | Sold | true | активна, state 5 «Не выдавать», А12 Nissan Almera Black |
| Т 138 КЕ 39 | Hyundai Solaris | Sold | true | АРХИВ, ХС8 Hyundai Solaris |
| С 534 МУ 39 | Lada Vesta | Sold | true | АРХИВ, ЛВ Lada Vesta |

Ещё С 105 ТС 39 Hyundai Solaris — Sold, маркетплейс «—» (ок).

### 3a. Активны в РП, но нет в кабинете (26)
- С031ОМ39 — Р5 Ravon R2 Promo, state 1 «Можно выдавать»
- С294НР39 — Р2 Ravon R2 Blue, state 5 «Не выдавать»
- С142ОУ39 — Р9 Ravon R2 Black, state 1 «Можно выдавать»
- С290РН39 — Р11 Ravon R2 Blue, state 1 «Можно выдавать»
- С367РН39 — Р12 Ravon R2 Black, state 1 «Можно выдавать»
- С117РУ39 — Р13 Ravon R2 Green, state 1 «Можно выдавать»
- Р903СА39 — ХС9 Hyundai Solaris 2014, state 5 «Не выдавать»
- Т224ОК39 — ШР4 Skoda Rapid 2021, state 5 «Не выдавать»
- С870МХ39 — ФП1 Volkswagen Polo, state 5 «Не выдавать»
- О416РТ154 — ФП2 Volkswagen Polo 2021, state 1 «Можно выдавать»
- О286УР154 — ФП4 Volkswagen Polo 2022, state 1 «Можно выдавать»
- У692АВ39 — ФП6 Volkswagen Polo, state 1 «Можно выдавать»
- С851КХ39 — ФД Volkswagen Jetta, state 4 «В долгосрочной аренде»
- С741УТ39 — ШО2 Skoda Octavia White MT, state 1 «Можно выдавать»
- У659АЕ39 — ШО3 Skoda Octavia White AT, state 1 «Можно выдавать»
- Т556НХ39 — ШО4 Skoda Octavia MT, state 1 «Можно выдавать»
- С249ХВ39 — Ф1 Ford Mondeo, state 1 «Можно выдавать»
- Т639ОХ39 — КО Kia Optima, state 1 «Можно выдавать»
- Т785РК39 — КО1 Kia Optima, state 1 «Можно выдавать»
- Т055ЕВ39 — ШОР Chevrolet Orlando, state 1 «Можно выдавать»
- Т570ОВ39 — ЧТ3 Chery Tiggo 7 PRO, state 1 «Можно выдавать»
- Т250МС39 — ЧС Changan uni-s, state 1 «Можно выдавать»
- Т800КТ39 — ФТ2 Volkswagen Tiguan 2020, state 5 «Не выдавать»
- У995АО39 — ЧТ Chery Tiggo 8 Pro, state 4 «В долгосрочной аренде»
- У511ВС39 — МБА Mercedes-Benz A180 Long, state 1 «Можно выдавать»
- Т124РМ39 — ХХ Hyundai H-1, state 1 «Можно выдавать»

### 3b. Есть в РП (можно выдавать / долгоср.), но в кабинете маркетплейс «—», Not available или Not ready (19)
| Госномер | Модель (rcadmin) | Статус rcadmin | Маркетплейс | RentProg (филиал 2) |
|---|---|---|---|---|
| У 874 АМ 39 | OMODA S5 | Available for rent | — | активна, state 1 «Можно выдавать», ОМС7 Omoda S5 Blue |
| У 317 АМ 39 | Exeed LX | Not available for rent | true | активна, state 1 «Можно выдавать», ЭЛ Exeed LX |
| С 165 ЕЕ 39 | BMW X2 | Available for rent | — | активна, state 1 «Можно выдавать», БМХ BMW X2 |
| У 904 АА 39 | OMODA C5 | On hold | — | активна, state 1 «Можно выдавать», ОМ3 Omoda C5 |
| Р 730 АН 39 | Renault Sandero | Not available for rent | true | активна, state 1 «Можно выдавать», РС4 Renault Sandero 2012 |
| У 346 АК 39 | OMODA S5 | On hold | — | активна, state 1 «Можно выдавать», ОМС5 Omoda S5 Gray |
| У 270 АА 39 | Haval Jolion | Not available for rent | true | активна, state 4 «В долгосрочной аренде», ХД Haval Jolion |
| С 657 ХУ 39 | OMODA S5 | Available for rent | — | активна, state 1 «Можно выдавать», ОМС2 Omoda S5 White |
| С 177 НМ 39 | Nissan Almera | Not ready | true | активна, state 4 «В долгосрочной аренде», А14 Nissan Almera Black |
| Т 089 ВВ 39 | Hyundai Solaris 2019 | Not available for rent | true | активна, state 1 «Можно выдавать», ХС6 Hyundai Solaris |
| С 625 ХМ 39 | OMODA S5 | On hold | — | активна, state 4 «В долгосрочной аренде», ОМС6 Omoda S5 White |
| С 282 КМ 39 | Renault Logan | On hold | — | активна, state 1 «Можно выдавать», Л2 Renault Logan МТ |
| У 075 АА 39 | OMODA C5 | Available for rent | — | активна, state 1 «Можно выдавать», ОМ2 OMODA C5 |
| С 165 СК 39 | Ravon R2 | On hold | — | активна, state 1 «Можно выдавать», Р14 Ravon R2 Blue |
| У 054 АК 39 | OMODA S5 | Available for rent | — | активна, state 1 «Можно выдавать», ОМС4 Omoda S5 White |
| У 705 АЕ 39 | OMODA S5 | On hold | — | активна, state 1 «Можно выдавать», ОМС3 Omoda S5 White |
| С 915 МХ 39 | Nissan Almera | Not available for rent | true | активна, state 4 «В долгосрочной аренде», А13 Nissan Almera Red |
| С 413 СЕ 39 | Renault Logan | On hold | — | активна, state 1 «Можно выдавать», Л4 Renault Logan МТ |
| С 745 ОТ 39 | Ravon R2 | Not ready | true | активна, state 1 «Можно выдавать», Р8 Ravon R2 Black |

## Брони декабря 2026 ↔ RentProg
| Бронь Проката | Кабинет | RentProg | booking.source | client.source | description |
|---|---|---|---|---|---|
| 26BYD-ZZ77ZE + 26BYD-XZAJT1 | R2 С933ОМ39, 10–12 и 12–13.12; 4 600 + 2 000 ₽ | одна бронь id 753202 (№44325), «Отъездила», авто заменено на Р8 (С745ОТ39), продление 12.12, total 6 600 ₽ | Сотрудник | ЯндексДрайв | «Яндекс прокат, без залога» |
| 26BYD-9CMR8S | Omoda S5 GT С530ХМ39, 05–06.12; 2 552 ₽ | id 749960 (№44248), «Отъездила», то же авто, total 2 446 ₽ | Сотрудник | пусто | «яндкес» |
| 26BYD-N9BKEZ (отмена) | Sandero С090ОН39, 10–12.12; 4 800 ₽ | клиентской брони нет; вероятный служебный холд id 753138 (№44321, technical, архив 09.12) | Сотрудник | клиент-заглушка | пусто |

Вывод: отдельной метки Яндекс Проката в RentProg нет. Брони заводятся вручную (booking.source = «Сотрудник»), коды 26BYD в РП не пишутся, client.source — «ЯндексДрайв» или пусто (значения «Яндекс Прокат» в справочнике нет), признак канала только в свободном тексте description. Посчитать Прокат по `amigo-metrika/results/bookings_by_source` сейчас нельзя — только сверкой с кабинетом.
