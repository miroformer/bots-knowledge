# План и сделанное — amigo-direct

Решения с обоснованием пишутся в `decisions.md`, здесь только статус; обновлять после каждого действия.

## Далее

- [ ] 30.11.2026 09:00 — первая еженедельная загрузка броней RentProg в Метрику (рутина), проверить число строк и сопоставление с визитами — [decisions.md](decisions.md)
- [ ] после появления сопоставленных заказов в Метрике — предложить владельцу добавить цели CRM-заказов в стратегию Поиска (только с «да») — [hypotheses.md](hypotheses.md)
- [ ] ТЗ разработчику: поле ClientID в брони и передача UTM в бронь (вариант Б) — [hypotheses.md](hypotheses.md)
- [ ] 05.12.2026 — промежуточная проверка H-20261128-01 (потолок 150 ₽): расход, CPC, позиция, цена брони — [hypotheses.md](hypotheses.md)
- [ ] 11.12.2026 10:00 — двухнедельная проверка Директа: поднять ценность брони в сетях до 1 300 ₽? поднять потолок ставки Поиска? — [playbook.md](playbook.md)
- [ ] уточнить статус брони на 58 800 ₽ в статусе «Другое» — [hypotheses.md](hypotheses.md)

## Сделано

- 28.11.2026 — прогноз ставок снят; потолок Поиска 150 ₽; канон гипотез — [bots-knowledge PR #4](https://github.com/miroformer/bots-knowledge/pull/4)
- 28.11.2026 — разделение инструкции на `instructions.md`/`playbook.md`, журналы ([bots-knowledge PR #1](https://github.com/miroformer/bots-knowledge/pull/1)); скрипты выгрузки в [amigorent PR #2](https://github.com/miroformer/amigorent/pull/2); скилл amigo-direct в Agent Store; удалён `car-copy.mdc` ([PR #2 bots-knowledge](https://github.com/miroformer/bots-knowledge/pull/2)); заведён `plan.md`.
- 27.11.2026 — назначена еженедельная загрузка броней RentProg в Метрику, первый запуск рутины 30.11.2026 — [decisions.md](decisions.md)
- 27.11.2026 — токен Метрики выпущен, первая загрузка броней через API прошла — [decisions.md](decisions.md)
- 27.11.2026 — цель «Клик на позвонить» в Поиске не меняли: уже была в стратегии — [decisions.md](decisions.md)
- 27.11.2026 — Поиск переведён на «Максимум конверсий», оплата за клики — [decisions.md](decisions.md)
- 27.11.2026 — бесплатный коллтрекинг Директа включён в Поиске, платный отвергнут — [decisions.md](decisions.md)
- 27.11.2026 — минус-фразы сначала предлагать, в кабинет только после согласия — [decisions.md](decisions.md)
- 27.11.2026 — инструкции Директа скопированы из amigorent — [decisions.md](decisions.md)
