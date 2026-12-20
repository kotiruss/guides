# guides

Практические гайды, оформленные как **Agent Skills**: каждая тема — отдельная папка с файлом
`SKILL.md` (YAML-заголовок `name`/`description` + сама инструкция). Такой формат читают skills.sh,
Claude Code, Codex CLI и OpenCode.

## Что внутри

| Скилл | О чём |
| --- | --- |
| [`skills/tkinter-ctrl-shortcuts`](skills/tkinter-ctrl-shortcuts/SKILL.md) | Горячие клавиши Ctrl в Python/Tkinter: `Ctrl+C/V/X/A/Z/Y`, `Ctrl+N/F`, сохранение диалогов по `Ctrl+S`, русская и английская раскладка, единый обработчик без дублей привязок. |
| [`skills/tkinter-taskbar-restore`](skills/tkinter-taskbar-restore/SKILL.md) | Фикс бага Windows/Tkinter: окно не разворачивается при клике на иконку в панели задач после `iconic`/`withdrawn`, особенно при модальных `Toplevel`. Готовый `TaskbarFixMixin`. |
| [`skills/telegram-mtproto-proxy`](skills/telegram-mtproto-proxy/SKILL.md) | Подключение бота на Telethon к локальному MTProto-прокси TgWsProxy: конфиг, проверка живости, `ConnectionTcpMTProxyAbridged`, ретраи, перезапуск прокси. |
| [`skills/pi-openrouter-models`](skills/pi-openrouter-models/SKILL.md) | Структура `models.json` для pi-агента через OpenRouter: `providers.openrouter`, `modelOverrides`, `compat.openRouterRouting`, ловушка `maxTokens` против `max_completion_tokens`. |

## Как использовать

Скилл — это просто папка. Скопируйте нужную в каталог скиллов вашего агента:

```powershell
# OpenCode / Claude Code / Codex CLI
Copy-Item -Recurse skills/tkinter-ctrl-shortcuts "$HOME\.config\opencode\skills\"
```

Либо подключите весь репозиторий через [skills.sh](https://skills.sh):

```powershell
npx skills add kotiruss/guides
```

Агент читает `description` из заголовка и подгружает скилл, когда задача совпадает с описанием.

## Структура

```
guides/
├─ README.md
├─ LICENSE
└─ skills/
   └─ <имя-скилла>/
      └─ SKILL.md
```

Правила формата: имя папки = `name` в заголовке (строчные буквы, дефисы), `description` — одно-два
предложения о том, когда скилл применять.

## Происхождение

Репозиторий собран из отдельных гайдов, которые раньше лежали каждый в своём репозитории
(`guide-tkinter_shortcuts`, `A-Guide-to-Fixing-the-Taskbar-in-Python`, `MTProto-Proxy-Guide.md`,
`pi-openrouter-models`). Тексты перенесены без изменений, добавлены только заголовки скиллов.

## Лицензия

MIT, см. [LICENSE](LICENSE). Материалы предоставляются «как есть», без гарантий.
