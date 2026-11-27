# v2s-create-proposal

Навык для ИИ-агентов: генерация коммерческого предложения (КП) V2S в фирменном HTML-дизайне (стиль аудита: hazard-полосы, Unbounded / Golos Text / JetBrains Mono, тёмные/светлые секции) + PDF.

## Установка для агентов

Навык = папка `create-proposal/` с файлом `SKILL.md` внутри. Скопируйте её в каталог навыков вашего агента:

| Агент | Каталог навыков | Команда |
|-------|-----------------|---------|
| OpenCode | `~/.config/opencode/skill/` | `git clone git@github.com:A-ST-RA/v2s-create-proposal.git ~/.config/opencode/skill/create-proposal` |
| Claude Code | `~/.claude/skills/` | `git clone git@github.com:A-ST-RA/v2s-create-proposal.git ~/.claude/skills/create-proposal` |
| Claude Code (проект) | `<проект>/.claude/skills/` | клонируйте туда же внутри проекта — навык будет доступен только в нём |
| Cursor | нет каталога навыков | клонируйте куда угодно и добавьте `SKILL.md` как правило: скопируйте содержимое в `.cursor/rules/create-proposal.mdc` |
| Codex CLI | `~/.codex/skills/` (если поддерживается вашей версией) | `git clone ... ~/.codex/skills/create-proposal` |
| Другой агент | любой каталог с правилами | скопируйте содержимое `SKILL.md` в системные правила/инструкции агента |

После установки перезапустите агента или откройте новую сессию, чтобы он подхватил навык.

### Для агентов без поддержки навыков

Просто вставьте содержимое `SKILL.md` в системный промпт / `AGENTS.md` / правила проекта и добавьте фразу-триггер: «когда пользователь просит коммерческое предложение — следуй этой инструкции».

## Использование

Вызов — фразами:

- «сделай коммерческое предложение»
- «создай предложение для клиента X»
- «нужно КП» / «create proposal»

Агент соберёт вводные (клиент, этапы, цены, гарантии, пакеты, 152-ФЗ, прототип, дата действия), сгенерирует автономный HTML-файл в фирменном дизайне и соберёт PDF.

## Что внутри

- `SKILL.md` — инструкция для агента: вводные, структура из 12 секций, анти-ИИ правила (без длинных тире, прямые кавычки), дизайн-спека, сборка PDF через playwright
- `template.html` — эталонный шаблон КП: дизайн + структура, каждая секция = отдельная страница A4 при печати, тёмные секции заливают страницу целиком
- `README.md` — эта инструкция

## Зависимости для PDF

```bash
# node + playwright + chromium (один раз)
cd ~/projects/md-to-pdf   # любой каталог с node_modules/playwright
npx playwright install chromium

# сборка PDF из HTML
node -e "import('playwright').then(async({chromium})=>{const b=await chromium.launch();const p=await b.newPage();await p.goto('file://'+process.argv[1],{waitUntil:'networkidle'});await p.pdf({path:process.argv[2],format:'A4',printBackground:true,margin:{top:0,bottom:0,left:0,right:0}});await b.close();console.log('done')})" "$(pwd)/Коммерческое_предложение.html" "$(pwd)/Коммерческое_предложение.pdf"
```

## Деплой ссылки клиенту (опционально)

См. навык `v2s-server`: rsync HTML в `~/kp/` на root@92.255.109.112, systemd-сервис на порту 8138, ссылка вида http://92.255.109.112:8138/.

## Эталон

`template.html` в этом репозитории — актуальный пример готового КП (проект «РусАгро Детали»).
