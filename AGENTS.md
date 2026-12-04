# Agent instructions

## Canonical source

- `src/main.js` is the current executable source snapshot.
- `src/styles.css` is the current stylesheet source.
- Do not edit generated files in `dist/`; run `npm run build` instead.

## Non-negotiable behavioral invariants

1. **Never intercept Obsidian behavior globally when the behavior belongs to Kanban.** Keyboard handlers such as undo/redo must be scoped to the active Kanban view.
2. **Never write to a card by a stale positional path.** Persistent card editors must resolve the current canonical card by stable runtime identity before mutation. If identity cannot be resolved, refuse the write rather than risk changing a neighboring card.
3. **Managed metadata is not part of the editable Live Preview body.** Date, priority, configured category tags, story points, and assignment metadata are projected out of the editor and reconstructed when writing Markdown.
4. **Relay collaboration must not overwrite newer local editor content with stale echoes.** Preserve the existing echo/revision protections.
5. **Swimlane Markdown contract:** H2 (`##`) headings are columns; H3 (`###`) headings are swimlanes repeated under columns.
6. **Outside an active Kanban board, the plugin must have no behavioral effect on normal Markdown editing.**
7. **ZotFlow's database is read-only for this plugin.** `KbZf*` code opens the IndexedDB database `zotflow-dev` without a version, never creates it, closes every connection after reading and on `versionchange`, and never writes to it. Collection inboxes only add cards; they never remove or edit existing ones.
8. Prefer conservative changes. This snapshot grew through many incremental fixes; regression safety is more important than architectural elegance during feature work.

## Current metadata contract

Examples:

```markdown
- [ ] [start::2026-10-18] [due::2026-10-22] #P1 #Research [assignee::Jane Doe] Card title
```

The visible card editor should show only the human-facing card body. Managed metadata is represented through the card header controls.

Priorities:
- P1 = high
- P2 = medium
- P3 = blue (`#4e75ed`)

Assignment initials use the first letters of the first two words of the selected member name.

## Swimlanes

Canonical Markdown shape:

```markdown
## Todo

### Research
- [ ] A

### Admin
- [ ] B

## Doing

### Research
- [ ] C

### Admin
```

Swimlane operations must preserve card identity, live editors, global undo/redo, and Relay state.

## ZotFlow collection inbox

Board settings keys: `zotflow-collection` (`libraryID:collectionKey`), `zotflow-inbox` (list title, default `Inbox`), `zotflow-imported` (item keys already imported; a deleted card's item is not re-added). Sub-collections are included. Triggers: board open or setting change, the workspace event `zotflow-evo:collections-changed` from ZotFlow Evo, and the metadata of a source note appearing (`zotero-key` / `library-id` frontmatter) for an item that had none yet. Cards are `- [ ] [[source note]]` links in the vault's link format; on swimlane boards they go to the first swimlane.

## Card display (6.16)

- **Linked page metadata as card header:** board setting `metadata-header-style` (default off). Metadata renders inside the card title above the editor: first field large and bold, second large, the rest small. Frontmatter values containing `[[links]]`, `[md](links)` or URLs render as links even without "Field contains markdown".
- **Card collapse:** per device, in localStorage `kanban-evo-card-collapse-v1`, keyed by board path plus block id or a hash of the card body without managed metadata. Collapse is display-only; it never writes to the board file.
- **Card tab (full card editor):** view type `kanban-evo-card` (`KbCardView`, `KbFullEditor`). Opened via the view event `kbOpenFullEditor` (`{ id, mode: "tab" | "split" }`): the card menu opens a tab next to the board, a double-click on the empty part of the card's button row opens a pane to the right. The tab borrows the open board's state manager and writes only through the identity-resolved live path (`KbFindItemPathById` → `updateItemLive`); with the board closed it shows "Open board" and writes nothing. After a reload the card is found again by block id or exact text.
- **Button row:** board setting `show-card-header` (default on). Priority is shown as coloured flags (`KbFlag`). The ⋮ button is hidden; the card menu is right click on desktop and a long press on touch (hold and release = menu, hold and move = drag).
- **Multi-select:** Ctrl/Cmd-click toggles a card (`KbSel*`, kept on the state manager, runtime only). Dropping a selected card moves the whole selection next to it in board order in one state update (`KbMoveSelectedWith`); only same-board drops move the group.
- **Popout windows:** click-outside and picker dropdowns use the card's own window (`activeDocument`), not the main `document`.

## Verification after changes

At minimum:

```bash
npm run check
npm run build
```

Then test inside Obsidian:
- open/reopen a large board
- edit multiline/link-heavy cards
- undo/redo after blur, picker changes, and card moves
- drag within and across swimlanes, including drop-after-last
- Relay simultaneous editing if collaboration code changed
- ordinary Markdown `Ctrl/Cmd+Z` outside Kanban if keyboard code changed
- mobile focus and horizontal/vertical scrolling if layout/editor code changed
