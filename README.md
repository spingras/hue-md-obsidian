# Hue MD for Obsidian (`hue-md`)

Renders [Hue Markdown](https://spingras.github.io/hue-md/) v0.2 in Obsidian's **Reading view**:

- colored spans: `{ok: passing}`, `{warn: 71%}`, `{!: blocked}`, `{bg-yellow: key phrase}`, `{#c0ffee: hex}`
- diff spans: `{+: added}`, `{-: removed}`
- key caps: `[[Ctrl+Shift+V]]`
- progress bars: `[========..] 80%`
- multi-state tasks: `- [-] in progress`, `- [!] blocked`, `- [?] question`
- drawn callout boxes (`+-- info Title` … `+--`), also side by side, and nested
- ` ```hue ` fences

The plugin bundles the real Hue parser (in `hue/`, copied from the Hue MD repository), so a note looks the same as in VS Code, Joplin or the CLI. Colors follow Obsidian's own light/dark theme (**Settings → Appearance → Base color scheme**), whatever the OS is set to.

How it fits into Obsidian:

- **Boxes** are drawn from the note source, and the text inside a box is rendered by Obsidian itself, so wikilinks, embeds, tags and lists keep working inside boxes.
- **`- [ ]` and `- [x]`** stay Obsidian's own clickable checkboxes. Hue only draws the states Obsidian has no checkbox for (`[-]`, `[!]`, `[?]`), the same choice as the Joplin plugin.
- **`[[Ctrl+C]]`** is a wikilink to Obsidian. If it has no alias, no note with that name exists and the text is a valid key cap, Hue draws a key cap. A note called `Esc` keeps `[[Esc]]` a link.
- **Live Preview and Source mode** still show the raw Hue text. Switch to Reading view (`Ctrl+E` / `Cmd+E`) to see it rendered.

Command palette (`Ctrl+P` / `Cmd+P`), in the editor:

- `Hue MD: Insert info box (+-- info)`, `success box (+-- ok)`, `note box (+-- note)`, `warning box (+-- warn)`, `danger box (+-- !)`: wraps the selection in a box
- `Hue MD: Insert side-by-side boxes (+-- ok / +-- warn)`

## Install

In Obsidian: **Settings → Community plugins → Browse**, search for **Hue MD** and select **Install**, then **Enable**.

By hand: download `main.js`, `manifest.json` and `styles.css` from the [latest release](https://github.com/spingras/hue-md-obsidian/releases/latest) into your vault's `.obsidian/plugins/hue-md/` folder, then enable **Hue MD** under **Settings → Community plugins**.

## Source, issues and changes

This repository is generated from [spingras/hue-md](https://github.com/spingras/hue-md) (`packages/obsidian-hue`) on every Hue MD release; this is version 0.2.6. Please open issues and pull requests there: changes made here are overwritten by the next release.

`npm install` and `npm run build` rebuild `main.js`, `manifest.json` and `styles.css` from `src/` and `hue/`.

## License

MIT, see [LICENSE](LICENSE).
