# Claude Code Skills Collection

Коллекция готовых **SKILL.md** файлов для [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) и совместимых клиентов (Copilot Chat в VS Code тоже умеет читать `SKILL.md`).

Skill — это переиспользуемый рабочий процесс с инструкциями, которые модель загружает только при необходимости, экономя контекст.

## Что внутри

```
skills/
├── api-design/              # Проектирование REST/GraphQL API
├── code-review/             # Структурированный code review
├── debugging-async/         # Дебаг async/await кода
├── git-bisect/              # Поиск регрессий через git bisect
├── performance-profiling/   # Профилирование Python/Node
├── refactor-large-file/     # Безопасный рефакторинг 1000+ строк
├── sql-optimization/        # EXPLAIN, индексы, медленные запросы
├── testing-pyramid/         # Unit/integration/e2e стратегия
├── typescript-types/        # Сложные TS-типы и generics
└── writing-docs/            # README, CHANGELOG, ADR
```

## Как использовать

### Claude Code

Скопируй нужные папки в `~/.claude/skills/`:

```bash
git clone https://github.com/setmpp/claude-code-skills.git
mkdir -p ~/.claude/skills
cp -r claude-code-skills/skills/* ~/.claude/skills/
```

Claude автоматически подхватит описания всех `SKILL.md` и предложит загрузить нужный когда задача подойдёт.

### VS Code (Copilot Chat)

Положи `SKILL.md` в `.github/instructions/` или используй формат [Custom Instructions](https://docs.github.com/en/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses).

### Cursor

Скопируй содержимое `SKILL.md` в `.cursorrules` или используй [Project Rules](https://docs.cursor.com/context/rules-for-ai).

## Анатомия Skill

```markdown
---
name: my-skill
description: Use when X. Detailed description of when to invoke.
---

# Skill Name

## When to use
- Triggers
- Examples

## Workflow
1. Step 1
2. Step 2

## Output format
...
```

Ключевое — `description` во frontmatter: модель решает грузить skill или нет именно по этому полю.

## Контрибьютить

PR welcome. Один skill = одна папка с `SKILL.md`. Описание скилла должно начинаться с **"Use when ..."** — именно так модель понимает триггер.

## Лицензия

[MIT](LICENSE)
