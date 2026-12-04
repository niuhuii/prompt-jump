# Changelog

## prompt-jump 0.3.4

### Changed, affects existing users

- **`tickRowPosition` now defaults to `above`.** The tick row is back above the prompt, where ticks can be clicked. Set it to `below` in `/config` for the read-only row in the status line under the prompt (0.3.2 layout). A value you set yourself is kept.
- **The row is just ticks.** The `10/12` label on the left and the `/jump /prev /next /ans` hint on the right are gone; where you are is the cyan tick, and the number shows in the preview.
- **The preview row is closed at rest (above).** It pops up when you point at a tick, and stays while the keyboard is on a tick (`ctrl+x tab`, arrows). That leaves one row above the prompt instead of two. Under the prompt (`below`) the preview row stays, since the pop-up needs a row to draw in.

## prompt-jump 0.3.3

### Changed, affects existing users

- **The button row is gone (`10/12  k: ‹  j: ›  a: Answer  l: List`).** Nothing is drawn above the prompt any more, except the picker that `/jump words` and `/marks` open. To jump, type `/jump 3`, `/prev`, `/next` or `/ans`; `/jump` opens the list.
- With `tickRowPosition` set to `above`, the ticks above the prompt are still clickable, and after `ctrl+x tab` the arrows walk them and Enter jumps. The `k` `j` `a` `l` buttons are gone there too; the right end of the tick row shows `/jump /prev /next /ans` instead, as it already did under the prompt.

## prompt-jump 0.3.2

### Changed, affects existing users

- **The tick row moved under the prompt (new setting `tickRowPosition`, default `below`).** The ticks and the preview row now sit in the status line under the input, below claude-hud, and the row above the prompt shrinks to one row of buttons (`11/12  k: ‹  j: ›  a: Answer  l: List`). Claude Code only lets plugins draw text in the status line, so **ticks under the prompt are read-only**: point at one to preview it, but it cannot be clicked and the keyboard cannot move onto it. To jump, use the buttons above the prompt (`k`, `j`, `a`, `l`) or `/jump`, `/prev`, `/next`, `/ans`. To get the clickable tick row back exactly as in 0.3.1, set `tickRowPosition` to `above` in `/config`.
- When claude-hud is tall, the status line has no rows to spare: the preview row is dropped first, then the ticks (the status line holds at most 5 rows, fewer on a short terminal, and claude-hud's lines count). Use a shorter claude-hud layout or `above`.

### New

- `/jump pane` and `/jump list` open the list, like `/jump` alone, so the list has a command that reads clearly now that the `l` button is not next to the ticks.
- Layouts are unchanged where they cannot scroll: on the main-screen layout neither position draws the tick row, as before.

## prompt-jump 0.3.1

### Fixed

- **Moving the pointer down the list no longer gets stuck on a card.** The card for the row you point at used to open right under that row, over the rows after it. A card counts as part of its row while the pointer is on it, so moving down landed on the card, the card stayed, and the next rows could not be pointed at. The card now sits below the list, or, when the list is longer than the pane, at the edge of the pane away from the row you point at: the bottom when you point in the upper half, the top when you point in the lower half. It never covers the row you point at or the rows next to it. In the short box above the prompt (narrow terminals) the one-line preview follows the same rule and now starts with the prompt's number.

### Changed

- **"No prompts" says which conversation.** `/jump` and the list's empty state now read "No prompts in this conversation yet": the tick row, the list and the commands only count the conversation they run in, so `/jump` typed in another window (another session) can say there are none while this window's tick row shows some.

### Changed, affects existing users

- **`autoOpenPane` now defaults to off.** The list no longer opens beside the chat when a session starts; the tick row above the prompt replaces it as the always-there navigation. Press `l` on the tick row or type `/jump` to open the list. If you want the old behaviour, turn `autoOpenPane` on in `/config`. A value you set yourself is kept.

### New

- **Tick row above the prompt** (fullscreen layout): one tick per prompt, taller for turns that did more work, red where a tool call failed, cyan where you are, a gap after a pause of more than 15 minutes. With more prompts than room, the part around where you are is drawn and the rest is counted (`‹24`, `23›`).
- **Preview row:** point at a tick, or move to it with the keyboard after `ctrl+x tab`, to see that prompt and the start of its answer. Click a tick or press Enter on it to jump.
- **Search reaches answers and file names.** The list's filter box, `/jump words` and its suggestions also match the start of each turn's answer and the names of the files it edited (`/jump tiles.tsx`). When a match is not visible in the row, the reason is shown: `file tiles.tsx`, `answer: …`, or the cut-off part of the prompt. Several matches still open the picker as before.
- **`/jump-help`:** why jumping cannot scroll on the main-screen layout, and the three ways to turn on the fullscreen layout (`/tui fullscreen`, `"tui": "fullscreen"` in settings, `CLAUDE_CODE_NO_FLICKER=1`). The first time a command cannot scroll because of the main-screen layout, its reply includes this explanation once.

### Changed

- **The list is redrawn:** no `[ ]` around rows, one row per prompt, short marks on the right (`±` files edited, `$` commands, `✗` failures), a bar, background and bold text for where you are, and a card with the prompt, the start of the answer and what the turn did when you point at a row. Times moved from every row to the section lines between pauses.
- The row above the prompt is now two rows (tick row and preview); its buttons are `k: ‹  j: ›  a: Answer  l: List`.
- The list asks for a 44-column pane when opened; a width you dragged it to still wins.

## prompt-jump 0.2.0 and compact-edits 0.1.0

First public release.
