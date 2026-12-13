# Навыки xUnit (Vanessa-ADD)

Навык помогает писать тесты xUnit для [Vanessa-ADD](https://github.com/vanessa-opensource/add) во внешних обработках и запускать их через `vrunner`.

## Установка

Запустите команду в корне проекта и выберите агентов.

```sh
npx skills add yellow-hammer/skills-xunit
```

Для [Skills CLI](https://github.com/vercel-labs/skills) нужны Git и Node.js 22.20 или новее. Cursor и Codex используют одну папку `.agents/skills/`. При выборе Claude Code утилита по умолчанию создаёт в `.claude/skills/` символические ссылки на оригиналы.

## Что входит в набор

Skills CLI устанавливает только навыки. В [правилах](rules/) собраны короткие проверки для отдельных файлов.

| Навык | Для каких задач | Правило |
| --- | --- | --- |
| [xunit](skills/xunit/SKILL.md) | Регистрация экспортных процедур в модуле объекта, сборка обработки и проверка отчёта | [Модуль объекта](rules/xunit-tests.mdc) |

## Лицензия

MIT, см. [LICENSE](LICENSE).
