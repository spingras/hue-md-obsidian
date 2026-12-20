# Hue MD for Obsidian (`hue-md`)

Renders [Hue Markdown](https://spingras.github.io/hue-md/) in Obsidian's **Reading view**: color spans, diff spans, key caps, progress bars, multi-state tasks, boxes (also side by side and nested) and ` ```hue ` fences.

The plugin bundles the real Hue parser (in `hue/`, copied from the Hue MD repository), so a note looks the same as in VS Code, Joplin or the CLI. Colors follow Obsidian's light or dark theme.

How it works with Obsidian:

- **Boxes:** Obsidian renders the text inside a box, so wikilinks, embeds, tags and lists keep working there.
- **Tasks:** `- [ ]` and `- [x]` stay Obsidian's own checkboxes. Hue only draws `[-]`, `[!]` and `[?]`.
- **Key caps:** `[[Ctrl+C]]` becomes a key cap only when no note with that name exists. A note called `Esc` keeps `[[Esc]]` a link.
- **Live Preview and Source mode** show the raw Hue text. Switch to Reading view (`Ctrl+E` or `Cmd+E`) to see it rendered.
- **Commands:** `Hue MD: Insert ... box` wraps the selection in a box. `Hue MD: Insert side-by-side boxes` adds two boxes.

## Install

In Obsidian: **Settings → Community plugins → Browse**, search for **Hue MD** and select **Install**, then **Enable**.

By hand: download `main.js`, `manifest.json` and `styles.css` from the [latest release](https://github.com/spingras/hue-md-obsidian/releases/latest) into your vault's `.obsidian/plugins/hue-md/` folder, then enable **Hue MD** under **Settings → Community plugins**.

## Source, issues and changes

This repository is generated from [spingras/hue-md](https://github.com/spingras/hue-md) (`packages/obsidian-hue`) on every Hue MD release; this is version 0.2.10. Please open issues and pull requests there: changes made here are overwritten by the next release.

`npm install` and `npm run build` rebuild `main.js`, `manifest.json` and `styles.css` from `src/` and `hue/`.

## License

MIT, see [LICENSE](LICENSE).
