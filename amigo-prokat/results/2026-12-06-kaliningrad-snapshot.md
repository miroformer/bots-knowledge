# Снимок выдачи Яндекс Проката — Калининград, 2026-12-06

Снято 2026-12-06 около 08:40 по Калининграду (UTC+2) из публичных страниц rentacar.yandex.ru, без входа и без кабинета. Данные взяты из встроенного в страницу JSON (`__NEXT_DATA__`). Запрос сайта по умолчанию: 08–11.12.2026, 3 суток. В каждой выдаче — первые 12 карточек; дальше подгрузка идёт на клиенте, её не снимал.

Страницы:
1. default — https://rentacar.yandex.ru/search?sublocation=kgd
2. price_asc — …&sort_by=price&sort_order=asc
3. price_desc — …&sort_by=price&sort_order=desc
4. economy — https://rentacar.yandex.ru/search/economy?sublocation=kgd
5. standart — https://rentacar.yandex.ru/search/standart?sublocation=kgd
6. monthly — https://rentacar.yandex.ru/russia/kaliningrad/monthly-rentals
7. city — https://rentacar.yandex.ru/russia/kaliningrad

Выводы (наблюдение, не причинность):
1. Амиго: рейтинг не показан; в default, standart, monthly и city на первой странице нет; в price_asc — места 3, 4, 5, 10; в economy — место 5.
2. Карточки Амиго: 5–6 фото, без скидки, без страховых опций, депозит 5 000 ₽, пробег без лимита, доставка 800 ₽.
3. У всех снятых карточек флаг мгновенного подтверждения `isinstantconfirm=true`, поэтому он ничего не различает.
4. Сортировка по умолчанию — `_Order2`, факторы неизвестны.

Сырые строки — `snapshot-raw.txt` (рядом). Формат: место, партнёр, рейтинг, брони, модель, год, тариф в сутки, скидка %, депозит, пробег, доставка, мин. срок в часах, число фото, опции.
