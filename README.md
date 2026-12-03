# agents

Переиспользуемые правила, инструкции и шаблоны для AI-ассистированной разработки.
Единый источник требований к агентам для всех проектов.

## Структура

Имена должны совпадать с тем, что читает OpenCode:

- `AGENTS.md` - правила для агентов.
- `agents/` - агенты.
- `commands/` - команды.
- `skills/` - скилы (`SKILL.md` в своей папке или `*.md` в корне).
- `plugins/`- плагины.

Остальное (`templates/`, `rules/` и т.п.) OpenCode игнорирует, это свободное хранилище.

## OpenCode
```sh
git clone git@github.com:Kurajeff/agents.git ~/.config/opencode/kurajeff-agents \
  && ln -sfn ~/.config/opencode/kurajeff-agents/* ~/.config/opencode/
```

OpenCode читает из этой папки: 
- AGENTS.md;
- agents;
- commands;
- skills; 
- plugins.

Обновление: 
```sh
git -C ~/.config/opencode/kurajeff-agents pull
```

### Если папка лежит в другом месте

OpenCode читает глобальную конфигурацию из `~/.config/opencode`, поэтому папку
из другого расположения подключают симлинки:

```sh
cd ~/agents
ln -sfn "$PWD"/* ~/.config/opencode/
```

Обновление — `git pull`, симлинки пересоздавать не нужно.
