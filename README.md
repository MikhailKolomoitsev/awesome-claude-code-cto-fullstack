# Awesome Claude Code for CTO & Full-Stack Web

Відібрана збірка репозиторіїв для Claude Code: від офіційних інструментів до
практик, які реально використовують CTO та full-stack веб-команди.

> Зірки та дати перевірені через GitHub API станом на **2026-12-19**.
> Архівні репозиторії виключено. Лише те, що активно підтримується.

## Зміст
- [Старт: офіційне](#старт-офіційне)
- [Best practices та CLAUDE.md](#best-practices-та-claudemd)
- [Методології та workflow](#методології-та-workflow)
- [Skills та плагіни](#skills-та-плагіни)
- [Subagents](#subagents)
- [Hooks та безпека](#hooks-та-безпека)
- [MCP-сервери для веб-розробки](#mcp-сервери-для-веб-розробки)
- [CI/CD та автоматизація](#cicd-та-автоматизація)
- [Наглядність і вартість](#наглядність-і-вартість)
- [Інші awesome-списки](#інші-awesome-списки)
- [Вибір моделі під задачу](#вибір-моделі-під-задачу)
- [Рекомендований стартовий стек](#рекомендований-стартовий-стек)

## Старт: офіційне

| Репозиторій | ⭐ | Навіщо |
|---|---|---|
| [anthropics/claude-code](https://github.com/anthropics/claude-code) | 160k | Сам Claude Code: issues, changelog, приклади |
| [anthropics/skills](https://github.com/anthropics/skills) | 210k | Офіційний репозиторій Agent Skills |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 50k | Офіційний каталог перевірених плагінів |
| [anthropics/claude-agent-sdk-typescript](https://github.com/anthropics/claude-agent-sdk-typescript) | 1.9k | Agent SDK для TS: свої агенти на базі Claude Code |
| [anthropics/claude-agent-sdk-python](https://github.com/anthropics/claude-agent-sdk-python) | 8.8k | Те саме для Python |

## Best practices та CLAUDE.md

| Репозиторій | ⭐ | Навіщо |
|---|---|---|
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | 74k | Від vibe coding до agentic engineering: практики, що працюють |
| [trailofbits/claude-code-config](https://github.com/trailofbits/claude-code-config) | 2.2k | Опініонований конфіг від Trail of Bits: дефолти та workflow для команди |
| [ChrisWiles/claude-code-showcase](https://github.com/ChrisWiles/claude-code-showcase) | 6.1k | Повний приклад проєктної конфігурації: hooks, skills, agents, GitHub Actions |
| [abhishekray07/claude-md-templates](https://github.com/abhishekray07/claude-md-templates) | 349 | Шаблони та правила написання CLAUDE.md |
| [FerroxLabs/agents-md](https://github.com/FerroxLabs/agents-md) | 785 | Drop-in AGENTS.md, що змушує агента поводитись як senior |
| [coleam00/context-engineering-intro](https://github.com/coleam00/context-engineering-intro) | 14k | Context engineering: як давати агенту правильний контекст |

## Методології та workflow

| Репозиторій | ⭐ | Навіщо |
|---|---|---|
| [obra/superpowers](https://github.com/obra/superpowers) | 341k | Skills-фреймворк і методологія розробки (план, TDD, review) |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | 126k | Production-grade інженерні skills від Addy Osmani |
| [github/spec-kit](https://github.com/github/spec-kit) | 156k | Spec-Driven Development: від специфікації до коду |
| [OneRedOak/claude-code-workflows](https://github.com/OneRedOak/claude-code-workflows) | 3.9k | Робочі workflow: code review, security review, design review |
| [shinpr/claude-code-workflows](https://github.com/shinpr/claude-code-workflows) | 728 | Workflow, що тримають дослідження в межах погодженого результату |
| [peterkrueck/Claude-Code-Development-Kit](https://github.com/peterkrueck/Claude-Code-Development-Kit) | 1.4k | Kit з туторіалом та інсталятором |

## Skills та плагіни

### Загальні каталоги
| Репозиторій | ⭐ | Навіщо |
|---|---|---|
| [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates) | 35k | Реєстр і CLI: agents, commands, skills, hooks, MCP, settings |
| [wshobson/agents](https://github.com/wshobson/agents) | 44k | Плагіни, агенти, skills і команди (marketplace) |
| [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) | 31k | 400+ skills, широке покриття ролей |
| [obra/superpowers-marketplace](https://github.com/obra/superpowers-marketplace) | 1.4k | Курований marketplace плагінів |
| [VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills) | 38k | Каталог 1000+ skills від офіційних команд і спільноти |

### Web / full-stack
| Репозиторій | ⭐ | Навіщо |
|---|---|---|
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | 36k | Офіційні skills Vercel: React, Next.js, деплой |
| [vercel-labs/next-skills](https://github.com/vercel-labs/next-skills) | 1k | Skills для Next.js |
| [supabase/agent-skills](https://github.com/supabase/agent-skills) | 3.3k | Skills для роботи з Supabase (Postgres, auth, storage) |
| [stripe/ai](https://github.com/stripe/ai) | 2.1k | Stripe для AI-продуктів: платежі, MCP, skills |
| [getsentry/toolkit](https://github.com/getsentry/toolkit) | 1k | Agentic-інструменти Sentry для помилок і моніторингу |

## Subagents

| Репозиторій | ⭐ | Навіщо |
|---|---|---|
| [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) | 27k | 100+ спеціалізованих субагентів |
| [0xfurai/claude-code-subagents](https://github.com/0xfurai/claude-code-subagents) | 1k | 100+ production-ready субагентів для розробки |

## Hooks та безпека

| Репозиторій | ⭐ | Навіщо |
|---|---|---|
| [disler/claude-code-hooks-mastery](https://github.com/disler/claude-code-hooks-mastery) | 4k | Повний розбір hooks на прикладах |
| [karanb192/claude-code-hooks](https://github.com/karanb192/claude-code-hooks) | 606 | Hooks + marketplace: безпека, вартість, продуктивність |
| [anthropics/claude-code-security-review](https://github.com/anthropics/claude-code-security-review) | 7.4k | GitHub Action для security review змін |
| [trailofbits/skills](https://github.com/trailofbits/skills) | 9k | Skills для аудиту та пошуку вразливостей |
| [trailofbits/skills-curated](https://github.com/trailofbits/skills-curated) | 556 | Перевірений спільнотою marketplace |

## MCP-сервери для веб-розробки

| Репозиторій | ⭐ | Навіщо |
|---|---|---|
| [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) | 93k | Референсні MCP-сервери |
| [upstash/context7](https://github.com/upstash/context7) | 67k | Актуальна документація бібліотек прямо в контексті |
| [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp) | 41k | Браузер і E2E-тести через Playwright |
| [github/github-mcp-server](https://github.com/github/github-mcp-server) | 35k | Офіційний GitHub MCP: PR, issues, Actions |
| [makenotion/notion-mcp-server](https://github.com/makenotion/notion-mcp-server) | 4.8k | Офіційний Notion MCP |

## CI/CD та автоматизація

| Репозиторій | ⭐ | Навіщо |
|---|---|---|
| [anthropics/claude-code-action](https://github.com/anthropics/claude-code-action) | 10k | Claude Code у GitHub Actions: review, імплементація з issue |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) | 29k | Kanban для паралельних агентів |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 85k | Оркестрація мультиагентних swarm-ів |

## Наглядність і вартість

| Репозиторій | ⭐ | Навіщо |
|---|---|---|
| [ccusage/ccusage](https://github.com/ccusage/ccusage) | 20k | Аналіз використання токенів і витрат з локальних логів |
| [disler/claude-code-hooks-multi-agent-observability](https://github.com/disler/claude-code-hooks-multi-agent-observability) | 1.6k | Real-time моніторинг агентів через hook-події |

## Інші awesome-списки

- [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code): 60k, головний каталог ресурсів
- [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills): 82k, каталог skills
- [rohitg00/awesome-claude-code-toolkit](https://github.com/rohitg00/awesome-claude-code-toolkit): агенти, skills, команди, плагіни
- [ccplugins/awesome-claude-code-plugins](https://github.com/ccplugins/awesome-claude-code-plugins): команди, субагенти, MCP, hooks

## Вибір моделі під задачу

Щоб не платити за оверкіл: Haiku для розвідки й механічної роботи, Sonnet для
основної розробки, Opus для архітектури, складного дебагу й security, Fable
лише коли Opus не вистачає. Планування сильною моделлю, виконання слабшою
(`opusplan`). Повна таблиця рішень і приклади налаштування субагентів:
[MODEL-SELECTION.md](MODEL-SELECTION.md). Готові субагенти з правильним `model:` лежать у [.claude/agents](.claude/agents).

## Рекомендований стартовий стек

**Для CTO** (стандарти команди, безпека, вартість):
1. Базовий `CLAUDE.md` за [claude-md-templates](https://github.com/abhishekray07/claude-md-templates) і конфіг [Trail of Bits](https://github.com/trailofbits/claude-code-config)
2. Процес: [spec-kit](https://github.com/github/spec-kit) + [superpowers](https://github.com/obra/superpowers)
3. Гейти якості: [claude-code-action](https://github.com/anthropics/claude-code-action) + [security-review](https://github.com/anthropics/claude-code-security-review)
4. Контроль витрат: [ccusage](https://github.com/ccusage/ccusage) та [вибір моделі під задачу](MODEL-SELECTION.md)

**Для full-stack веб**:
1. [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) та [supabase/agent-skills](https://github.com/supabase/agent-skills)
2. MCP: [context7](https://github.com/upstash/context7), [playwright-mcp](https://github.com/microsoft/playwright-mcp), [github-mcp-server](https://github.com/github/github-mcp-server)
3. Субагенти з [VoltAgent](https://github.com/VoltAgent/awesome-claude-code-subagents) під ваш стек
4. Hooks для лінту/тестів: [hooks-mastery](https://github.com/disler/claude-code-hooks-mastery)

## Критерії відбору
- Активна підтримка (оновлення протягом ~6 місяців, крім стабільних довідників)
- Ліцензія не заборонна, репозиторій не архівний
- Практична користь для веб-розробки або керування інженерною командою

Перед встановленням будь-якого skill, hook чи MCP перегляньте його код: вони
виконуються з вашими правами.

## Внесок
Див. [CONTRIBUTING.md](CONTRIBUTING.md).
