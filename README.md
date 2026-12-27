# HTML Image Studio

[![Listed on Claude Code Marketplace](https://www.claudemarketplace.net/badge/listed.svg)](https://www.claudemarketplace.net/skills/html-image-studio)

An [agent skill](https://agentskills.io) that makes raster images **by code**:
draw an HTML page (Canvas or SVG), render it to PNG with a headless browser,
look at the result, fix the code, repeat. Exact graphics, reproducible output,
no generative model.

🇷🇺 Русская версия — [README.ru.md](README.ru.md).

## What it is for

- backgrounds, banners, posters, covers, previews, badges;
- wallpapers and bootloader (GRUB) themes where an edge must match a fill color;
- diagram-images, pixel grids, anything with exact text and geometry;
- a precise text/frame layer on top of a generated image.

Not for photorealism from a description — use an image generation model there.

## Install

Via the skills CLI (works for OpenCode, Claude Code, Codex, Cursor and more):

```bash
npx skills add berrycow2/html-image-studio
```

As a Claude Code plugin marketplace:

```text
/plugin marketplace add berrycow2/html-image-studio
/plugin install html-image-studio@html-image-studio
```

Or copy the skill folder into your agent's skills directory, for example
`~/.config/opencode/skills/html-image-studio`.

## Requirements

- **A headless browser.** Either a system Chromium/Chrome, or the Playwright
  Firefox: `npx playwright install firefox` (Chromium also works:
  `npx playwright install chromium`).
- **A shell** (the bundled script is `bash`).
- *Optional:* ImageMagick `identify` — the script prints the PNG size when it is
  present.
- *Optional:* the Noto Color Emoji font, if you draw emoji. Without it a
  headless render shows empty boxes.

## Use

The bundled skill lives in `plugins/html-image-studio/skills/html-image-studio/`.

```bash
plugins/html-image-studio/skills/html-image-studio/scripts/html2png.sh picture.html output.png 1920 1080
```

The script auto-detects a browser: Playwright Chromium, then a system Chromium,
then Playwright Firefox. See the skill's `SKILL.md` for the manual one-line
commands and the drawing rules.

**The key step:** after every render, open the PNG with an image-reading tool and
judge composition, empty areas, text legibility and edges. Never trust the code
blindly — that visual loop is what makes the result right.

## Examples

- `plugins/html-image-studio/skills/html-image-studio/examples/poster-demo.html`
  → `.../poster-demo.png` (1200×675 poster).
- `plugins/html-image-studio/skills/html-image-studio/examples/grub-starfield-bg.html`
  — a starfield bootloader background.

Both are plain HTML with Canvas; open them, read the code, render your own.

## Files

```
.claude-plugin/marketplace.json   # Claude Code plugin marketplace
plugins/html-image-studio/        # the plugin
  .claude-plugin/plugin.json      # plugin manifest
  skills/html-image-studio/
    SKILL.md                      # instructions for the agent (English, canonical)
    SKILL.ru.md                   # same in Russian
    scripts/html2png.sh           # HTML -> PNG via headless browser
    examples/                     # two worked examples
```

## License

MIT — see [LICENSE](LICENSE).
