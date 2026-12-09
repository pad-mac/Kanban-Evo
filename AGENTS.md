# Agent instructions

The plugin is **Kanban Vitro** (id `kanban-vitro`, since 6.18.0; before that `kanban-evo`). The GitHub repo is still `pad-mac/Kanban-Evo`. On first start it reads Kanban Evo's `data.json` if its own is empty and turns the `kanban-evo` plugin off (`KbImportEvoSettings`, `KbRetireEvo`). The view type `kanban`, the frontmatter key `kanban-plugin` and the Relay name `obsidian-kanban` are unchanged.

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
- [ ] [start::2026-10-18] [due::2026-10-22] [deadline::2026-10-25] #P1 #Research [assignee::Jane Doe] Card title
```

The deadline (6.22) is managed metadata like the dates: projected out of the editor (`KbStripManagedCardText`), written back after `due` (`KbMergeManagedCardText`, `KbSetDeadlineText`); the other setters treat `[deadline::]` as part of the leading date tokens.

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

Standalone attachments (6.25; no parent item, not trashed) get a card at once, with the link ZotFlow Evo drops for them (`KbZfStandaloneFile`, `KbZfFileLink`, as ZotFlow's `dropLinkOf` / `attachmentKind`): a PDF, EPUB or snapshot `[title](obsidian://zotflow?type=open-attachment&libraryID=…&key=…)`, an image `![title](zotero://select/library/items/KEY)` (`groups/<id>` for a group library, read from the `libraries` store's `type`). Web links (`linked_url`) and other files are skipped. A card counts as on the board if it links to the item through such an address or an `open-note` link (`KbZfAddressKey`), so it is marked imported, not added twice. Drops from ZotFlow's library use an item's own `link` when the payload carries one.

ZotFlow title on cards (6.26.2, 6.27): when a card's linked note is a ZotFlow source note (`zotero-key` and `library-id` in its frontmatter, ZotFlow enabled; `KbZfCardItem`), the metadata header's title row (key or label `title`, else a key containing `title` but not `short`; `KbZfTitleKey`) gets class `kb-zf-title` and its own handlers in `LN`. It turns the accent colour (`--text-accent`) on hover, with a 0.12 s fade. A click opens the item in ZotFlow's reader: the attachment ZotFlow itself would open (PDF before EPUB before snapshot, linked URLs and trashed ones skipped; with several of the best kind a menu asks which; `KbZfReaderFiles`, read-only through the `[libraryID+parentItem+itemType+trashed]` index), through `obsidian://zotflow?type=open-attachment` (`window.open`, as card links do). A standalone attachment's note opens that attachment. A right click (desktop) opens a menu: Open in reader, Open in library (ZotFlow Evo's library tab, `zotflow-evo-library`, its `reveal(libraryID, null, key)`, the same as ZotFlow's own "Open in library"; an existing tab outside the sidebars is reused), Open annotation strip (`KbZfOpenStrip`: an open strip tab, `zotflow-evo-strip` or `zotflow-evo-strip-pane`, follows the item; with none, ZotFlow Evo's command `zotflow-evo:open-annotation-strip` opens one beside the board, which is made the active leaf first, and the new pane is sized to 300px with `KbSizeSplitPane`). "Show in Zotero" and "Open source note" were removed in 6.27. Modifier clicks and a press that moved more than 5px (a drag) go on to the card as before; the card's double-click (side pane) and right-click (card menu) handlers treat the title row as a control (`KbIsControl`, `KbContextMenu`). On phones the long press still opens the card menu. Other header rows and cards without a ZotFlow note are unchanged.

Reader button (6.27): ZotFlow cards (the same `KbZfCardItem` test, metadata header or not) get a third corner square, `item-open-reader` (`lucide-book-open`), left of the open-in-pane square, with the same size, radius, centring and hover-only visibility; the first-line reserve grows to three squares (`kb-has-open-reader`). A click opens the reader as the title click does.

Drops in card editors (6.27.1): the card tab and the board's card editors use Obsidian's and CodeMirror's own drop handling (drop caret, the `editor-drop` event ZotFlow Evo uses for reader annotations and library items). 6.27 had replaced it with a capture handler (`KbUseEditorDrop`); that swallowed `editor-drop`, so ZotFlow's reader drags fell back to their `text/plain` embed `![[note#^id]]`, and it was removed. Do not intercept drops in card editors. In the card tab the text reaches the bottom of the tab (`KbTabFill` / `KbUseTabFill`: a pixel `min-height` on `.cm-content` through `--kb-tab-fill`, the space left below the header, refreshed by a ResizeObserver on the tab and the header parts), because CodeMirror hears drops on `.cm-content` only; a drop or click below the last line lands on the end of the last line, as in a note. The tab's 48px bottom padding is now the text's bottom padding.

## Card display (6.16–6.26)

- **Linked page metadata as card header:** board setting `metadata-header-style` (default off). Metadata renders inside the card title above the editor: first field large and bold, second large, the rest small. Frontmatter values containing `[[links]]`, `[md](links)` or URLs render as links even without "Field contains markdown". Each metadata field has "Show as link" (6.27, `kbShowLink` in the field's data, default on; plugin tab and board settings): off shows only the link text, as plain text (`[[Note|Alias]]` → Alias, `[[Note#Part]]` → Note > Part, `[text](url)` → text, a linked file → its name; bare URLs are not linked, also with "Field contains markdown").
- **Card collapse:** a collapsed card shows its first line; with the metadata header it folds after the header (all header fields stay, the text below is hidden). A heading on the first line shows as plain bold text while folded (card size and colour, no `#` marks). A mouse click that starts editing a folded card keeps the folded look for `KbFoldHoldMs` (400 ms; class `kb-fold-hold` on the content wrapper), so a double-click opens the side pane without the card flashing open; typing or the end of editing ends the hold early. During the hold the metadata-header editor is clipped to zero height, not `display: none`, so it can take the focus. Since 6.26.1 the state is in the board file (see "Synced view state"): the card's block id in `kb-collapsed`; collapsing a card without a block id gives it one. The old per-device store (localStorage `kanban-evo-card-collapse-v1`, keyed by board path plus block id or a hash of the card body) is only read: when a board opens (`KbMigrateCollapse`, 1.5 s after load, once per board and device) its folds move into the file and its entries for that board are deleted. Collapse writes are saved but are not undo steps.
- **Card tab (full card editor):** view type `kanban-vitro-card` (`KbCardView`, `KbFullEditor`). Opened via the view event `kbOpenFullEditor` (`{ id, mode: "tab" | "split" }`): the card menu opens a tab next to the board; a double-click on a card that is not being edited, the card menu's "Open in side pane" and the corner button left of the chevron open a pane to the right, 450px wide (`KbSizeSplitPane` gives every child of the split an explicit dimension; on phones and tablets the pane is a tab). Later double-clicks reuse that pane's unpinned card tab (a pinned one gets a new tab beside it); if the pane is gone or the tab was moved elsewhere, a new pane is split off (`KbReuseSplitLeaf`, `KbSizeSplitPane`). The tab uses the board's state manager and writes only through the identity-resolved live path (`KbFindItemPathById` → `updateItemLive`); with the board closed it keeps working through a headless host (see "Card tabs without an open board"); "Open board" shows only if the file cannot be loaded as a board. After a reload or a reopened board the card is found again by block id, exact text, or a unique match on normalized text (`KbCardTextKey`: `<br>` as newlines, no trailing spaces, no block id); the text is saved to the layout when it changes. The view header is hidden on desktop.
- **Card geometry (6.19–6.20):** CSS variables on `.kanban-plugin__item` (`--kb-inset` 4px, `--kb-pad` 7px, `--kb-btn` 15px, `--kb-gap` 2px, `--kb-card-radius` 8px; the card's own `border-radius` uses `--kb-card-radius`). Text has 7px above and below, so a one-line card and a collapsed card are the same height and the text is centred. With the button row, the 15px buttons sit 4px from the top/left/right edge (radius 4px) and the same 21px is kept below the text.
- **Corner buttons (6.20):** open in pane + chevron are squares (`--kb-sq`), absolutely positioned in the top-right corner, 4px from the edges and 2px apart; they are not a column. Without the button row they are 28px (one-line card height minus 2 × 4px) with the card's radius (`--kb-card-radius`); with the row they are one text line (20px) high on the first text line, radius 6px (same shape). Only the first line is shortened: a `float: right` `::before` on `.cm-content` (`--kb-reserve`), or right padding on the first metadata header row; later lines run full width. Rule for all buttons: one that can be a square or a circle is a square or a circle; otherwise it is a bar. No button reserves a column that blocks card content.
- **Icon centring:** `Ut` icons are inline-block spans with `line-height: 1`, so the svg sits on a text baseline about 1px high. Every icon button that must look centred makes the span `display: flex` (centred, `line-height: 0`) and the svg `display: block`; check by measuring the svg box against the button box.
- **Clicks on a card that is not being edited:** a single click starts editing; a double-click opens the side pane (no word selection), also on the metadata header; a right click opens the card menu, not the editor's menu (`KbPointerDown` / `KbMouseDown` / `KbDblClick` / `KbContextMenu`, capture handlers on the content wrapper). The double-click is detected on `dblclick`, with the edit state taken at `pointerdown`: the drag hook (`Aa`) cancels `pointerdown` outside elements with `data-ignore-drag`, and a cancelled `pointerdown` suppresses `mousedown` in Chromium, so `mousedown` never arrives on the metadata header. Links keep their own right-click menu.
- **Card menu (6.26):** the first section is shared with the Gantt's menu (`KbCardMenuTop`): a row of four priority flags (P1, P2, P3, none; `KbMenuPriorityRow`), "Add/Change date range", "Remove date" (only with a range; "Remove time" after it on the board when the card also has an `@@{time}`), "Add/Change deadline", "Assign/Change member" (6.26.1; only when the board's Members list is not empty; submenu with the members, the current one checked, and "Unassign"; on phones the members are listed in place; `KbMenuMemberItems`, `KbSetAssigneeById`), "Move to list" (submenu; on phones the lists are added at the end of the menu, as before). Every write resolves the card by id (`KbSetPriorityById`, `KbOpenCardDateRange`, `KbRemoveDateRangeById`, `KbRemoveTimeById`, `KbOpenCardDeadline`, `KbMoveCardToLaneById` resolves inside the state update).
- **Tab icons (6.26):** the board tab, ribbon and "Open as kanban board" items use `lucide-square-kanban` (`yo`; lucide dropped its brand icons, so the old `lucide-trello` showed nothing). The card tab uses `kanban-vitro-card`: the same icon with the middle card filled; its stroke follows `--icon-stroke`, like Obsidian's own icons.
- **View header (6.26):** no "Board view" (table/list), "Open as markdown" or "Archive completed cards" buttons. Their settings, the commands `view-board` / `view-table` / `view-list` / `archive-completed-cards` and the pane-menu items are gone; "Open as markdown" stays in the tab's more-options menu. `getViewState` / `useViewState` return `board` for a stored `kanban-plugin: table` or `list`, so such boards render as boards; the frontmatter is not rewritten.
- **Settings (6.26):** one builder for the plugin tab and the board modal (`constructUI`), in sections: Cards, Button row, Dates, Inline dates (`@{…}` / `@@{…}` in card text), Lists, Board header buttons, Tags, Linked page metadata, Inline metadata, Archive, then ZotFlow collection (board only). The sections were rebuilt from the original setting pieces, reordered. Removed from the UI: date trigger, time trigger, list-view list width, the three header-button toggles. Their keys stay valid (`Xx`) and stored values still apply (the triggers still parse `@{…}` / `@@{…}`). "Story points trigger" is now "Story points prefix" (no typing trigger exists for it). The plugin tab's title is "Kanban Vitro".
- **Date row (6.22):** a card with a date range and/or a deadline shows them under the text (`KbDateRow`, tied to `show-card-date`): 15px bars, 4px from the bottom and side edges, radius 4px; start and end neutral without an icon, the deadline red with the target icon (`KbDeadlineIcon`, Vitro Tasks' target), solid red once passed on an unchecked card. Without the button row a one-line card grows by half its height (36.16 → 54.24px: 7.08px gap, 15px row, 4px inset); with the button row the date row sits in the 21px already kept below the text, so the card keeps its height. Clicking a date opens the picker (id-resolved). Since 6.26.1 the assigned member (`[assignee::]`) is a pill on the same row (`is-member`): after the range, at the left edge without one, before the deadline; a fine outline, no fill; a long name shrinks with an ellipsis so the deadline keeps its place. A click opens the member menu. The row is shown for a member alone too (dates still follow `show-card-date`; the member pill does not depend on the button row's Assign picker). The button row's date button shows only its icon now, next to a deadline button (`KbDeadlineBubble`).
- **Date format on cards (6.23):** board setting `card-date-format`: `display` (default, the board's date display format), `german` (15.01.2027) or `day-month` (15 Jan 2027, English month names). The year is left out in the current year (`15.01.`, `15 Jan`). Used by the date row and the card tab's date button (`KbFmtCardMoment`).
- **Long cards (6.23):** cards are cut off at `--kb-long-card-height` (default 500px, from Patrick's snippet) and expand on hover. Board setting `long-card-height` (pixels; 0 = never cut off) sets the variables on the board root (`KbLongCardVars`). The date row is `position: sticky` at the bottom of the cut-off text, so the dates stay visible; its `bottom` equals its negative margin, because Chromium measures sticky offsets inside the scroller's padding.
- **Button row:** board setting `show-card-header` (default on). While the card is hovered (desktop) the row gets a light grey strip, because it takes different clicks than the text. Priority is shown as coloured flags (`KbFlag`: Vitro Tasks' pennant as an inline 14px SVG; menus use the registered icons `kanban-vitro-flag` / `kanban-vitro-flag-outline`). The ⋮ button is hidden; the card menu is right click on desktop and a long press on touch (hold and release = menu, hold and move = drag).
- **Multi-select:** Ctrl/Cmd-click toggles a card (`KbSel*`, kept on the state manager, runtime only). Dropping a selected card moves the whole selection next to it in board order in one state update (`KbMoveSelectedWith`); only same-board drops move the group.
- **Swimlane names:** a click on a name in the Swimlanes popover turns it into an input (`KbSwimRenameInline`): Enter or leaving it renames (`KbRenameSwimlaneState`, collapse state follows), Escape cancels, a duplicate name (case-insensitive) is marked and refused.
- **Links:** links opened from a board (rendered: `$S`; card editors: `triggerClickableToken` override in the `Fa` editor class) open in a new tab unless a modifier asks for split or window, or the link points into the same file (`#heading`) (`KbLinkPane`).
- **Search box:** the toolbar search wrapper has 3px padding so the input's 2px focus ring is not clipped by its `overflow: hidden`.
- **Swimlane bars:** no separator lines above them. Each bar has one invisible `swimlane-segment` per expanded column; hovering a segment fades in a + at its right end (`KbAddCardToCell`: new card in that column and swimlane, placed by the insertion setting). With the last column expanded, the bar's count moves into that column's segment, with the + just left of it. Cells have no "+ Add card" any more.
- **Swimlane knockout:** swimlane bars have no halo. Each swimlane row renders one `swimlane-knockout` per collapsed column (z 25: above the rail at 20, below the bar at 30); its soft edges fade the vertical column title where it passes behind a bar.
- **Block ids (6.24):** the parser takes `^id` as the card's block id only after a space or at the start of a line, with Obsidian's id characters (`A-Z a-z 0-9 -`) up to the end of the line (`H_`, `KbBlockIdChar`). Before, any `^…` that ran to the end of a line counted: a footnote `[^1]` there became the id `1]`, and every save appended ` ^1]` to the first line (the serializer `Eg` writes the id there). Text already damaged that way is not repaired automatically.
- **No trigger pickers (6.24):** typing the date trigger (`@`) or time trigger (`@@`) in a card no longer opens a date picker or time list (the EditorSuggests `od` / `sd` are not registered), and the card menu has no "Add time" / "Edit time". The trigger settings still define how `@{date}` / `@@{time}` in card text are parsed; clicking such an existing date or time still opens its picker.
- **Swimlane header row (6.23):** the sticky H2 header row is z 35, above the bars (30), so bars scroll under it. Stacking: rail 20, knockout 25, bar 30, header row 35, hovered rail 40. The header row carries a copy of each collapsed column's vertical title (`swimlane-rail-head`, same classes as the rail, clipped to the row); hovering the copy lifts the rail below it with `kb-rail-lift` (drawn as hovered, click-through, so the pointer stays on the copy), and a click on it expands the column. Since 6.24 the row has no top padding (a header's hover box starts at the top of the board, so the gap below the view's buttons equals the gap above them) and a 1px line in `--background-modifier-border` at its bottom, drawn as an inset shadow so the title copy covers it over collapsed columns.
- **Minimal low contrast (6.23):** `body.minimal-light-tonal` / `body.minimal-dark-tonal` set `--background-secondary` to the primary colour; there the swimlane bars use the primary colour with 4% of the text colour.
- **Snippet rules and themes:** the lane title weight from Patrick's snippet is `!important`, because themes style lane titles too and the snippet used to win only by loading last.
- **Lane header:** the ⊕ button (and the ⋯ button on phones and tablets) are 22px squares with the icon centred and no offsets; the header has 8px on both sides. Since 6.28 the column menu opens on a right click on the header (`KbLaneContextMenu`; not in the title input, on links or while the title is edited); the ⋯ button is gone on desktop (`iR`), kept on phones and tablets, which have no right click.
- **Long words:** `.cm-widgetBuffer` is `position: absolute` and list bullet markup is `nowrap` inside cards and the card tab, so a long link no longer leaves an empty line above it.
- **Mobile:** Patrick's `kanban-fix.css` is built in (`--view-top-spacing-markdown: 0` etc. inside boards and the card tab).
- **Popout windows:** click-outside and picker dropdowns use the card's own window (`activeDocument`), not the main `document`.
- **Long cards and the date row (6.25):** a cut-off card entered at its date row, or up to `KbHoldCutLeeway` (10px) above it, stays cut off (`kb-hold-cut` on the title wrapper, `KbHoldCutRef` as the date row's ref) until the pointer moves up into the text; a card already open does not close when the pointer reaches its dates. Mouse only.
- **Next dates in the view header (6.25):** two pills after the back/forward buttons (`KbNextDates`, view methods `kbNextSync` / `kbNextFit`, class `next-dates` / `next-pill`): the unchecked card that starts next and the one whose deadline comes next (today or later; ties go to board order), each with its date in the card date format and its first line as plain text (`KbCardPlainTitle`); a click opens it in the side pane. Font size from `.view-header-title`. Refreshed from `_initHeaderButtons` (every state change) and every 10 minutes. With too little room the titles go (`is-compact`), then the pills (`is-hidden`; `onResize`). Not on phones.
- **Active header buttons (6.25):** the board's Gantt button while the Gantt is open (`gantt-action.is-active`) and the Gantt's active toolbar buttons use the hover background with normal text, not the accent (a pale accent faded the label).
- **Swimlane names (6.25):** the title span has 3px padding above and below, taken back by negative margins, so a button line height of about 1 no longer clips descenders.

## Card tabs without an open board (6.28)

Card tabs keep working with their board closed. When the last board view of a file unregisters while a card tab of that file is open (`KbHeadlessKeep`, called from `wf.unregisterView`), or a card tab opens with no state manager for its board (`KbHeadlessEnsure`, from `KbCardTabRoot`; the file is read and must be a board, `Ok`), a `KbHeadlessHost` joins the state manager's `viewSet` in place of the board view. The state manager, its runtime card ids and the live card editors stay as they are; writes still go through `setLiveItem` / `setState` → `saveToDisk` → `requestSaveToDisk`.

- The host is a `Component` child of the plugin. It implements what the state manager and the card tab use of a board view (`file`, `app`, `plugin`, `data`, `emitter`, `previewCache`, `viewSettings`, `getViewState` / `useViewState` / `setViewState` / `populateViewState` / `validatePreviewCache` borrowed from `gn.prototype`; no-op `prerender`, `initHeaderButtons`, `kbNextSync`), with `kbHeadless` set.
- Saving: `requestSaveToDisk` writes the file with `vault.modify` after 400 ms (`KbHeadlessSaveMs`); pending text is written when the host goes. Its own writes (and the closing board's last save) are remembered for 5 s by length and hash, so their echoes are ignored.
- Outside changes (Relay, Sync, an edit in markdown view): `vault` `modify` → read → `clearHistory()` and `setState(getParsedBoard(md), false)`, as `setViewData` does; the outside text wins over a pending write, as in Obsidian's text file views.
- Hand-over: `wf.registerView` with a real view first removes the host (`KbHeadlessHandOver`); the host's unsaved text goes to the view's `requestSaveToDisk`, so the view saves it as primary. If the disk text differs from the host's last known text and nothing was pending, the view parses the board anew.
- Release: when the last card tab of the file closes or shows another board (`KbCardView.onClose` / `setState` → `KbHeadlessRelease`), the host is disposed and the state manager dropped. A deleted board file drops the host without writing.
- Card tabs follow a renamed board file (`vault` `rename` → `kbState.file`). "Show board" opens the board in a new tab when only the host has it.
- Not available while headless: Relay presence (Relay has no live view of the file), the Gantt, header buttons.

## Relay presence (6.28)

Relay (`system3-relay`) shows who has a note open but nothing on boards. `KbPresenceHub` (one per state manager, `sm.kbPresence`) reads Relay's awareness for the board through its live view of the board view (`relay._liveViews.views[].view` → `.document._provider.awareness`; internal fields, every step guarded, re-resolved every 2 s; nothing of Relay's is changed) and names and pictures from the public `api.v0.getUsers()`. Without Relay, or with the board open only headless, nothing renders.

- Our awareness field: `kanbanVitro: { v: 1, cards: [{ k, l, i }] }`, the cards open here, inline editor (`zk`, while editing) or card tab (`KbFullEditor`), registered through `KbUsePresenceOpen`. `k` is `b:<blockId>` or `h:<hash of KbCardTextKey>`, `l`/`i` the lane and card index. Set with `setLocalStateField` only while Relay keeps a local state; Relay resets the state on reconnect or profile change, and the field is set again. Cleared when nothing is open.
- Matching on other devices: by key, else by position (`resolve`).
- Header (`KbPresenceHeader`, from `_initHeaderButtons` and every 1.5 s): everyone on the board, you last, unique by user id, up to 4 then +N, in `.kanban-plugin__presence-header` just left of Relay's `.system3-view-action` button. 20px avatars: ring in the user's colour, picture or initial, overlapping, fanned out on hover after 0.3 s (as Relay's note avatars, smaller).
- Board cards (`KbCardPresence`, `others`): 16px avatars of the others who have the card open, over the card's top-right corner (`top`/`right` -4px; the lane's 4px padding keeps them unclipped); never your own.
- Card tab: 20px avatars of everyone who has the card open, you included, at the right end of the top bar (`tab-presence`).

## Core Bookmarks button (6.28)

The core Bookmarks plugin adds `lucide-bookmark` (`.view-action.mod-bookmark`) to every file view; CSS hides it in `kanban` and `kanban-vitro-card` leaves. Bookmarks itself is unchanged (the command and the file menu still work).

## Synced view state (6.26.1)

View state that should follow Relay and other devices lives in the board's settings block, as plain strings, so two edits made at the same time merge into valid JSON (each edit lands inside the quotes; a garbled value falls back to the default):

- `kb-collapsed`: block ids of collapsed cards, space-separated (`KbSetCardsCollapsed`, `KbCollapsedSet`). Ids of cards no longer on the board are dropped on the next write. New ids come from `nt(6)` and are unique on the board. "Duplicate card" gives the copy no block id.
- `kb-swimlane-collapse`: collapsed swimlane names, URI-encoded, space-separated (`KbNameSetEncode` / `KbNameSetDecode`). The view's `getViewState` / `useViewState` / `setViewState("swimlane-collapse")` read and write it; the tab's own saved value is used only until the file has one.
- `list-collapse` (upstream key, boolean array): `getViewState` / `useViewState` now prefer the file's value over the tab's (`KbViewStateFromFile`), so a column collapsed on another device shows here.
- `kb-gantt`: the Gantt's zoom, grouping, colour, sort, task list and checked toggles and folded groups (`KbGanttEncode` / `KbGanttApplySynced`, `kbPull` / `kbPush`). Open, height, task list width and the settings toolbar stay per device in localStorage.

These keys are written with `stateManager.kbSetQuiet` (saved, no undo step). `undo` / `redo` keep their current values (`KbCarryViewKeys`), and the board settings modal keeps the latest values of them, `list-collapse` and `zotflow-imported`. Order of tokens is kept and new ones are appended, so a change is a small edit. Heading folds inside cards stay per device; since 6.26.1 their localStorage keys start with `vault:<name>|` (entries under the bare path move over when first used, `KbFoldLegacy`).

Drag events (6.26.1): `dragStart` / `dragEnd` call each listener separately (`KbSafeEmit`) and log errors, and `dragEnd` resets the drag state even if a drop handler throws. Before, one failing listener skipped the rest, which could leave a list in its sorting state until Obsidian was restarted (unconfirmed as the cause of the column drag failure Patrick saw once).

## Built-in Gantt (6.22–6.26)

Adapted from `pad-mac/Obsidian-Gantt-Evo` v43, "current note" scope only. The board toolbar's Gantt button (`kanban-vitro-gantt` icon) opens a pane below the board inside the same tab: `.workspace-leaf-content` gets `kb-gantt-open` (a flex column), the pane and a 5px resize divider are inserted after `.view-content`, outside Preact's tree. `KbGantt` reads `stateManager.state` (cards with a date range or a deadline), subscribes to `stateReceivers`, and re-renders only when a signature of the dated cards changes. Writes (bar move/resize, deadline drag) resolve the card by id, refuse if it is gone, and go through `stateManager.setState`, so undo, saving and Relay take the normal path. Per device and board in localStorage `kanban-vitro-gantt-v1:<vault>` (open, height, zoom, grouping, colour, task list width, toggles, collapsed lanes). Grouping: column, swimlane (if any), priority, none. Colours: status, priority, category, first tag. The task list has the priority flag in front, a faded name, hover buttons to jump to the start (locate) and the deadline (target), and a resize handle; month zoom shows day numbers only with a line at each month end; the deadline is a draggable target on its day, with its date in a pill beside it (`KbGShortDate`, "15 Jan"; it follows a drag; a bar's outside label moves past it). As in v43 (restored in 6.23): the axis is a sticky, translucent, blurred strip that starts after the task list and slides over it when the chart scrolls sideways; the task list is translucent with a blur and lies above bars and deadline markers (z 20, dragged ones 18/19); the settings toggle sits in its own 44 × 51 slot with a separator in the chart's top-left corner. Only cards with a priority get a flag; the text of the others starts at the left. With the task list hidden the timeline starts after the 44px slot (`KbGanttGutter`). Double-click a name, a bar or a deadline marker to open the card in the side pane, as a double-click on the card does (`openCard` → `kbOpenFullEditor`, mode `split`; since 6.24). `locate` (scroll the card into view: `data-kb-id` on the card, class `kb-gantt-flash`) is kept but no longer bound. Class names use `kbg-` so the stand-alone Gantt plugin's CSS cannot reach in. Not ported: scope/folder pickers, `.gantt` files, moving cards between lanes by dragging names. Phones do not get the button.

Since 6.25: defaults are grouping none, colour priority, sort board order (saved choices win). Sort (`sorted`): board order, closest date (distance of the nearest start/end/deadline to today; a running range counts as 0) or priority; ties keep board order. Week and month ticks are on Mondays (`getDay() === 1`), not every 7th day from the range start. Empty rows (`kbg-row-empty`, `fitRows`) fill the pane below the cards, at least one, also when no card has dates (the chart always renders; the old empty-state message is gone); the resize observer refits them when the pane's height changes. A card dragged from the board over the timeline shows a dashed ghost bar with its dates in the row under the pointer (`dropTarget`) and is given `[start::]`/`[due::]` on drop (`finishDrop` → `commitDates`, id-resolved): a week from the day under the pointer, or the length of its current range. The drag manager (`md`) asks `KbGanttDragOver` on every move (over a Gantt it leaves the board's targets with `kbLeaveTargets` instead of computing intersections) and `KbGanttDropEnd` on drag end; panes are found by `elementsFromPoint` and `KbGanttPanes`. Only cards of the Gantt's own board are accepted; over the task list nothing happens.

Since 6.26: a right click on a bar, a deadline marker or a task-list name opens `cardMenu`: the card menu's first section (`KbCardMenuTop`), then Edit card, Open in full editor (tab) and Open in side pane. Edit card (`editCard`) scrolls to the card on the board and flashes it (`locate`, which now returns the card element), then emits the view event `kbEditCard` (`{ id }`); the item with that id starts editing with the caret at the end (edit state `{ x: 1e6, y: 1e6 }`, which `posAtCoords` maps to the end of the text). A card that is not rendered (collapsed list or swimlane, search filter) gives a notice. The tooltip hint mentions the right click.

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
