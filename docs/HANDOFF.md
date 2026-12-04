# Handoff primer

This file is for a new coding session (e.g. Claude Code) taking over Kanban Vitro (formerly kanban-evo). Read it together with `AGENTS.md` (rules and invariants) and `docs/ARCHITECTURE.md` (code map).

## What this is

- A personal fork of the Obsidian Kanban plugin, maintained by Patrick (GitHub `pad-mac`). Since 6.18.0 it is **Kanban Vitro**: plugin id `kanban-vitro`, author `pad-mac`. Until 6.17.0 the id was `kanban-evo` and the name "Kanban". The repo is still `pad-mac/Kanban-Evo` (not renamed, so BRAT keeps working).
- It started as ChatGPT work: it merged community PRs (card save on lost focus, cross-board transfer, undo/redo) and added swimlanes, a metadata header, Relay collaboration fixes and lane-header styling. In October 2026 the source was exported to this repo, and development continued with Claude.
- It is one of several "evo" plugins meant to work together. The most important sibling is **ZotFlow Evo**: `pad-mac/zotflow-evo`, with our work on the `dev` branch (`master` is still upstream). Its reader fork is `pad-mac/obsidian-zotero-reader-evo`.
- Patrick installs every release through BRAT, using the public repo `pad-mac/Kanban-Evo`. He tests in his own vault and reports back.

## Code facts

- `src/main.js` is the plugin itself: a large, readable, minified-style bundle that is edited directly. Variable names are short (`Nk`, `wf`, `Xx`, …), so find things by unique strings with grep, not by name.
- Fork additions use `Kb*` names. The ZotFlow integration uses `KbZf*` names and sits in one block just before `function KbDropCardIntoMarkdown`.
- There are no dependencies and no bundler. `npm run check` is a syntax check, and `npm run build` copies `main.js`, `manifest.json` and `styles.css` to `dist/`. `dist/` is gitignored.
- There is no test suite in the repo. Changes have been tested with throwaway Node scripts: `fake-indexeddb` plus `dexie@4` for ZotFlow's database, and the whole bundle loaded inside `jsdom` with stubbed `obsidian`, `@codemirror/*` and `electron` modules. Rebuild those if needed. They are a way to test, not a replacement for testing in Obsidian.

## Releasing

1. Bump `version` in **both** `manifest.json` and `package.json`.
2. Run `npm run check && npm run build`, then commit and push to `main`.
3. Start `.github/workflows/release.yml`:
   - Push a tag equal to the version (no `v`, e.g. `6.15.1`).
   - Or, where tag pushes are blocked (as they were in cloud sessions): `gh workflow run release.yml -R pad-mac/kanban-evo --ref main -f tag=6.15.1`.
4. The workflow fails if the tag and the manifest version differ. It attaches `main.js`, `manifest.json` and `styles.css` to the release, which is the layout BRAT expects.
5. Verify by downloading `https://github.com/pad-mac/Kanban-Evo/releases/download/<tag>/main.js` and comparing its checksum with `dist/main.js`.

Commit author: `pad-mac`.

## Current state (as of 6.18.0, 2026-12-04)

6.16.0, 6.17.0 and 6.18.0 are released. Patrick has looked at 6.17.0 in Obsidian (his feedback led to 6.18.0); 6.18.0 is **not yet confirmed**.

6.18.0:
- Renamed to Kanban Vitro (id `kanban-vitro`). Through BRAT it installs as a new plugin folder; on first start it copies Kanban Evo's settings and turns Kanban Evo off.
- Double-click card pane: 450px wide, reuses its unpinned card tab.
- Priority flag: Vitro Tasks' pennant, fixed 14px (the lucide flag stretched the buttons).
- Button highlights inset exactly 4px with radius 4px (they were 5–6px with radius 4px, not concentric).
- Swimlane bars lost their halo (it showed as a raised grey fade on every bar); the fade now exists only over collapsed columns.
- Snippet rules that 6.17.0 had left out were added (lane button margins, metadata brightness, inline-metadata order); lane titles are forced to weight 370.

6.17.0:
- Patrick's `kanban.css` and `kanban-buttons.css` snippets are built in (filtered: commented and superseded parts left out). He should turn those snippets off.
- Redesigned button row: 18px buttons inset 4px into the card corners, priority as coloured flags everywhere, chevron under the flag on the first line, per-board "Show button row".
- The full editor is now a workspace tab (card menu → tab next to the board; double-click on the button row's empty space → pane to the right). The modal is gone.
- ZotFlow collection picker is a fuzzy search field.
- Fixes: click-outside-to-create-card and picker dropdowns in popout windows.
- Multi-select with Ctrl/Cmd-click; dragging a selected card moves the group.
- Mobile: search button on phones (inline search bar), pickers only while editing, long press opens the card menu, long press and move drags.

## Ask Patrick to test in Obsidian

- After the BRAT update: Kanban Vitro enabled, Kanban Evo off, settings kept, open boards still boards.
- Lane titles normal weight; swimlane bars without the grey fade; collapsed column titles still fade behind the bars.
- Flags small and crisp in cards, dropdowns and menus; button highlights sitting evenly in the corners.
- Double-click two different cards: the second replaces the first in the same 450px pane; pin it and double-click again (new tab in that pane); move it to a window and double-click again (new pane).
- From 6.17.0, still open: card tab typing/undo, popout click-outside, multi-select drags, phone long press.

## Known limits (not fixed)

- If two devices or Relay collaborators have the same board open, both can import the same new item before they see each other's change, which gives a duplicate card.
- Undoing an import also undoes its "already imported" record, so the next trigger adds those cards again.
- Two internal names still say `obsidian-kanban`: the storage key for card folds and the name the plugin registers with Relay. They were left on purpose, because changing them resets folds and could break Relay syncing.

## Offered but not done

- Rename the GitHub repo to match (GitHub redirects the old URL, but BRAT's entry would then point at a redirect).

## Working with Patrick

- Be direct and precise. Keep answers short. Don't hedge. He pushes back on vague claims.
- Verify against the actual code or branch before stating how something works. A past mistake was reading zotflow-evo's `master` instead of `dev`.
- He is new to git. Handle the git work (merging, releases) yourself and explain the result in plain words.
- For UI, aim for a middle ground between snappy, minimal and smooth. For example, hover-hide features should still have a short fade.
- Never be destructive with his data. Treat ZotFlow's database and his vault's notes as read-only unless he explicitly says otherwise.
- **"Build" means build and release.** When he says build, implement, bump the version, merge to `main`, run the release workflow, and verify the asset. Never build or release before he says build.
- When a release is out, tell him the version and what to test.
