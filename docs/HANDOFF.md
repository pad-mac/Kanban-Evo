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

## Current state (as of 6.33.0, 2026-12-11)

6.16.0 to 6.33.0 are released. 6.25.0 to 6.29.0, 6.30.1, 6.31.0, 6.32.0 and 6.33.0 are **not yet confirmed** in Obsidian. Of 6.30.0, Patrick confirmed the switch to category lanes and several sets.

6.33.0 (ZotFlow link line hidden in card editors):
- On a ZotFlow card, the first line with the citekey link (`[[@smith2020]]`) is no longer shown in the card's editor on the board or in the card tab. The card shows the metadata header, then the text below the link; a card with only the link shows an empty line to type in. The link stays in the Markdown: it is put back in front of the text on every write, like the dates and other managed fields.
- Only when the line is the link alone (no other text, not an embed), the note is a ZotFlow source note, and the card's metadata comes from that note. A link to another note further down the card makes the metadata header show that note (the parser's last link wins, as before) and keeps the line visible.
- While a card is being edited, or the card tab's editor has focus, the line does not appear or disappear; a change (a new card's link resolving, ZotFlow turned off) shows after editing.
- Unchanged: the Gantt task list, the next-date pills and the card tab's title still use the link as the card's name.

6.32.0 (menus, date row, card tab deadline, popover, lane bars):
- One menu at a time: a right click on a board (cards, headers, bars, the Gantt) or in the Category lanes popover first closes a menu that is open. Before, card menus stayed open side by side, because right clicks on cards never reached the window, where Obsidian closes menus.
- Date row: categories after the date range (no longer at the far left), then the member, the deadline at the right. When the row does not fit, the categories move up into a line of their own above it, from the left; the card grows by 17px. A long member name or category fades out at its end instead of "…".
- Card tab: a deadline chip after the date range (red with its date, or a square with the target icon to add one); it opens the deadline picker, which can also delete it. The empty date and priority buttons are squares now.
- Category lanes popover: the shown set has its name in the accent colour and an accent check where the other sets have their eye; the grey bar is gone.
- Lane bars: chevron and title stay at the left end of the visible part of the board, the count at the right end, while the board scrolls sideways; at either end of the scroll the bar's gap and rounded end show as before.

6.31.0 (categories on cards and in the card tab):
- Category lanes popover: an eye on each set that is not shown. With the eye on, the card's value in that set shows as a small capsule at the left of the card's date row (only the value, e.g. "Kapitel 2"; the set's name is in the tooltip). All sets use the same pill for now. Per device, like the shown set; off by default.
- A click on such a pill opens a picker: the set's name, its values, Uncategorized.
- Card tab: after the other pickers, the member (a chip with the name, or a dashed "Member") and one chip per set with the card's value (or the dashed set name). Each opens its picker; the member chip offers Unassign. The tab's old initials picker for members is gone (the board's button row keeps it).

6.30.1 (Category lanes popover and lane board):
- Popover: every set is a row (click shows it on the board, chevron or a second click folds it); unfolded sets list their categories in compact 24px rows; + on a set row adds a category; "+ New set" pill next to the title; ⋯ on hover (or right click) renames or deletes a set; trash on a category deletes it (with cards: move them to the category above or below, or make them uncategorized). Sets that are not shown can be edited too. The "Stored in cards as" hint is gone. The header button closes the popover when pressed again.
- "No value" is now "Uncategorized" (a reserved name). A board that had an ordinary category called "Uncategorized" (from an old swimlane) shows two such rows: delete the second with "Delete, cards become uncategorized" to merge them.
- Lane bar right click: "Rename category…" / "Delete category…"; rename happens in the bar itself (no modal).
- Card menu: the set submenus are a section of their own under "Move to list".
- The last lane reaches the bottom of the board, so cards can be dropped anywhere below it.

6.30.0 (category lanes; a change of the Markdown format, see AGENTS.md "Category lanes"):
- Lanes can come in several sets on one board (e.g. Fields and Chapters). Each card keeps its value per set as a managed field on its first line, `[field::Physics]`; the sets are in the board settings (`kb-lane-sets`). Columns stay `##`. Which set the board shows is chosen per device in the popover and is not saved in the file.
- The Swimlanes popover is now "Category lanes": choose the set, rename, delete or add sets; add, rename (rewrites the cards), reorder lanes. Deleting a lane moves its cards to the lane above or below or leaves them without a value; it never deletes cards.
- Cards without a value in the shown set sit in a "No value" row at the top (only while there are such cards). New cards from a column's ⊕ and ZotFlow inbox cards go there.
- Old boards (### swimlanes) keep working as before. The popover shows "Switch to category lanes" (and the header button a small dot): it turns the swimlanes into a set "Lanes" (`[lane::Name]` on every card), in one undo step. Nothing is converted automatically. Older plugin versions show converted boards without lanes, so update every device first.
- Card menu (and Gantt menu): a submenu per set to set a card's value, also for the set not shown.
- Search: `field:"Physics"` (any set key) keeps the cards with that value; combine with text and `member:`.
- Gantt: grouping by the shown set, named after it.
- "Categories" is now called "Tags" in the UI (Manage tags, the Tags picker, Gantt colour "Tag"); stored settings are unchanged.

6.29.0:
- Card tab: with the board closed, the board name in the breadcrumb opens the board in the larger pane next to the card tab (the largest tab group of the window, if larger than the card tab's own); otherwise in a new tab as before.
- View header: Relay's avatars and satellite always sit right after search, before "Add a list" (on some boards they were at the end); square button hit boxes, 2px apart, icons unchanged; 8px after ⋮ (was 12px plus the wide box); back/forward buttons gone; the satellite has the other buttons' grey (it was Relay's accent or faint grey).
- Members: in board settings each member can be linked to a Relay account (or stay a plain name); "Add from Relay". A click on an avatar in the header searches `member:"Name"`: the cards assigned to that member.
- Search toolbar: the priority filter is a square like the date filter; the date icon is faint grey like the flag.
- Fix: board settings changed within one second of each other no longer lose the first change.

6.28.0:
- Card tabs keep working with their board closed: the board stays loaded in the background for them (a headless stand-in for the board view), edits are written to the file, outside changes (Relay, Sync) come in, and opening the board takes over without losing the card. A card tab restored after a restart loads its board itself. See AGENTS.md, "Card tabs without an open board".
- Relay presence: in the board's view header, overlapping avatars of everyone on the board (you last), just left of Relay's satellite; on board cards, small avatars of others who have the card open, over the card's top-right corner; in the card tab, everyone who has that card open, top right. Read from Relay's awareness through its live view of the board (internal fields, guarded); nothing shows without Relay or while the board is only open in the background.
- Core Bookmarks' button is hidden on boards and card tabs.
- Column menu: right click on a column header; the ⋯ button is gone on desktop (kept on phones and tablets).

6.27.1:
- Drops in the card tab and in board cards are Obsidian's own again (as in 6.26.2). 6.27's drop handling is gone: it took drops before Obsidian fired `editor-drop`, so ZotFlow's reader annotations came in as their fallback embed (`![[note#^id]]`), and the drop caret was gone. Drops onto board cards (header, padding) were never asked for and did not work; removed. "Always on a new line" is to be done in ZotFlow.
- Card tab: the text reaches the bottom of the tab, so a drop (or click) well below the last line lands on the last line, as in a note.

6.27.0:
- ZotFlow title: accent colour on hover; right click: Open in reader, Open in library, Open annotation strip (ZotFlow Evo's strip follows the item; a new strip opens beside the board, 300px wide). Show in Zotero and Open source note are gone.
- ZotFlow cards: a reader button left of the open-in-pane button.
- Drops on a card: the whole card took them, always on a new line. Removed in 6.27.1.
- Linked page metadata: "Show as link" per field (default on); off shows the link text only.

6.26.2:
- ZotFlow title: on a card whose linked note is a ZotFlow source note, a click on the title row of the metadata header opens the item's PDF (else EPUB, else snapshot) in ZotFlow's reader; several PDFs give a small chooser. Right click: Open in reader, Open in library (selects the item in ZotFlow Evo's library tab), Show in Zotero, Open source note. ZotFlow's database is only read. The title row is found by its key `title`; a board whose title field has another key gets nothing (say if so).

6.26.1:
- Synced view state: card collapse, swimlane collapse, column collapse and the Gantt's zoom and options are stored in the board file, so Relay and other devices follow them (see AGENTS.md, "Synced view state"). A collapsed card gets a block id; old per-device folds move into the file when a board first opens. Collapsing is not an undo step. Heading folds inside cards stay per device, now per vault.
- Members: "Assign member" in the card menu and the Gantt menu when the board has members; the assigned member shows as an outlined pill on the date row (after the dates, at the left without a range, before the deadline).
- Drag: drag events reach every listener even if one throws, and the drag state always resets. Patrick saw column reordering stop working once (fixed by restarting Obsidian); the cause was not confirmed, this is the likeliest one found in the code.
- "Duplicate card" no longer copies the block id.

6.26.0:
- Gantt: right-click menu on bars, deadline markers and task-list names: priority flags, date range, remove date, deadline, move to list, edit card (scrolls to the card on the board and starts editing it), open in full editor, open in side pane.
- Card menu: "Remove date" and "Move to list" moved up into the first section (flags, date range, deadline). Both menus share that section, and its writes resolve the card by id.
- Tab icons: the board tab shows `square-kanban` (the old `lucide-trello` no longer exists in lucide, so board tabs, the ribbon button and "Open as kanban board" had no icon); the card tab shows the same icon with the middle card filled.
- View header: the Board view (table/list), Open as markdown and Archive completed cards buttons are gone, with their settings, commands and pane-menu items. Open as markdown is still in the tab's more-options menu. Boards stored as table or list view open as boards. A better archive is planned.
- Settings: regrouped into sections (Cards, Button row, Dates, Inline dates, Lists, Board header buttons, Tags, Linked page metadata, Inline metadata, Archive, ZotFlow collection). Removed: date trigger, time trigger, list-view width and the removed buttons' toggles. Stored values are kept.

6.25.0:
- Gantt: active buttons (D/W/M/Q, task list, checked) and the board's Gantt button use the hover background with normal text; the theme's pale accent had faded their labels.
- Gantt: Sort setting (board order, closest date, priority). New defaults: grouping none, colour priority, sort board order (boards with saved choices keep them).
- Gantt: the grid fills the pane (empty rows to the bottom, at least one), also with no dated cards; cards dragged from the board onto the timeline get a week (or their current length) from the day under the pointer, with a dashed ghost bar before the drop.
- Gantt: week ticks always on Mondays (they used to count from the range start, so they shifted when cards moved).
- Long cards: entered at the date row (or 10px above it) a cut-off card no longer expands.
- View header: pills for the next start and the next deadline after the back/forward buttons; a click opens the card in the side pane.
- Swimlane names no longer lose the bottom of g, p, y.
- ZotFlow inbox: standalone PDFs, EPUBs, snapshots and images in the followed collection get cards with ZotFlow's own links. Existing standalone files in a followed collection are added on the first import after the update.

6.24.0:
- Footnotes no longer get duplicated. Cause: the block id tokenizer took `^1]` at the end of a line (the end of a footnote `[^1]`) as the card's block id `1]`, and each save appended ` ^1]` to the first line. Ids now need a space before them and Obsidian's id characters. Cards already damaged keep their extra ` ^1]` until edited by hand.
- Typing `@` / `@@` in a card no longer opens the date picker / time list; the card menu lost "Add time" / "Edit time".
- Gantt: double-click on a name, bar or deadline marker opens the card in the side pane (it used to scroll the card into view).
- Swimlane header row: no space above the column headers, a light line under the row.

6.23.0:
- Gantt back to the original v43 header and list: the axis slides over the task list, the list is translucent with a blur, the settings toggle has its own slot with a separator again; the card count corner is gone. 6.22 had changed these without being asked; Patrick wanted the original's parts kept.
- Gantt: no empty flag slot (only cards with a priority get a flag), deadline markers stay under the task list, a date pill ("15 Jan") beside every deadline marker, no double line at the top when the toolbar is closed.
- Board settings "Date format on cards" (as before / 15.01.2027 / 15 Jan 2027) and "Long card height" (0 = never cut off).
- The date row stays visible on long cards that are cut off.
- Swimlane bars scroll under the column headers.
- Minimal "Low contrast": swimlane bars slightly grey instead of white.

6.22.0:
- Built-in Gantt below the board (toolbar button), adapted from Obsidian-Gantt-Evo v43; see AGENTS.md. Its changes against v43: deadline markers and a jump-to-deadline button (target icon), jump-to-start icon `locate` (one ring), month zoom with day numbers only and month-end lines, flags in front of names, faded names that end before the hover buttons, solid hover backgrounds, resizable task list. The changes were not pushed to the Gantt repo.
- Deadline: `[deadline::YYYY-MM-DD]`, card menu "Add deadline", a deadline button in the button row.
- Date row under the card text: start, end, deadline (red, target icon).
- Links from a board open in a new tab. Unverified in Obsidian for links inside card editors: that relies on overriding the editor's `triggerClickableToken`, which Obsidian does not document.
- Swimlanes popover: click a name to rename it.
- Search box focus ring no longer clipped.

6.21.0:
- Double-click on a folded card opens the side pane without the card flashing open first. Cause: the first click starts editing, and editing a folded card showed everything until the double-click ended it. Now a mouse click on a folded card keeps the folded look for 400 ms (`KbFoldHoldMs`); typing ends that early. Single-click editing of a folded card therefore unfolds 400 ms after the click.
- A heading on the first line of a folded card shows as plain bold text.

6.20.0:
- Corner buttons (open in pane, chevron) are squares in the top-right corner instead of a 20px column over the card's full height: 28px with the card's 8px radius without the button row, 20px with radius 6px on the first text line with it. Only the first text line (or the first metadata header row) makes room for them.
- Icons centred: the icon span was inline-block on a text baseline, which put the svg about 1px high. Corner buttons, lane header ⊕/⋯ (now 22px squares) and the swimlane + centre their icon with flex.
- Folding a card with the metadata header folds after the header: all header fields stay, the text below is hidden.
- Double-click on the metadata header opens the side pane. Cause: the drag hook cancels `pointerdown` there, which suppresses `mousedown`, and 6.19 detected the double-click on `mousedown`. Now `pointerdown` + `dblclick`.

6.19.0:
- Side pane really 450px: the split's children now all get explicit dimensions (a sibling without one grew by 1, not 50, so the pane took almost everything). On phones and tablets it opens as a tab.
- Card geometry rebuilt from CSS variables (see AGENTS.md): 15px button row, a one-line card centred; without the button row no extra space, one-line and collapsed cards equal; side column with a bigger chevron and an "open in side pane" button that fill the right end of a one-line card.
- Light grey strip on the button row while the card is hovered.
- Not-editing clicks: single click edits, double-click opens the side pane, right click opens the card menu.
- Card menu: priority flag row and "Add date range" at the top (the old priority submenu and the duplicate date item are gone).
- Lane header ⊕/⋯ without the snippet offsets (symmetric hover boxes, 6px from ⊕ to the title).
- Swimlanes: no "+ Add card" in cells; a + per column on the bar, on hover; no separator lines above the bars.
- Long citekey links no longer leave an empty line above them (`.cm-widgetBuffer` out of the flow).
- Card tab: no view header on desktop; "Open board" finds the card again (normalized text match, text saved to the layout).
- Bold first metadata header line also when it is a link.
- Mobile: `kanban-fix.css` built in (no large top padding without the snippet).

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

- 6.33: on a board with ZotFlow cards and linked metadata: the link line is gone from the cards, editing and not editing, with the metadata header on and off, with the button row on and off; type in a card that has only the link (the first line is there to type in); check the markdown view: the link is still the first line, dates, priority, member, categories and the block id still in place; undo and redo; the same in the card tab (also with the board closed); a collapsed card shows the first text line; heading folds inside a card are kept after the update; paste a new citekey link into a new card: it shows while you type, hides after you leave the card; a ZotFlow reader annotation dropped into the card or tab lands in the text, not above the hidden line; Relay: the other person's edits come in, nothing is duplicated; a card with `[[@key]] some words` on the first line, and an ordinary card linking a non-ZotFlow note, keep the line.
- 6.32: right click a card, then another card, a column header, a lane bar and the Gantt: only one menu at a time; a menu open, right click a set in the Category lanes popover (the menu closes); menus in notes and the file explorer as before. Date row: a card with a range and a category (category right after the range); narrow the column until the row does not fit (categories move up a line, the card grows a little, the deadline stays at the right; widen again, back to one line, no flicker while resizing); with the button row on too; a long member name fades; a long category fades. Card tab: the deadline chip after the date range (add, change, delete; red, today, past); empty date, deadline and priority buttons are equal squares. Popover: the shown set's accent check and name; no grey bar. Lane bars on a wide board: scroll sideways, the chevron, title and count stay in view, the bar's ends still round at both scroll ends; hover a column's + in the bar and the last column's + next to the count; click the bar to collapse; right click it; rename it in the bar.
- 6.31: popover: the eye shows on the sets that are not shown, not on the shown one; clicking it does not switch the set; with the eye on, cards with a value in that set show it at the left of the date row (cards without dates or member get a row just for it; with the button row on too); switch the shown set (its pills go, the other set's appear if its eye is on); click a pill, pick another value and Uncategorized; Ctrl/Cmd+Z; a narrow card with dates, member, deadline and two pills (pills shorten, the deadline stays). Card tab: member chip (assign, change, Unassign), one chip per set (also the shown one), empty ones dashed; change a value of the shown set from the tab, the card moves lane on the board; a board without members shows no member chip.
- 6.30.1: popover: click a set row (the board switches), click the shown set (folds), chevron on another set (unfolds without switching); + on a set row, type two categories with Enter, Escape; rename a category by clicking it (also in a set that is not shown, then switch and check the cards); drag to reorder; trash on an empty category and on one with cards (each choice); ⋯ → Rename set / Delete set…; "+ New set" pill (Enter opens New category); press the header button again (closes). Board: "Uncategorized" row; right click a bar → Rename category… (type in the bar, Enter / Escape / click elsewhere; a duplicate turns red), Delete category…; card menu: sets after Move to list; drop a card far below the last lane's cards (it lands in the last lane). If the board has a category literally named Uncategorized, delete it with "Delete, cards become uncategorized".
- 6.30 (on a copy of a board first): an old board with ### swimlanes shows the dot on the Category lanes button; the popover's "Switch to category lanes" keeps every card in its lane, empty lanes and collapsed lanes too; markdown view shows `[lane::Name]` on each card and no `###`; Ctrl/Cmd+Z undoes the switch in one step. Then: rename the set; add a set "Chapters" (the board shows no lanes until it has values), add two values, give a few cards a chapter from the card menu (and one from the Gantt menu), switch between the sets in the popover (cards regroup; markdown view unchanged; Relay partner unaffected); drag cards between lanes and into and out of No value; the bar's + and the column's ⊕; rename a lane (cards follow), reorder, delete a lane (each choice); collapse a lane in each set, switch sets, the collapse stays per set; search `lane:"Name"`, `chapters:Intro text`; edit a card's text: the fields stay but are not visible in the editor or the card tab; ZotFlow inbox card lands in No value; a plain board's first "New lane" makes a set "Lanes". Tags: the header tag button says "Manage tags", the picker and the dialog say Tags.
- 6.29: a card tab with its board closed, beside a larger pane: click the board name, the board opens as a tab in the larger pane; with the card tab as the largest pane, it opens beside the card tab; with the board open, the click shows it as before. Header on several boards (also after toggling search, the Gantt and settings): order search, avatars, satellite, ⊕, Gantt, swimlanes, settings, ⋮; hover boxes square and not touching; little space after ⋮; no back/forward; next-date pills start at the left edge; satellite grey like the rest (also when Relay is disconnected; logged out keeps its warning). Search open: date and flag filters are equal squares, both icons faint grey. Board settings → Members: link a member to a Relay account, add one from Relay, add a plain member, rename, remove, close and reopen (all kept); click your own and another person's avatar in the header, the search shows `member:"Name"` and only their cards; a person without a member gives a notice; type `member:"Jane Doe" report` by hand. Change two board settings quickly one after the other, both are kept.
- 6.28: open a card tab, close the board: the card tab keeps its text and caret, typing is saved to the file (check in markdown view or on another device), Ctrl/Cmd+Z still works in the tab; change the card on another device (Relay) while the board is closed, the tab follows; open the board again from "Show board" (new tab), the card tab stays and keeps working, nothing typed is lost; restart Obsidian with only a card tab open (it loads without "Open board"); close the last card tab, then edit the board file elsewhere (no stale writes). Relay: with two people on a board, both avatars in the header next to the satellite (you last, hover fans them out), the other person's avatar on the card they edit (inline or in a card tab), yours never on board cards, the card tab shows both when both have it open; without Relay nothing extra shows. Bookmark icon gone from board and card tab headers. Right click on a column header (normal board and swimlane board) opens the column menu; right click in the title while renaming gives the normal text menu; no ⋯ on desktop, ⋯ still on the phone.
- 6.27.1: in the card tab, drag a ZotFlow reader annotation onto a text line (ZotFlow's own drop template, not an `![[…#^…]]` embed) and well below the last line, down to the bottom of the tab (it lands on the last line); the drop caret shows while dragging; a click below the text puts the cursor on the last line; a long card scrolls with a little space below the text; a short card has no scrollbar, also after typing new lines and with a tall metadata header. On the board: dropping onto a card's text line behaves as in 6.26.2 (Obsidian's own), dropping between cards makes a new card.
- 6.27: title hover colour; right click → Open annotation strip with no strip open (opens beside the board, about 300px, shows the item) and with one open (it switches to the item); Open in library. Reader button: visible on hover of ZotFlow cards only, opens the PDF, lines up with the other two squares, the first line stops before it. Show as link: turn it off for a field with `[[links]]` (plugin tab and board settings), the header shows plain names; on again restores links.
- 6.26.2: on a board with the metadata header and ZotFlow source-note cards: click the title, the PDF opens in ZotFlow's reader (an item with only an EPUB or a snapshot opens that; two PDFs ask which; an item without a file gives a notice); a standalone PDF's note opens that PDF. Right click the title: each item (Open in library selects it in ZotFlow's library tab, a second time reuses the tab; Show in Zotero; Open source note). Unchanged: dragging a card by its title (no PDF opens on release), Ctrl/Cmd-click multi-select on the title, double-click elsewhere on the card (side pane), right click elsewhere (card menu), the citekey link row, a card in the side pane / card tab header, phones (tap opens the PDF, long press the card menu).
- 6.26.1: collapse a card on one device, see it collapse on the other (Relay and/or Obsidian Sync); expand it there; edit its text on the other device, it stays collapsed; Ctrl/Cmd+Z after a collapse undoes the previous edit, not the fold. Old folds after the update: still folded after the first open, and the cards now end in ` ^id` in markdown. Swimlane and column collapse follow on the other device; Gantt zoom, grouping, colour, sort and toggles follow, open/height do not. Board settings modal: saving keeps the folds. Members: Assign member in the card menu and the Gantt menu (bar, marker, name), switch and Unassign, undo; the member pill with a full date row, deadline only, range only, member only, a long name; click on the pill opens the member menu. Column drag still works, also after dragging cards onto the Gantt.
- 6.26: Gantt right click on a bar, a deadline marker and a name in the task list: each item (flags, date range picker, remove date, deadline picker, move to list, edit card scrolls and puts the caret at the end, full editor tab, side pane); edit card on a card in a collapsed list gives a notice; undo after each write. Board card menu: new first section, Move to list submenu. Tab icons for a board and a card tab (light and dark). No table/list/markdown/archive buttons; a board with `kanban-plugin: list` in its frontmatter opens as a board. Settings: plugin tab and board settings, each section; values set before the update are still shown.
- 6.25: Gantt active buttons and the board's Gantt button (label not lighter); Sort picker, each option; ticks on Mondays after moving a bar; empty rows down to the bottom while resizing the divider, also on a board without dates; drag a card from the board onto the timeline (empty row and a row with a bar), ghost bar and its dates, drop gives a week, a card with a range keeps its length, undo works, dropping on the task list or back on the board does nothing odd; a cut-off long card entered from below at its dates stays cut, moving up opens it; header pills (next start, next deadline), click opens the side pane, narrow pane hides titles then pills; swimlane names with g/p/y; ZotFlow: a standalone PDF and an image in the followed collection appear in the inbox and open from the card, a dragged standalone file drops as its link.
- 6.24: a card with a footnote at the end of a line (`text[^1]`) and its definition: edit and leave it several times, no ` ^1]` appears; "Copy link to card" still works on cards with a block id; typing `@`, `@@` and `[[@citekey` in a card opens nothing; Gantt double-click on a name, a bar and a deadline marker opens the side pane; swimlane header: gap under the view buttons equals the gap above them, line under the header row, interrupted over collapsed columns.
- Gantt (6.23): axis slides over the blurred task list when scrolled sideways; settings toggle in its own slot; only flagged rows indented; deadline markers and their date pills pass under the list; pill follows a deadline drag; one line at the top with the toolbar closed.
- Date format setting (each option, a date this year and one next year); long card height setting (e.g. 200, 0, empty); dates visible on a cut-off long card, with and without the button row.
- Swimlane board scrolled down: bars go under the column headers; a collapsed column's vertical title still starts at the top, hover and click on it in the header row; Minimal low contrast bars.
- From 6.22, still open:
  - Gantt: toolbar button opens it below the board in the same tab; drag the divider; drag bars, their ends and deadline targets (undo with Ctrl/Cmd+Z); D/W/M/Q, grouping, colour, task list and checked toggles; resize the task list; hover a long name (fade before the two buttons, both buttons jump); double-click a bar to find the card; the pane stays per board after reopening.
  - Links in cards (editing and not editing) and in the metadata header open in a new tab; Ctrl/Cmd-click still splits.
  - Deadline from the card menu and the button row; the date row's height without and with the button row; clicking a date pill opens the right picker.
  - Swimlanes popover rename; search box focus ring.
- From 6.21, still open:
  - Folded card: double-click opens the side pane with no flash (also on a folded metadata header card). Single click: caret at once, the card unfolds after 0.4 s or at the first key press; typing right away works.
  - Folded card whose first line is a pasted heading: plain bold text at card size, no `#`; unfolded or while editing it is a heading again.
- From 6.20, still open:
  - Corner buttons: chevron and open-in-pane are squares in the top-right corner, icons centred; the radius matches the card corner (with the button row: smaller squares on the first text line).
  - Long card text: only the first line stops before the buttons; the second line runs to the right edge. Cursor and selection on the first line still right (the room is made by a float in the editor).
  - Metadata header card: the first header line stops before the buttons; folding keeps the whole header and hides the text; double-click on the header opens the side pane.
  - Lane header ⊕ and ⋯, swimlane +: icons centred in their hover boxes.
- From 6.19, still open: 450px pane on double-click and its reuse, right click menu, long citekey links, card tab "Open board", swimlane bar +, mobile padding without `kanban-fix.css`.
- From 6.17/6.18, still open: settings carried over after the rename, popout click-outside, multi-select drags, phone long press.

## Known limits (not fixed)

- Category lanes (6.30): lane sets are a JSON array in the settings block. Two people changing the sets (not card values) at the same moment over Relay could in rare cases leave settings that do not parse, which shows the board's error view until fixed in markdown view; the same holds for the members list. Undoing the switch to category lanes keeps the collapsed lanes in the new `lane:Name` form, so they show expanded on the old board.
- A board renamed or moved shows its first lane set again on each device, and its eyes (6.31) are off again (both are stored by path).

- If two devices or Relay collaborators have the same board open, both can import the same new item before they see each other's change, which gives a duplicate card.
- Undoing an import also undoes its "already imported" record, so the next trigger adds those cards again.
- A change that arrives from outside (Relay, another device, an edit in markdown view) clears the board's undo history (`setViewData` → `clearHistory`).
- Card folds (6.26.1): if two devices migrate the same old per-device fold while offline from each other, the card can get two ids (` ^a ^b`, the first then shows in the text). A card moved to another board keeps its block id but not its fold (each board keeps its own list).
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
- "Card editor" means the card tab (full card editor), not the editors inside board cards. If a request could mean either, ask.
- Keep editors' native Obsidian/CodeMirror behaviour (drops, drop caret, `editor-drop` for other plugins). "Like X" means as a normal note does it: make the native path reach the case; don't intercept and rebuild it (6.27 did, 6.27.1 undid it).
- When porting code from one of his other plugins, keep its parts and look as they are. Change only what he asked for, and ask before redesigning anything (6.22 reworked the Gantt's header and task list unasked; 6.23 had to restore them).
