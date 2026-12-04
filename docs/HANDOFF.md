# Handoff primer

This file is for a new coding session (e.g. Claude Code) taking over kanban-evo. Read it together with `AGENTS.md` (rules and invariants) and `docs/ARCHITECTURE.md` (code map).

## What this is

- A personal fork of the Obsidian Kanban plugin, maintained by Patrick (GitHub `pad-mac`). Its plugin id is `kanban-evo`; the display name is still "Kanban".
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

## Current state (as of 6.15.0, 2026-10-18)

The latest release is 6.15.0. **Patrick has not yet confirmed that it works in Obsidian.** Ask him before building on it.

6.15.0 added:
- **Per-board ZotFlow collection inbox.** It is set up in board settings under "ZotFlow collection" (see `AGENTS.md`, "ZotFlow collection inbox", for the settings keys and triggers). Patrick's decisions:
  - Sub-collections are included.
  - A deleted or archived card never comes back.
  - Cards stay when their item leaves the collection.
  - Cards link to the source note (`[[@citekey]]`), not to the attachment. In ZotFlow Evo, clicking such a link opens the item's attachment.
- **Drops from ZotFlow's library browser.** Items dragged onto a list become source-note link cards; before, only the title was inserted. The drag uses the MIME type `application/zotflow-source-links`. An item without a source note gets an `obsidian://zotflow?type=open-note…` link instead.
- **Two fixes:**
  - External drops onto swimlane boards now get a swimlane.
  - The board settings dialog now applies to the current board state, not a stale copy.

## Ask Patrick to test in Obsidian

- The collection dropdown lists his collections.
- A new Zotero item lands in the inbox shortly after ZotFlow syncs.
- Drops work onto a plain list and onto a swimlane cell.
- A deleted imported card stays gone.

## Known limits (not fixed)

- If two devices or Relay collaborators have the same board open, both can import the same new item before they see each other's change, which gives a duplicate card.
- Undoing an import also undoes its "already imported" record, so the next trigger adds those cards again.
- Two internal names still say `obsidian-kanban`: the storage key for card folds and the name the plugin registers with Relay. They were left on purpose, because changing them resets folds and could break Relay syncing.

## Offered but not done

- Rename the display name to "Kanban Evo" and set Patrick as author.

## Working with Patrick

- Be direct and precise. Keep answers short. Don't hedge. He pushes back on vague claims.
- Verify against the actual code or branch before stating how something works. A past mistake was reading zotflow-evo's `master` instead of `dev`.
- He is new to git. Handle the git work (merging, releases) yourself and explain the result in plain words.
- For UI, aim for a middle ground between snappy, minimal and smooth. For example, hover-hide features should still have a short fade.
- Never be destructive with his data. Treat ZotFlow's database and his vault's notes as read-only unless he explicitly says otherwise.
- When a release is out, tell him the version and what to test.
