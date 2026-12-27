# HTML Image Studio

[![Listed on Claude Code Marketplace](https://www.claudemarketplace.net/badge/listed.svg)](https://www.claudemarketplace.net/skills/html-image-studio)

Скилл для агента: делает растровые картинки **кодом**. Рисуй HTML-страницу
(Canvas или SVG), рендерь её в PNG headless-браузером, посмотри результат,
поправь код, повтори. Точная графика, повторяемый результат, без генеративной
модели.

🇬🇧 English — [README.md](README.md).

## Для чего

- фон, баннер, постер, обложка, превью, плашка.
- обои и темы загрузчика (GRUB), где край должен совпасть с цветом заливки.
- диаграмма-картинка, сетка пиксель-в-пиксель, всё с точным текстом и геометрией.
- точный слой текста и рамок поверх сгенерированной картинки.

Не для фотореализма по описанию — там нужен генератор картинок.

## Установка

Через CLI скиллов (работает для OpenCode, Claude Code, Codex, Cursor и других):

```bash
npx skills add berrycow2/html-image-studio
```

Как маркетплейс плагинов Claude Code:

```text
/plugin marketplace add berrycow2/html-image-studio
/plugin install html-image-studio@html-image-studio
```

Или скопируй папку со скиллом в каталог скиллов своего агента, например
`~/.config/opencode/skills/html-image-studio`.

## Что нужно

- **Headless-браузер.** Либо системный Chromium/Chrome, либо Firefox от
  Playwright: `npx playwright install firefox` (можно и Chromium:
  `npx playwright install chromium`).
- **Оболочка** (скрипт написан на `bash`).
- *Необязательно:* ImageMagick `identify` — скрипт покажет размер PNG, если он есть.
- *Необязательно:* шрифт Noto Color Emoji, если рисуешь эмодзи. Без него
  headless-рендер даёт пустые квадраты.

## Как пользоваться

Скилл лежит в `plugins/html-image-studio/skills/html-image-studio/`.

```bash
plugins/html-image-studio/skills/html-image-studio/scripts/html2png.sh картинка.html выход.png 1920 1080
```

Скрипт сам ищет браузер: Chromium Playwright, затем системный Chromium, затем
Firefox Playwright. Ручные команды одной строкой и правила рисования — в
`SKILL.md` и `SKILL.ru.md` этого каталога.

**Главный шаг:** после каждого рендера открой PNG инструментом чтения картинок и
оцени композицию, пустоты, читаемость текста, края. Не доверяй коду вслепую —
именно этот визуальный цикл и даёт верный результат.

## Примеры

- `plugins/html-image-studio/skills/html-image-studio/examples/poster-demo.html`
  → `.../poster-demo.png` (постер 1200×675).
- `plugins/html-image-studio/skills/html-image-studio/examples/grub-starfield-bg.html`
  — звёздный фон для загрузчика.

Оба — простой HTML с Canvas. Открой, прочитай код, отрендери своё.

## Файлы

```
.claude-plugin/marketplace.json   # маркетплейс плагинов Claude Code
plugins/html-image-studio/        # плагин
  .claude-plugin/plugin.json      # манифест плагина
  skills/html-image-studio/
    SKILL.md                      # инструкция для агента (английская, основная)
    SKILL.ru.md                   # то же на русском
    scripts/html2png.sh           # HTML -> PNG через headless-браузер
    examples/                     # два готовых примера
```

## Лицензия

MIT — см. [LICENSE](LICENSE).
