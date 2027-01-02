# TW-PKM

**English** · [Français](README.fr.md)

![Status](https://img.shields.io/badge/status-experimental-orange)

> [!WARNING]
> **Experimental — not ready for use.** PKM is still being designed: its fields, their values and the titles of its tiddlers can change from one version to the next, with no automatic migration. Do not use it yet in a wiki you rely on: try it in the [online demo](https://nikorion.github.io/TW-PKM/) or in a throwaway wiki.

Source of the [TiddlyWiki](https://tiddlywiki.com) plugin `$:/plugins/nikorion/pkm`, for a personal knowledge management (PKM) wiki: the fields a tiddler can carry, their controlled vocabularies, icons, labels and translations, a read API, and the controls that edit these fields in the tiddler editor and in the columns of [TW-Dynamic-Table](https://github.com/nikorion/TW-Dynamic-Table). Pure wikitext and CSS, no JavaScript, no core tiddler overridden. The repository also holds the integration wiki, which loads the plugin with its companion plugins on a few demo tiddlers.

This README is for whoever wants to change the plugin. What the fields mean for a wiki user, and how to use them in wikitext, is the plugin's own readme (`src/pkm/language/<lang>/readme.tid`). The [online demo](https://nikorion.github.io/TW-PKM/) is the integration wiki, with a Demo page.

## Getting started

Clone [tw-dev](https://github.com/nikorion/tw-dev) next to this repository: `pnpm dev` runs it, and it links by itself the nikorion plugins the wiki loads — from clones sitting next to this one (`../TW-Dynamic-Table`, `../TW-Math`…), so your edits to them are live, otherwise from a read-only copy it fetches from GitHub. No symlink, no `TIDDLYWIKI_PLUGIN_PATH`, no admin rights. `pnpm build` alone still needs `TIDDLYWIKI_PLUGIN_PATH`: point it to `../tw-dev/.state/TW-PKM/plugins`, created by `pnpm dev`.

```sh
pnpm install
pnpm dev     # integration wiki (wiki/) + hot reload; the URL (random free port) is printed on start
pnpm build   # dist/TW-PKM-Plugin.json + docs/ (demo wiki, published by CI)
```

The dev wiki takes the Folio theme from the local sources of [TW-Themes](https://github.com/nikorion/TW-Themes). The demo does not hold it, nor nikorion Layout: it loads the published ones when it opens (`demo/online-theme.tid`), and opens with Vanilla if it cannot.

`pnpm dev` watches the sources of every plugin the wiki loads, PKM and its companions, as well as `wiki/tiddlers`: an edit to any of them is pushed straight into the browser tab already open, and a `plugin.info` or JavaScript module change restarts the server. **Do not reload the tab to see a change**: the page would come back as the server loaded it at boot, losing what was pushed since. Stop with Ctrl+C twice.

To load the plugin in another Node.js wiki, symlink `src/pkm` as `$TIDDLYWIKI_PLUGIN_PATH/nikorion/pkm` and list `"nikorion/pkm"` in that wiki's `tiddlywiki.info`. Requires TiddlyWiki ≥ 5.3.0.

## Source layout

The plugin has two parts, each in its own folder under `src/pkm/`. `schema/` defines the fields and exposes them through the read API; `fields/` draws and edits them, in the tiddler editor and in table cells. The dependency goes one way only: `fields/` calls the API, never the definitions, and `schema/` knows nothing of `fields/`.

**The schema (`schema/`)**

| Path (under `src/pkm/schema/`) | Role |
|---|---|
| `fields/<field>.tid` | one definition per field, tagged `$:/tags/nikorion/pkm/Field`: `kind`, and for a vocabulary `list`, `groups`/`group-<slug>`, `blank-value`, `tone-<tone>`; `applies-filter` when the field does not apply to every tiddler; `deadline: yes` for a date to be met |
| `tags/Field.tid` | the tag, whose `list` gives the canonical order of the fields |
| `icons.multids` | one emoji per `<field>/<value>` |
| `colours/<field>.tid` | fallback pill colour of a `list` field (`$:/config/nikorion/pkm/<field>/Colour`; text: light palette, `dark` field: dark palette) |
| `api.tid` | the read API: `pkm-all-fields`, `pkm-field-*`, `pkm-applies-to`, `pkm-is-stale`, `pkm-actual-value`, `pkm-vocab-*` (`pkm-vocab-tooltip` included), `pkm-tones` functions, `pkm-vocab-item` and `pkm-pill` procedures |

**The editor and the tables (`fields/`)**

This part is in three layers. `controls/` draws and writes a field's value; `editor/` and `dyntable/` place those controls, each in its own dress. `editor/` and `dyntable/` call `controls/`, never each other, and `controls/` calls neither — only the schema API.

| Path (under `src/pkm/fields/`) | Role |
|---|---|
| `controls/<kind>.tid` | one bare control per kind — `nk-vocab-select` / `nk-vocab-radios` (`vocab`), `nk-vocab-checkboxes` (`vocab-list`), `nk-value-input` (`value`), `nk-list-input` (`list`), `nk-date-input` (`date`) — writing the field of `currentTiddler`; no label, no delete button |
| `controls/common.tid` | what the controls share: the plugin's strings (`nk-field-text`, `nk-placeholder`), the actions run when a field changes (clear an empty value, `icon` following the role), why a field is flagged (`nk-stale-hint`) |
| `controls/search-filters.tid` | completion filters of the free fields (`value-search-filter`, `list-search-filter`) |
| `controls/styles.tid` | the controls' own styles |
| `editor/fields.tid` | `nk-field`: places a field's control in the editor according to its `kind`, with a label, a delete button and a red frame; row contents (`nk-row-fields`) |
| `editor/EditTemplate/discipline-fields.tid` | row above the tags (`list-before` the core tags) |
| `editor/EditTemplate/extra-fields.tid` | row below the tags (`list-after` the core tags), then the free fields no row names |
| `editor/EditTemplate/vocab-fields.tid` | row below the type, then the vocabulary fields no row names |
| `editor/styles.tid` | layout inside each row |
| `rows.multids` | which fields each row shows, in order (`$:/config/nikorion/pkm/row/<row>`) |
| `controls.multids` | vocabulary fields drawn as radio buttons instead of a dropdown in the editor (`…/control/<field>: radio`) |
| `dyntable/body/<kind>.tid` | Dynamic Table cell templates, one per kind (`vocab`, `vocab-list`, `value`, `list`, `date`), picked by their `nk-dyntable-column-filter` |
| `dyntable/procedures.tid` | what those templates call (`nk-pkm-*`: the value in view mode, the bare control in edit mode), imported into every table (`$:/tags/nk-dyntable/Procedure`) |
| `dyntable/column-label.tid`, `dyntable/row-tones.tid` | a field's label as column header; a record's tones (`pkm-tones`) as row classes `nk-dyntable-row-<tone>` |
| `dyntable/styles.tid` | the table cells' own styles |

**Shared files (root of `src/pkm/`)**

| Path (under `src/pkm/`) | Role |
|---|---|
| `plugin.info` | the plugin's identity; `dependents` lists Dynamic Table, so a plugin library installs it along with PKM |
| `readme.tid`, `history.tid`, `licence.tid` | language selectors, the text being in `language/<lang>/` |
| `reference.tid`, `reference/*.tid` | the *Fields* tab, generated from the definitions (the field table is also transcluded by the readme) |
| `readme/controls.tid` | the readme's table of controls, generated |
| `settings.tid` | the settings tab (nothing to set yet) |
| `default-config.multids` | hides the fields from the core field list |
| `language/lingo.tid` | `pkm-lingo` (renders wikitext) and `pkm-lingo-text` (raw string, for attributes): the plugin's own strings in the wiki's language, falling back to en-GB |
| `language/<lang>/fields.multids` | `Field/<field>/Label`, `…/Description`, optional `…/Applies` |
| `language/<lang>/vocab.multids` | `Vocab/<field>/<value>` labels, optional `…/Hint`, role `…/Plural`, group names `Vocab/<field>/Group/<slug>` (+ `…/Hint`) |
| `language/<lang>/editor.multids` | the editor's strings: generic (`Fields/<key>`) and per field when the wording needs it (`Fields/<field>/<key>`) |
| `language/<lang>/reference.multids`, `readme.multids`, `settings.multids` | the strings of the *Fields* tab, of the readme's tables and of the settings tab |

## How it works

**The schema**

- **Definitions are data, the API is the contract.** The editor, the tables and any wikitext never read `schema/fields/*` or the language strings directly; they call the `pkm-*` functions (through the `function` operator, which binds parameters: a custom function called as a direct operator does not, TW 5.4). Renaming a definition field or a language key is internal; renaming or changing an API function breaks every caller.
- **Only the slug is stored.** Icons and labels are resolved at render time, in the wiki's language, falling back to en-GB, then to the slug itself.
- **Blank value.** A vocabulary's `blank-value` stands for the empty field and is never stored; the controls show it while the field is empty and clear the field when it is chosen.
- **Applicability.** `applies-filter` (evaluated with `currentTiddler`) says where a field means something. The editor hides the field elsewhere — unless it holds a value, which it keeps showing, framed in red.
- **Deadlines.** A `date` field is a plain date unless its definition says `deadline: yes`: the tables then grey it once past. `due` is a deadline, `reviewed` is not.
- **Tones.** A vocabulary value may carry a tone (`tone-success: done` lists the values with the `success` tone). It says how a tiddler holding it reads — done, set aside — never how to draw it; `pkm-tones` gives a tiddler's tones, from the vocabulary fields that apply to it only. The tables map a tone to a row class `nk-dyntable-row-<tone>`. Tones in use: `success`, `danger`.
- **Unresolved functions fail silently.** Code calling the API must check that the schema defines a field (`[[$:/plugins/nikorion/pkm/schema/fields/<field>]get[kind]]`) before calling any `pkm-*` function on it: an undefined function called through `function` returns every tiddler of the wiki.

**The editor and the tables**

- **The schema decides, the editor draws.** Nothing in `fields/` knows a field by name: `nk-field` reads the field's `kind` (`vocab`, `vocab-list`, `value`, `list`, `date`), its label, description, vocabulary and `applies-filter` through the API, and draws the matching control. A field added to the schema gets a control with no change in `fields/`.
- **No core override.** Each row is a section tagged `$:/tags/EditTemplate`, placed only by its `list-before`/`list-after`. The stylesheet lays out what is inside a row, never pairs rows with the core ones: rows stay independent, so growing the tags box pushes the next row down and moves nothing sideways. A copied core tiddler would freeze its old version on a TiddlyWiki upgrade and collide with any other plugin touching the same row.
- **The theme draws the controls.** They carry the classes of the core's own editor (`tc-type-selector`, `tc-edit-add-tag-ui`, `tc-edit-texteditor`…), so a theme that styles that editor styles them too, and Vanilla does otherwise. The stylesheets here set layout only, never the border, padding or radius of an input. A colour is a key of the palette; one meant for the nikorion palettes falls back to a standard key (`var(--tpc-nk-danger-line, <<colour alert-highlight>>)`).
- **No `tag-picker`.** The free fields drive the core `keyboard-driven-input` macro directly: `tag-picker` hardcodes the tags placeholder and shares the form's single tag input, so the save shortcut would add a half-typed value as a *tag*.
- **Tables through Dynamic Table's extension points.** Dynamic Table knows nothing of the schema: the `dyntable/` tiddlers plug into it by its tags (cell templates, column labels, row classes, procedures), so they stay inert when it is absent, and it stays usable without PKM. They rely on the names it hands a template — its README, § Extending from another plugin, is that contract.

## Extending

- **A vocabulary value**: its slug in the `list` of `schema/fields/<field>.tid` (for `role`, also in a `group-<slug>`, or it is offered before the first group), its icon in `schema/icons.multids`, its label (and optional hint) in each `language/<lang>/vocab.multids`. A new role also needs its `…/Plural` in each language. Without a label a value shows its slug; without an icon, no icon.
- **A field**: a `schema/fields/<field>.tid` definition (tagged, with its `kind`), its place in the `list` of `schema/tags/Field.tid`, its label and description in each `language/<lang>/fields.multids` (and `…/Applies` with an `applies-filter`), its values as above for a vocabulary, a `schema/colours/<field>.tid` for a list. The editor and the tables pick it up with no change: it lands at the end of the type row (vocabulary) or of the row under the tags (free) until `fields/rows.multids` places it. Give it a line in `default-config.multids` so the core field list does not show it twice, and, if the generic editor strings read badly for it, its own `Fields/<field>/…` strings.
- **A tone**: list its values in a `tone-<tone>` field of the definition. It reaches a table row as `nk-dyntable-row-<tone>`; style that class if Dynamic Table does not (it styles `success` and `danger`).
- **A new `kind`** changes the contract: it needs a control in `fields/controls/<kind>.tid`, a branch placing it in `nk-field-control` (`fields/editor/fields.tid`), its line in `language/<lang>/readme.multids` (`Readme/Control/<kind>`), and a table cell template `fields/dyntable/body/<kind>.tid` (until then Dynamic Table shows the raw value).

## The integration wiki

`wiki/` loads PKM with every companion plugin — standalone plugins meant for the same digital garden, which PKM does not require: [TW-Dynamic-Table](https://github.com/nikorion/TW-Dynamic-Table) (editable tables that know nothing of the schema, which PKM teaches through the table's extension points), TW-Components, TW-Math, TW-Chart, TW-Hover-Tilt and nikorion Layout. nikorion Layout comes from [TW-Themes](https://github.com/nikorion/TW-Themes), as do the Folio theme of the wiki, its palettes and its fonts. [Detect Language](https://github.com/nikorion/tw-dev/tree/main/src/detect-language) opens it in the browser's language (en-GB, fr-FR); the Dev Lingo plugin of [tw-dev](https://github.com/nikorion/tw-dev) translates the wiki's own content.

| Path | Role |
|---|---|
| `wiki/tiddlywiki.info` | the plugins, the languages, the `plugin-json` and `demo` builds |
| `wiki/tiddlers/About.tid` | opened first: what this wiki is (a digital garden grown out of a PKM practice) |
| `wiki/tiddlers/Demo.tid` | the entry page: the demo tiddlers in a table, and what to try |
| `wiki/tiddlers/demo/` | demo tiddlers (tag `PKM Demo`), one per kind of role |
| `wiki/tiddlers/language/<lang>/*.multids` | the strings of About and Demo, one file each, through `dev-lingo` (Dev Lingo plugin, in tw-dev) |
| `wiki/tiddlers/system/` | dev config: `$:/config/SyncFilter` (keeps pushed plugin tiddlers out of the disk), file paths, theme and dyntable settings (the HMR client is loaded by `tw-dev` for the session, never stored here) |
| `demo/online-theme.tid` | added to the demo build only: loads the theme published by TW-Themes |

To add a companion plugin, add its `"nikorion/<name>"` to `wiki/tiddlywiki.info`. Nothing else: the dev server watches the sources of every plugin listed there, and `$:/config/SyncFilter` already excludes every `$:/plugins/nikorion/` tiddler.

## On a TiddlyWiki upgrade

`pkm-pill` copies the core's `tag-body-inner` (colour and icon cascades, `contrastcolour`), a procedure local to `$:/core/ui/EditTemplate/tags` and so unreachable from outside: diff it against the new core and resync.

## Installation

**Live demo**: [the TW-PKM demo wiki](https://nikorion.github.io/TW-PKM/) — try the plugin before installing it.

**From the nikorion plugin library** (TiddlyWiki then offers each new version as an update, and installs Dynamic Table along with PKM):

1. On [nikorion.github.io/TW-Plugin-Library](https://nikorion.github.io/TW-Plugin-Library/), drag the **nikorion plugin library** button onto your wiki (once per wiki).
2. Open *Control Panel → Plugins → Get more plugins → Open plugin library*, choose the nikorion tab and install **PKM**.

**By hand**: download [`TW-PKM-Plugin.json`](https://nikorion.github.io/TW-PKM/TW-PKM-Plugin.json) and drag it onto your wiki; add [Dynamic Table](https://github.com/nikorion/TW-Dynamic-Table) the same way for the table columns.

**From PKM Schema and PKM Fields** (before 0.7.0): uninstall both, install PKM, then rename the settings tiddlers you created (`$:/config/nikorion/pkm-schema/…` and `$:/config/nikorion/pkm-fields/…` become `$:/config/nikorion/pkm/…`) and point any `icon` field set to `$:/plugins/nikorion/pkm-schema/icons/…` to `$:/plugins/nikorion/pkm/schema/icons/…`.

Requires TiddlyWiki ≥ 5.3.0.

## License

MIT — see `LICENSE`.
