# amigo-direct

Направление: Яндекс Директ для Автопрокат Амиго. Бот: «Яндекс директ». Код проекта остаётся в репозитории `miroformer/amigorent` (скрипты выгрузки — `scripts/metrika-crm/`).

При смене задачи сначала перечитать `instructions.md`, `playbook.md`, `hypotheses.md`, `decisions.md` этой папки и `_global/house-rules.md`.

- `instructions.md` — канон: «что правильно и где границы».
- `playbook.md` — рабочий регламент: «как действовать в ситуации».
- Скилл направления — короткий рецепт в Agent Store (`/cursor/stores/user/skills/amigo-direct`); ссылается сюда, не пересказывает канон. Черновик скилла в этом репозитории не хранится.

## Файлы, перенесённые из amigorent

Источник копий: `miroformer/amigorent`, коммит `959b29006009ed5f802a50d03970a0b8ac37774f` (2026-11-27, ветка `main`).

| Файл здесь | Исходный путь в amigorent | Статус |
|---|---|---|
| `instructions.md` и `playbook.md` | `docs/yandex-direct-playbook.md` | Оригинал удалён из `amigorent` в коммите `ae666b22d6495afa8c66c9bf525594c44d1df615`. 28.11.2026 текст разделён по ролям: правила — в `instructions.md`, сценарии и чек-листы — в `playbook.md`. Старое имя `yandex-direct-playbook.md` удалено. |
| `car-copy.mdc` | `.cursor/rules/car-copy.mdc` | Оригинал остаётся в `amigorent` как рабочее правило Cursor. Копия здесь — справочная. |

`car-copy.mdc` — правила текстов карточек авто на amigorent.ru (не инструкция Директа, но лежало в том же репозитории как правило знаний).
