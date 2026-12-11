# Architecture notes for the reconstructed v6.14 source

This is a reconstructed single-file runtime source, so upstream class/function names coexist with minified internal identifiers. Search by user-facing strings and class names when navigating.

## Useful search anchors

Search `src/main.js` for these strings/symbol names to locate major systems:

- `KanbanView` — Obsidian TextFileView integration and view actions
- `StateManager` — canonical board state and mutations
- `registerTextView` / `system3-relay` — Relay integration
- `Undo change in active board` — board-level history
- `KbOpenSwimlaneManagerPopover` — the Category lanes popover (header button `add-swimlane`, label "Category lanes"); set rows, fold, New set pill, category rows (6.30.1); `KbLaneOldBanner` (Switch to category lanes); `KbLaneInput` (inline inputs); `KbLaneKey*State` / `KbLaneKeyValues` / `KbLaneKeyMapValue` (edit any set, shown or not); `KbLaneCollapseMove` (collapse names follow a rename or delete in any set); `KbLaneReservedValue` ("Uncategorized" is reserved)
- `KbLaneSets` / `KbLaneActive` / `KbLaneSetActive` / `kb-lane-sets` — lane sets in the board settings; active set per device and board (localStorage `kanban-vitro-lane-set-v1:<vault>`) (6.30)
- `KbLaneSync` — called from `setState`: writes `[key::Value]` for cards whose `data.swimlane` an operation changed, keeps `state.data.swimlanes` / `kbLaneKey` in step (6.30)
- `KbLaneValueOf` / `KbSetLaneText` / `KbLaneKeys` — read and write lane fields; `KbStripManagedCardText` / `KbMergeManagedCardText` project them out of the editor (6.30)
- `KbLaneMigrateState` — old format (### swimlanes) to category lanes, one undo step (6.30)
- `KbLaneRows` / `is-no-value` — the "Uncategorized" row of the lane board (6.30; "No value" until 6.30.1)
- `KbLaneTitleInput` / `KbLaneTitleBad` / `is-renaming` — rename a lane in its bar (6.30.1)
- `KbLanePillKeys` / `KbLanePillToggle` / `KbUseLanePills` / `KbCardLanePills` / `kanban-vitro-lane-pills-v1` — which sets show as pills on cards (the popover's eye, per device) (6.31)
- `KbLanePillMenu` — the picker of a category pill or card tab chip: the set's name as a label, its values, Uncategorized (6.31)
- `is-lane` (in `KbDateRow`) / `lane-set-eye` — category pills on the date row; the eye in the popover (6.31)
- `KbTabFields` / `KbTabHasFields` / `tab-chip` — the card tab's member and category chips (6.31)
- `KbTabDeadline` / `tab-deadline` — the card tab's deadline chip after the date button (6.32)
- `KbDateRowFit` / `KbDateRowKids` / `KbRowObserve` / `KbTextWidth` / `is-split` / `date-row-lanes` / `date-row-main` / `is-group` / `is-clipped` — date row order, the split into two lines, the fade of long members and categories (6.32)
- `lane-set-check` — the shown set's check in the Category lanes popover (6.32)
- `KbLaneViewVars` / `swimlane-lead` / `--kb-lane-view` / `--kb-lane-inset-l` / `--kb-lane-inset-r` / `is-ghost` — sticky lane bar title and count (6.32)
- `KbHideOpenMenus` — one menu at a time: a right click on a board or the popover closes the open menu (6.32)
- `KbLinkOnlyLine` / `KbBareMode` / `KbBareDecide` / `KbBareCut` / `KbBareText` / `KbBareJoin` / `KbBareSync` / `KbFoldBareMove` / `Fa`'s `kbProj` / fold key `…|bare` — the ZotFlow citekey link line kept out of the board's card editors (`ld`) and the card tab (`KbFullEditor`) and put back on every write (6.33)
- `swimlane-row:last-child` (styles.css) — the last lane row grows to the bottom of the board (6.30.1)
- `KbLane*State` (add, rename, reorder, delete value; add, rename, delete set) — the old `Kb*SwimlaneState` functions branch to them on category-lane boards (6.30)
- `KbMenuLaneSetItems` / `KbSetLaneValueById` — a submenu per set in the card and Gantt menus (6.30)
- `KbLaneQuery` / `KbLaneQueryMatch` — `key:"Value"` terms in the board search (6.30)
- `KbLaneCollapseOut` / `KbLaneCollapseIn` — swimlane collapse per set (`key:Name` in `kb-swimlane-collapse`) (6.30)
- `KbLaneForeign` — a card dropped from another board onto a category-lane board (6.30)
- `Z_` (parser: `### ` swimlanes only without sets), `t1` / `JB` (serializer: no `###` with sets), `My` (`updateItemContent`, `KbLaneOnReparse`)
- `Delete category` / `KbOpenDeleteSwimlaneModal` / `KbLaneOpenDeleteValueModal` — lane deletion
- `assignee::` — assignment metadata projection
- `start::` / `due::` — date metadata projection
- `deadline::` / `KbExtractDeadline` / `KbSetDeadlineText` / `KbOpenCardDeadline` — deadline metadata, menu item and picker
- `KbDateRow` / `KbDeadlineBubble` / `Date row (6.22)` (styles.css) — start, end and deadline under the card text; deadline button in the button row
- `KbGantt` / `Built-in Gantt (6.22)` — the Gantt pane below the board (class `KbGantt`, view methods `kbGanttToggle` / `kbGanttSync`, styles under `.kb-gantt-pane`, class names `kbg-`)
- `KbFmtCardMoment` / `KbDatePillLabel` / `card-date-format` — the per-board date format of the date row and the card tab's date button
- `KbLongCardVars` / `long-card-height` — per-board height at which long cards are cut off until hovered (CSS variables on the board root)
- `KbGShortDate` / `kbg-deadline-label` — the date pill next to a Gantt deadline marker
- `KbRailLift` / `swimlane-rail-head` — the copy of a collapsed column's vertical title in the sticky header row
- `KbBlockIdChar` / `function H_()` — the micromark tokenizer for card block ids (`^id`)
- `openCard(` (in `KbGantt`) — Gantt double-click opens the card in the side pane
- `KbGanttDragOver` / `KbGanttDropEnd` / `dropTarget` / `kbLeaveTargets` — dropping board cards on the Gantt (ghost bar `kbg-drop-ghost`)
- `fitRows` / `kbg-row-empty` — empty Gantt rows down to the bottom of the pane
- `sorted(` (in `KbGantt`) / `kbg-sort-picker` — Gantt task order
- `KbNextDates` / `kbNextSync` / `next-pill` — next start and next deadline in the view header
- `KbHoldCutRef` / `kb-hold-cut` — long cards entered at the date row stay cut off
- `KbZfStandaloneFile` / `KbZfFileLink` / `KbZfAddressKey` — ZotFlow inbox cards for standalone attachments
- `KbLinkPane` / `triggerClickableToken` — links opened from a board go to a new tab
- `#P1` / `#P2` / `#P3` — priority parsing/projection
- `KbAddCardToCell` / `swimlane-segment` — + on a swimlane bar, per column
- `Due before` — search date filtering
- `MarkdownEditor` — embedded Live Preview editor integration
- `KbZf` — ZotFlow Evo integration (drops from the library browser, per-board collection inbox)
- `KbZfCardItem` / `KbZfTitleKey` / `KbZfReaderFiles` / `KbZfOpenInReader` / `KbZfRevealInLibrary` / `KbZfOpenStrip` / `KbZfTitleMenu` / `kb-zf-title` — the ZotFlow item title in the metadata header (click: reader, right click: reader, library, annotation strip)
- `item-open-reader` / `kbOpenReader` / `kb-has-open-reader` — the reader corner button on ZotFlow cards
- `KbTabFill` / `KbUseTabFill` — card tab: the text reaches the bottom of the tab (`--kb-tab-fill` min-height on `.cm-content`), so native drops below the last line land on it
- `KbHeadlessHost` / `KbHeadlessKeep` / `KbHeadlessHandOver` / `KbHeadlessEnsure` / `KbHeadlessRelease` — card tabs with the board closed: a headless stand-in for the board view keeps the state manager, writes the file, hands over to a board view that opens (6.28)
- `KbPresenceHub` / `KbPresenceAwareness` / `kanbanVitro` / `KbPresenceHeader` / `KbCardPresence` / `KbAvatarStack` — Relay presence: header stack, card markers, card tab avatars (6.28)
- `KbLaneContextMenu` — column menu on right click; `iR` shows the ⋯ button only on phones and tablets (6.28)
- `KbOpenBoardBeside` — card tab "Show board" with the board closed: the larger tab group beside the card tab (6.29)
- `KbMembersSetting` / `kb-member-relay` / `KbMemberLinks` / `KbMemberForUser` / `KbSearchMember` — members linked to Relay accounts; header avatar click searches `member:"Name"` (6.29)
- `KbMemberQuery` — `member:` terms in the board search (in `bb`) (6.29)
- `kbShowLink` / `KbStripLinkSyntax` / `KbPlainMetaText` / `KbNoAutolink` — "Show as link" per linked page metadata field
- `KbCollapse` / `KbUseCardCollapsed` / `KbSetCardsCollapsed` / `KbMigrateCollapse` — per-card collapse (block ids in `kb-collapsed`, 6.26.1)
- `KbSyncedViewKeys` / `KbSetBoardKey` / `kbSetQuiet` / `KbCarryViewKeys` / `KbViewStateFromFile` — view state stored in the board file (card, swimlane and column collapse, Gantt options)
- `KbGanttEncode` / `KbGanttApplySynced` / `kbPull` / `kbPush` — the Gantt options in `kb-gantt`
- `KbSafeEmit` — drag events that reach every listener
- `KbBoardMembers` / `KbMenuMemberItems` / `KbSetAssigneeById` / `is-member` (styles.css) — members in the menus and the member pill on the date row
- `KbCardView` / `KbFullEditor` / `KbOpenCardTab` — card tab (full card editor)
- `KbImportEvoSettings` / `KbRetireEvo` — one-time move from the old plugin id `kanban-evo`
- `KbReuseSplitLeaf` / `KbSizeSplitPane` — 450px card pane right of the board, reused
- `KbCardTextKey` / `kbResolveId` — finding the card tab's card again after a reload
- `KbPointerDown` / `KbMouseDown` / `KbDblClick` / `KbContextMenu` — double-click and right-click on a card that is not being edited (edit state taken at `pointerdown`, the pane opened on `dblclick`, because the drag hook's cancelled `pointerdown` suppresses `mousedown`)
- `KbHold` / `KbEndHold` / `KbHoldKey`, `KbFoldHoldMs` — the folded look held for the double-click window after a click starts editing a folded card (class `kb-fold-hold`)
- `KbMenuPriorityRow` — priority flags at the top of the card menu
- `KbCardMenuTop` / `KbMenuLaneItems` / `KbMoveCardToLaneById` / `KbRemoveDateRangeById` — first section of the card menu and the Gantt menu (id-resolved)
- `cardMenu` / `editCard` / `kbEditCard` — Gantt right-click menu; edit a card on the board from the Gantt
- `kanban-vitro-card` / `yo` — card tab icon / board icon
- `constructUI` — settings sections (plugin tab and board modal)
- `Card geometry (6.19)` (styles.css) — card padding, button row and side column sizes
- `swimlane-knockout` — fade of collapsed column titles behind swimlane bars
- `KbSel` / `KbMoveSelectedWith` — multi-select and group drop
- `KbOpenHeldMenu` — long-press menu on touch
- `KbFlag` — priority flags
- `metadata-header-style` / `KbMetaLinkMarkdown` — linked page metadata as card header, links in frontmatter values

## Why this is not yet TypeScript modules

The original upstream plugin is TypeScript/Preact, but the customized fork was developed from the installed compiled plugin. Reconstructing fake module boundaries would make the repository misleading and risk losing working behavior. The safe migration path is incremental:

1. keep `src/main.js` as the behavioral reference;
2. obtain/check out the original upstream TypeScript source;
3. port one subsystem at a time into modules;
4. compare behavior against this source snapshot after each port;
5. only remove the reconstructed source when the modular build is feature-equivalent.
