# To-Do Tracker: Plan

## Goal
A simple web page that tracks tasks, their status and priority.

## Tech choice
- **Single `index.html`** with HTML, CSS and JavaScript inside
- **Vanilla JavaScript** (no framework, no build step, no libraries)
- **Browser `localStorage`** for saving (no backend or database), with an in-memory fallback

**Why:** opens by double-click, nothing to install.
**Trade-off:** data stays in one browser on one device (no sync).

## Data model
Each item (all fields always present after `normalize()`):
- `task` (text)
- `status` (**To Do**, **In Progress**, **Waiting**, **Done**). `STATUSES = ["To Do","In Progress","Waiting","Done"]`: Waiting sits before Done so the dropdown reads in workflow order. Waiting counts as Active (only Done is Completed).
- `priority` (**Low**, **Med**, **Hi**; default Med)
- `subtasks`: `[{ text, done }]` (default `[]`)
- `tags`: `string[]` (default `[]`)
- `repeat`: `""` | `"daily"` | `"weekly"` | `"monthly"` (default `""`)
- `notes`: text (default `""`)
- `spawned`: boolean (default `false`). Internal flag: this recurring task already created its next copy. Exported in backups, never shown.

- `due`: `""` or a `YYYY-MM-DD` local calendar date (default `""`). **(v6)**
- `estimate`: integer minutes, `0` = none, otherwise 1..1440 (default `0`). **(v6)**
- `assignee`: free text, `""` = unassigned, max 40 chars (default `""`). **(v6)**
- `followUp`: `""` or `YYYY-MM-DD` (default `""`). **(v6)**

Storage keys: `todo-tracker-items` (array of items), `todo-tracker-theme` (`"light"` | `"dark"`; absent = follow system), and **(v6)** `todo-tracker-capacity` (daily capacity in hours, number as string, default 6) and `todo-tracker-view` (`"all"` | `"today"`, default `"all"`). Theme, capacity and view are device/UI preferences and are NOT part of backups (export/import only carry the items array; importing never changes capacity or view).

### normalize() rules (single entry point for load AND import)
Existing rules stay (reject non-string/blank `task`; bad `status` -> To Do; bad `priority` -> Med; leftover `due`/`start` dropped by building a fresh object). Added, each field tolerant of missing/wrong types:
- `subtasks`: if not an array -> `[]`. Keep entries that are objects with a string `text` that is non-blank after trim; `text` trimmed (max 200 chars); `done = (done === true)`. Build new objects (never reuse input ones). Max 100 steps.
- `tags`: if not an array -> `[]`. For each string: lowercase, trim, strip leading `#`s, whitespace runs -> `-`, cut to 30 chars; drop empties; dedupe keeping first; max 10 tags. One shared `normTag(s)` is used by normalize and the tag editor.
- `repeat`: must be in `REPEATS = ["", "daily", "weekly", "monthly"]`, else `""`.
- `notes`: string else `""`; max 2000 chars.
- `spawned`: `it.spawned === true`.
v6 additions (still built into the fresh object; the old "leftover `due` is dropped" behaviour is replaced by validation):
- `due`, `followUp`: must be a string matching `/^\d{4}-\d{2}-\d{2}$/` AND be a real calendar date (`isRealDate(s)`: parse y/m/d, build `Date.UTC(y, m-1, d)`, and check its UTC year/month/day equal the input, so `2026-02-30` and `2026-13-01` fail) AND within `2000-01-01..2100-12-31`. Anything else (numbers, `"2026-2-3"`, timestamps with a time part, `null`) -> `""`. No guessing or repair of near-misses. A legacy `start` field is still dropped (no start-date field exists).
- `estimate`: only a finite `number` is accepted (strings such as `"30"` -> `0`); `Math.round`, then if `< 1` -> `0`, if `> 1440` -> `1440` (24h cap).
- `assignee`: string, whitespace runs collapsed to one space, trimmed, cut to 40 chars; non-string -> `""`. Case is kept as typed. People are grouped case-insensitively (`personKey = name.toLowerCase()`); the display spelling is the first one seen in `items` order. The assignee input in the panel adopts the existing spelling when the typed name matches a known person case-insensitively (a `<datalist>` of known names also suggests them).
- `status`: `"Waiting"` is now valid. A backup containing Waiting opened in an older build coerces it to To Do (accepted, same as other new fields being lost).
- Old data/backups with none of the new fields load with defaults and need no migration. Recurring tasks saved before v6 simply have `due: ""`.
- Not normalized away: a `followUp` or `due` on a Done task is kept (hidden from badge logic, see feature 17/19).

### Date handling (v6, shared helpers; all pure and defined as top-level `function`s so a tester can call or override them from the console)
- Dates are plain `YYYY-MM-DD` strings in the user's LOCAL calendar. Never use `toISOString()`/UTC for "today" (it flips the date near midnight). `todayStr()` builds the string from `new Date()` with `getFullYear/getMonth/getDate`. The existing export filename also switches from `toISOString().slice(0,10)` to `todayStr()`.
- Comparison is plain string comparison (`a < b`), valid because the format is zero-padded.
- Arithmetic is done on the calendar, never by adding 24h of milliseconds, so DST changes (23h/25h days) cannot shift a date: `addDays(s, n)` = `new Date(Date.UTC(y, m-1, d+n))` formatted with the `getUTC*` getters. `addMonths(s, k)` = target month `y*12+(m-1)+k`, day = `min(d, lastDayOfThatMonth)` (Jan 31 +1 month = Feb 28/29; Aug 31 +1 = Sep 30). `daysBetween(a, b)` = difference of the two `Date.UTC` values / 86400000 (exact integer).
- `fmtDate(s)` for display uses `new Date(y, m-1, d).toLocaleDateString(undefined, { month: "short", day: "numeric" })` (adds the year if it is not the current year). Display only, never parsed back.
- **What "today" means:** a cached `currentDay` string. `render()` begins by refreshing it (`currentDay = todayStr()`), so every render is correct. A `checkDay()` function compares `todayStr()` with `currentDay` and, if it changed, calls `queueRender()`. It runs on `visibilitychange` (when the page becomes visible), on window `focus`, and on a 60-second `setInterval`. `checkDay()` skips the forced re-render while a text/number/date/textarea field inside the app has focus (it would destroy the field being typed in); the next render or the next 60s tick catches up. Badges, Today membership, the planned-time banner and the overdue colours all derive from `currentDay` at render time, so nothing stale is stored.

### Storage wrapper
A tiny `store` object (defined in a first `<script>` in `<head>` so the theme can be applied before first paint) wraps `localStorage`:
- On start, test `setItem/removeItem` of a probe key inside try/catch. `store.persistent` records the result.
- `store.get(k)` and `store.set(k, v)` always also use an in-memory object. If any `localStorage` call throws (blocked on `file://`, private mode, quota), set `persistent = false` and continue from memory.
- `load` is `normalizeAll(JSON.parse(store.get(KEY)))` inside try/catch (bad JSON -> `[]`). `save()` is `store.set(KEY, JSON.stringify(items))` and never throws.
- When `persistent` is false, show a small notice (`role="status"`) under the title: "Storage unavailable: tasks last only until this tab closes." The app is fully usable otherwise.

## Features
1. Add a task with a priority (starts as To Do)
2. Change a task's status or priority with dropdowns
3. Delete a task
4. **Active section:** tasks not Done, sorted Hi, Med, Low
5. **Completed section:** Done tasks; changing status back moves them to Active
6. Tasks persist across page reloads
7. Edit task text: double-click it (or focus it and press Enter/F2), Enter/blur saves, Escape cancels
8. Undo (6-second toast) after deleting a task, clearing completed, importing, deleting a step, or completing a recurring task
9. "Clear completed" button
10. Search box and priority filter; section headers show counts ("Active (2 of 7)" while filtering)
11. Export/import all tasks as a JSON backup (import validates, asks before replacing)
12. **Details panel + subtasks.** Each row has a toggle button "Details" (`aria-expanded`, `aria-controls`) with a progress badge such as `2/5` when it has steps. It expands a full-width panel under the row containing, in order: steps checklist (checkbox, text, delete button, and an "Add step" input where Enter adds), tags input, Repeat select, Notes textarea. Expanded rows are tracked in a `WeakSet` of item objects (UI state, not saved) so they survive `render()`. Checking/adding/deleting a step is a mutation: `save(); render()`. Deleting a step shows an undo toast that re-inserts it at its index. Completing a task does not require completing steps.
13. **Tags.** Free-form labels shown as chips (`#work`) in the row. Edited in the panel's tags input (separate with commas or spaces, `#` optional); committed on `change`/blur through `normTag`. Clicking a chip sets the tag filter. A "All tags" dropdown beside the priority filter lists the sorted union of tags across ALL tasks; it combines with search and priority by AND. Search also matches tag text. If the selected tag no longer exists after a mutation, the filter resets to All. Counts ("2 of 7") account for all three filters. The dropdown is rebuilt in `render()` preserving the selection.
14. **Dark mode.** All colors move to CSS variables on `:root`; `:root[data-theme="dark"]` overrides them and `color-scheme` is set so native controls follow. A header button cycles Auto -> Light -> Dark (label "Theme: Auto/Light/Dark", `aria-label` states the current mode). Auto follows `prefers-color-scheme` and reacts live to system changes; Light/Dark is stored in `todo-tracker-theme`; Auto removes the key. Priority selects use variables (`--hi-bg/--hi-fg/--hi-border`, same for Med, Low) with explicit text color; dark values are deep tint backgrounds with light text (e.g. Hi `#7f1d1d`/`#fecaca`, Med `#78350f`/`#fde68a`, Low `#14532d`/`#bbf7d0`), at least 4.5:1 contrast. The toast, chips, completed-strikethrough text and borders also use variables.
15. **Keyboard + accessibility.**
    - Global `keydown` on `document`, ignored when Ctrl/Meta/Alt is held. `/` focuses search, `n` focuses the add box (both `preventDefault`, so the key is not typed). They do nothing when the target is `input`, `select`, `textarea` or contenteditable.
    - `Esc` (works inside inputs, except the inline task editor, whose own Escape handler wins; skip when `e.defaultPrevented`): blur the active field first (so pending `change` commits), then (a) if any details panel is open, close all and return focus to that row's toggle; else (b) if search is non-empty, clear it and re-render. Pressing Esc in the search box clears it even if panels are open.
    - Visible focus: `:focus-visible { outline: 2px solid var(--focus); outline-offset: 2px }` on all controls.
    - Labels: every control gets an `aria-label` that names its task (e.g. `Priority for "Buy milk"`, `Delete task "Buy milk"`, `Mark step done: ...`, `Filter by tag work`). Replace `title`-only hints. Task text span gets `tabindex="0"` and an `aria-label` "Edit task: ...". Sections: `<ul aria-labelledby>` on the headings.
    - Toast: stays in the DOM with `role="status" aria-live="polite" aria-atomic="true"`; hidden with `visibility`/opacity (not `display:none`, which can suppress announcements); message text is set after the toast becomes visible.
    - After any `render()` triggered from a keyboard action, focus is restored via a `pendingFocus = { item, kind }` hint consumed at the end of `render()` through the `rowRefs` map built by `makeRow` (kinds: `task`, `prio`, `status`, `toggle`, `step-N`, `step-input`, `tags`, `repeat`; notes saves without re-render), so typing steps in sequence or toggling a checkbox does not lose focus.
16. **Recurring tasks + notes.**
    - `repeat` is chosen in the panel; the row shows chip `↻ weekly`. `notes` is plain text (rendered with `textContent`, never HTML); a small "notes" marker shows in the row when non-empty. (v5: no dates, labels only. **v6: recurring tasks get real dates, see feature 17.**)
    - All status changes go through one `setStatus(item, value)` function. If the status changes to Done, `item.repeat !== ""` and `item.spawned` is false: build a copy (same task, priority, tags (new array), repeat, notes; subtasks copied with `done:false`; status To Do; `spawned:false`), push it to the end of `items`, and set `item.spawned = true`. The original stays in Completed.
    - **No duplicate spawn:** `spawned` is sticky. Done -> To Do -> Done never spawns again. Consequence (accepted): reopening a completed recurring task leaves two active copies; the user can delete either. Changing `repeat` on an already Done task does nothing until a new transition; clearing `repeat` back to "" and re-setting keeps `spawned` as is.
    - **Undo:** a spawn shows toast "Done. Next repeat added." with Undo, which restores the previous status, sets `spawned = false`, and removes the copy via `items.indexOf(copy)` (skip if already deleted). Marking a non-recurring task Done shows no toast. A newer toast replaces an older one (existing single-slot behaviour), so undo only covers the most recent action. Delete-undo and clear-completed-undo still restore the same objects, `spawned` included. Import undo restores the previous array.

17. **Due dates + Today view (v6).**
    - **Where to set:** add form gets a date input (`aria-label="Due date"`, optional, `min=2000-01-01 max=2100-12-31`). The Details panel gets a "Due date" date input (`Due date for "task"`) with the browser's own clear control. Panel order becomes: Steps, Tags, Repeat, Due date, Estimate, Assigned to + Follow-up date (two-column grid), Notes. Commit on `change` (`item.due = value`, `save()`, `queueRender()`, focus kind `due`). Empty value clears. A value outside the range (the browser can hand back e.g. a 6-digit year) is rejected: input gets `aria-invalid`, hint text "Use a date between 2000 and 2100.", nothing saved.
    - **Row badges** (in the `.meta` line, first; only for non-Done tasks; text always carries the meaning, colour is extra): `due < today` -> red "Overdue Nd" (N = `daysBetween`, "Overdue 1d"); `due == today` -> amber "Due today"; `due == today+1` -> "Due tomorrow" (neutral); later -> muted "Due Dec 24". Done tasks show a plain muted "Due Dec 24" with no overdue colour. The `.meta` hidden-check includes the new fields. New CSS variables `--over-bg/-fg/-border` (light and dark, >= 4.5:1) and `--soon-*` reuse the Med colours.
    - **View switcher:** a `role="group" aria-label="View"` with two static buttons "All" and "Today", `aria-pressed` reflecting the active one (toggle buttons, not tabs; Tab/Enter/Space only). Stored in `todo-tracker-view`. Placed between the add form and the filters. Shortcut: `t` toggles All/Today (same field/modifier guards as `/` and `n`). The buttons are not rebuilt on render, so focus stays on them.
    - **Today view contents** = non-Done tasks where ANY of: `due != "" && due <= today` (overdue and due today); `status === "In Progress"`; `followUp != "" && followUp <= today` (feature 19). Waiting without a due/followUp date is not in Today. Sort: priority rank, then `due` ascending (empty due last), then original `items` order (stable). Today shows ONLY this one list: the Completed section, its heading and Clear completed are hidden (no completion timestamps exist, so "done today" cannot be known). Heading reads "Today (n)"; with any filter active "Today (shown of members)", where members is the view membership before search/priority/tag/person filters. Empty text: "Nothing due today." (no filters) or "No matching tasks." (filters hiding everything). The All view is unchanged (priority sort only).
    - **Filters in Today:** search, priority, tag, person all still apply by AND on top of membership. They do NOT change the planned-time total (feature 18), which is always computed from full membership, so hiding rows never hides workload.
    - **Add while in Today view:** if the due input is empty, the new task gets `due = today` so it does not vanish. (Otherwise the date typed is used. In All view an empty due stays empty.) After adding, the add form's due and estimate reset.
    - **Recurring tasks with real dates** (replaces the label-only behaviour). Step: daily = +1 day, weekly = +7 days, monthly = +1 calendar month. In `setStatus`, when the spawn happens, `copy.due = nextDue(item.due, item.repeat, currentDay)`:
      - If the old `due` is empty: `copy.due = today + 1 step` (a recurring task always gets a real date from its first completion).
      - Otherwise take occurrence k=1: `advance(oldDue, k steps)`; while that is `<= today`, k++ (cap 1000 iterations, then fall back to `today + 1 step`). This keeps the cadence (a weekly Monday task stays on Mondays, even if completed late on Wednesday: the copy is due next Monday) and never creates a copy that is already overdue. Completing early gives `oldDue + 1 step` (may be more than a step from today, that is intended). Monthly advances from the ORIGINAL date each iteration (`addMonths(oldDue, k)`) so Jan 31 -> Feb 28 -> Mar 31 does not drift to the 28th.
      - Copy also copies `estimate` and `assignee`; `followUp` is cleared (`""`); status is always To Do (even if the original was Waiting).
      - Undo of the spawn is unchanged (removes the copy, restores previous status, `spawned=false`); the original's `due` is never modified.
    - **Undo:** due edits in the panel/add form are plain edits (no toast), like notes and tags.
    - **Accessibility:** every date input has a task-naming `aria-label`; badges are plain text spans (no hidden meaning); the group's `aria-pressed` is the state announcement.
18. **Time estimates + daily capacity (v6).**
    - **Estimate input:** Details panel "Estimate" select `Estimate for "task"` with options None, 15m, 30m, 1h, 2h, 4h, Custom... . If the stored minutes match a preset it is selected; any other value shows "Custom..." selected plus a number input (`aria-label` `Custom estimate in minutes for "task"`, `min=1 max=1440 step=1`, shown only for Custom). Choosing a preset sets minutes at once; choosing Custom reveals the number input and focuses it (no change until a value is committed). Custom commits on `change`/Enter: empty or `0` -> none; non-integer rounds; `> 1440` -> 1440 with hint "Max 24h (1440 minutes)."; negative or NaN -> rejected with `aria-invalid`, hint "Enter minutes from 1 to 1440." The add form gets a compact estimate select (None + the five presets, no custom) before the Add button.
    - **Display:** `fmtDur(min)`: `< 60` -> `45m`; whole hours -> `2h`; otherwise `1h 30m`. Row shows a chip "⏱ 1h 30m" when `estimate > 0`.
    - **Capacity:** stored in `todo-tracker-capacity`, hours, valid 0.5..24 in 0.5 steps, default 6. Parsed with `Number`, rounded to the nearest 0.5, clamped; anything unparsable -> 6. UI: a number input "Daily capacity (hours)" (`aria-label="Daily capacity in hours"`, `step=0.5 min=0.5 max=24`) inside the plan bar, visible only in Today view. Commits on `change`; an invalid entry reverts to the stored value. Not part of backups (device preference, like theme).
    - **Plan bar** (static elements above the Today list, hidden in All view): `#plan` text "Planned 5h 30m of 6h". Planned = sum of `estimate` over ALL Today-view members (all are non-Done by definition). Tasks without an estimate count as 0; when there are N such tasks the bar appends " (N without an estimate counted as 0)" so the total is never silently low. Capacity text uses `fmtDur(capacity*60)`. Text is updated only if it changed, so screen readers are not re-announced on every render. `#plan` has `tabindex="-1"` and `role="status"`.
    - **Overbooked banner:** when `planned > capacity*60`, `#overbooked` shows "Overbooked by 1h 30m." plus a button "Push lowest priority to tomorrow". Same `role="status"` pattern; never `alert`.
    - **Push algorithm (deterministic):** `excess = planned - capacityMinutes`.
      1. Candidates must (a) have `due != "" && due <= today`, (b) NOT be In Progress, (c) NOT have `followUp <= today` (b and c would keep them in Today anyway), (d) have `estimate > 0` (pushing a 0-minute task does not help), (e) have priority Med or Low. High priority tasks are never auto-pushed.
      2. Order candidates: priority Low before Med; then larger `estimate` first (fewest tasks moved); then later `due` first (least overdue); then later `items` index first. Fully deterministic.
      3. Walk the list accumulating tasks until the accumulated estimate `>= excess`.
      4. Prune pass: walk the chosen set in reverse selection order and drop any task whose removal still leaves accumulated `>= excess`. The result is a small set that fits; ties and order depend only on the data.
      5. For each chosen task set `due = today + 1` (not "+1 from old due": an overdue task +1 day would still be in Today and the push would do nothing; for tasks due today it is identical to +1 day).
      6. `save(); render()`; toast "Pushed N task(s) to tomorrow." with Undo, which restores each task's previous `due` (a saved `{item, oldDue}` list; skips items that were deleted since). Single-slot toast rules apply.
      7. If the candidates are not enough, push all of them, and the toast reads "Pushed N task(s) to tomorrow. Still overbooked by Xh Ym (the rest are High priority, In Progress or follow-ups)." If there are no candidates at all, the button is not rendered and the banner reads "Overbooked by Xh Ym. Nothing can be pushed automatically."
    - **Focus after push:** `#plan` receives focus (the button that had focus disappears if the day now fits).
    - **Capacity edge cases:** capacity change re-renders the plan bar immediately; an estimate edit made in Details re-renders via `queueRender()` so the total updates; a planned total of exactly the capacity is NOT overbooked (strict `>`).
19. **Delegation / waiting on (v6).**
    - **Fields:** `assignee` text input in the Details panel (`Assigned to for "task"`, `maxLength=40`, `list="people-list"`, a single shared `<datalist id="people-list">` rebuilt in `render()` from the union of assignees across ALL tasks, using `textContent`), and a `followUp` date input (`Follow-up date for "task"`, same range rules as `due`). Commit on `change`/Enter with the same `queueRender()` pattern and focus kinds `assignee`, `followUp`. The status select gains "Waiting".
    - **Row display:** chip "→ Dana" (`textContent`, full name in `aria-label` "Assigned to Dana") in `.meta`. Follow-up badge (non-Done only): `followUp <= today` -> highlighted "follow up" (adds " Nd late" when overdue: "follow up 2d late"); `followUp > today` -> muted "follow up Dec 15". Waiting status itself needs no badge (the status select shows it).
    - **Today membership:** see feature 17; a task with `followUp <= today` is in Today regardless of status except Done, and carries the "follow up" badge there. Clearing/changing the follow-up date or marking the task Done removes it. Nothing auto-changes the status or date.
    - **Person filter:** a "All people" dropdown (`aria-label="Filter by person"`) beside the tag filter, built in `render()` like the tag dropdown: options = distinct assignees across ALL tasks (including Done) by `personKey`, sorted with `localeCompare` ignoring case, labelled with the first-seen spelling, plus "Unassigned" (always last, only shown if at least one task has no assignee and at least one person exists). Option values are `p:<personKey>` and `none`. The selection combines with search, priority and tag by AND. If the selected person no longer exists after a mutation it resets to All. Search text also matches the assignee.
    - **Counts:** "Active (2 of 7)", "Today (2 of 5)" etc. treat the person filter like the other three (`filtering` is true if any of the four is set).
    - **Per-person summary (cheap, included):** a line `#people-sum` under the filters, rendered only when at least one assignee exists: buttons like "Dana: 3 open" (non-Done tasks for that person across ALL tasks, ignoring other filters), ordered by open count descending then name, max 8 shown, remaining summarised as plain text "+N more". Clicking sets the person filter; `aria-label` "Filter by person Dana, 3 open". People with 0 open are omitted. If `aria-pressed`-style state is wanted, the active person gets `aria-pressed="true"`.
    - **Spawn/Waiting rules:** only a transition INTO Done spawns; Waiting <-> others never does. Waiting is a normal Active status for sorting, counting and the Active section. A completed task's `assignee` is copied to the spawned copy; `followUp` is not.
    - **Filters hiding items:** because the person filter, tag filter and priority filter all hide rows, the headings always show "(shown of total)" while any is active, and the Today plan total ignores them (feature 18).

**Export/import (v6):** items now carry 12 fields (the original 8 plus `due`, `estimate`, `assignee`, `followUp`). Older backups import with defaults. Capacity and view are not exported. Undo for import restores the previous array as before.

Out of scope: start dates (only `due` and `followUp` exist; legacy `start` is dropped), drag reordering, `#tag` parsing from the add box, editing a step's text, reordering steps, time-of-day, calendar views, completion timestamps, notifications/reminders, multi-user sync of assignees. (Due dates, follow-up dates, estimates and recurrence dates are IN scope as of v6.)

## Implementation steps
Order chosen so each step touches a separate region of the one file and earlier steps never need rework.
1. **Storage wrapper:** head `<script>` with `store`, notice element; switch load/save/theme to it.
2. **CSS variables + theme:** replace hard-coded colors with variables, add dark block, `color-scheme`, theme button, system listener. No behavior change otherwise; verify light looks identical.
3. **Data model:** `REPEATS`, `normTag`, extend `normalize()`; update add form to create full items (`subtasks: [], tags: [], repeat: "", notes: "", spawned: false`).
4. **Render infrastructure:** `pendingFocus`, `expanded` WeakSet, details toggle button and empty panel in `makeRow`, `setStatus`.
5. **Subtasks:** panel checklist, add-step input, progress badge, delete with undo.
6. **Tags:** chips, tags input, tag filter dropdown, chip click, search-includes-tags, count logic.
7. **Notes + repeat + spawning:** textarea, Repeat select, `setStatus` spawn and undo toast.
8. **Accessibility + shortcuts:** aria-labels, focus styles, keyboard edit entry, toast live region, global keydown.
9. **Verify:** run the manual checklist below in Chrome via `file://` and with storage blocked; then update CLAUDE.md (data shape, enums, spawn rule) and Status.

### v6 implementation steps (continue numbering; each step leaves the app working)
10. **Date helpers + data model:** `isRealDate`, `todayStr`, `addDays`, `addMonths`, `daysBetween`, `fmtDate`, `fmtDur`, `nextDue`, `currentDay`; add `Waiting` to `STATUSES`; extend `normalize()` (`due`, `estimate`, `assignee`, `followUp`); add defaults to the add form's item literal and to the spawn copy; switch the export filename to `todayStr()`. No UI yet.
11. **Row display + panel fields:** meta badges/chips (due, follow-up, estimate, assignee), panel inputs for due, estimate (select + custom), assignee (+ shared datalist), follow-up, `refs` kinds, `.meta` hidden check, CSS variables `--over-*`, `--soon-*` in light and dark.
12. **Recurring dates:** `setStatus` uses `nextDue`; copy `estimate`/`assignee`, clear `followUp`.
13. **Person filter + summary:** `fperson` dropdown, `people-sum` line, search matches assignee, `filtering` includes the person filter, reset when the person vanishes.
14. **View switcher + Today list:** buttons, `todo-tracker-view`, membership/sort, hide Completed in Today, headings and empty texts, add-in-Today defaults due=today, `t` shortcut.
15. **Plan bar, capacity, push:** `#plan`, `#overbooked`, capacity input and storage key, push algorithm, undo, focus.
16. **Midnight rollover:** `currentDay` refresh in `render()`, `checkDay()` on `visibilitychange`, `focus`, 60s interval, skip while typing.
17. **Verify** with the v6 checklist (items 36+), then update CLAUDE.md (new fields, STATUSES order, view/capacity keys, date helpers, spawn dates) and README.md (features, shortcuts, limitations: no more "no dates").

Testing hooks (no clock change needed): `todayStr` is a global function, so the console can run `todayStr = () => "2026-12-11"; checkDay();` to simulate midnight, and helpers such as `addMonths("2026-01-31", 1)` can be called directly.

## Manual test checklist
**Tested by an agent** in a browser pane where reload/persistence and OS dark-mode emulation could NOT be exercised (v6 additionally: real midnight rollover, real file download and OS timezone; also reload persistence of due/estimate/assignee/capacity/view). The user should verify these by hand: (a) reload persistence (items 5, 7, 10, 15, 29, 33), (b) a real file download for Export, (c) `prefers-color-scheme: dark` in Auto mode (items 14, 17), (d) the Ctrl/Meta shortcut guard (item 20). Everything else was exercised by the agent.

Setup: start with empty storage unless stated. "Reload" means F5.

**Storage / compatibility**
1. In DevTools console set `localStorage["todo-tracker-items"]='[{"task":"Old","status":"Done"},{"task":"Older","priority":"Hi","due":"2020-01-01"}]'`, reload. Both tasks show; "Old" is Med in Completed; "Older" is Hi in Active; no errors; open Details on each: no steps, tags, repeat, notes. (v6: "Older" now keeps `due` 2020-01-01 and shows a red "Overdue" badge; "Old" has no due. The other panel fields are empty.)
2. Import an old-format backup (array of `{task,status,priority}`): confirm dialog, tasks load with defaults. Export, open the file: every item has all fields (8 in v5, 12 in v6).
3. Hand-edit a backup: `tags:["#Work"," work ","Home Office",5]`, `subtasks:[{"text":" a ","done":"yes"},{"text":""},7]`, `repeat:"yearly"`, `notes:42`. Import: tags show `work`, `home-office`; one step "a" unchecked; repeat none; notes empty.
4. Load the page with storage blocked (open in a sandboxed iframe or a browser profile blocking all site data). Page works, notice "Storage unavailable..." shows, add/edit/delete all work, reload loses data.
5. With storage working, no notice appears; add a task, reload: it persists.

**Subtasks**
6. Click Details on a task: panel opens, toggle has `aria-expanded="true"`. Add steps "a","b","c" using Enter only: focus stays in the Add step input; badge reads `0/3`.
7. Check "a" and "b": badge `2/3`; reload: still `2/3`; panel is closed after reload (UI state not saved).
8. Delete step "b": badge `1/2`, toast appears; Undo restores "b" in its original position, checked state intact.
9. Mark the task Done with unfinished steps: allowed, badge remains in Completed.

**Tags**
10. In tags input type `#Work, home work` and press Tab: chips `#work`, `#home`; a second `work` is not duplicated. Reload: chips persist.
11. Tag dropdown lists `home`, `work` alphabetically. Select `work`: only tagged tasks show; header reads "Active (1 of N)".
12. With tag `work` selected also type a search term and pick a priority: results are the AND of all three. Searching `home` (no tag filter) finds tasks tagged home.
13. Click a chip: tag filter changes to that tag. Remove the last `work` tag from its task while filtered on `work`: filter resets to All tags.

**Dark mode**
14. With OS in light mode, page is light and button reads "Theme: Auto". Switch OS to dark with page open: page turns dark without reload.
15. Click the button to Light, then Dark: each persists after reload and overrides OS. `localStorage["todo-tracker-theme"]` is `light`/`dark`; back to Auto removes it.
16. In dark, check Hi/Med/Low selects, chips, toast, details panel, Completed strikethrough, input borders: all text readable, no white boxes. (Optional: DevTools contrast checker >= 4.5:1 on the three selects.)
17. Hard reload in dark: no white flash before the dark theme applies.

**Keyboard / accessibility**
18. Click on page background, press `/`: search focused and no "/" typed. Press `n`: add box focused, no "n" typed.
19. In the add box type `n` and `/`: characters are typed normally. Same in search, in a notes textarea, with a select focused.
20. Ctrl+N / Ctrl+/ are not intercepted by the app.
21. Type text in search, press Esc: search clears and list returns. Open two Details panels, press Esc outside inputs: both close, focus lands on a toggle. With a panel open and text in search (search focused), the first Esc clears search only; a second Esc closes the panel.
22. Double-click task text, press Esc: edit cancelled. Tab to a task text, press Enter: editor opens; Enter saves and focus returns to the text.
23. Tab through the whole page: every control shows a visible focus ring, in light and dark. Order is logical.
24. With a screen reader or the accessibility tree (DevTools): every button/select/checkbox has a name that includes its task; toast has `role=status`, `aria-live=polite`; deleting a task changes the toast text.

**Recurring + notes**
25. Add "Water plants", open Details, Repeat = weekly, notes "front room", tags `home`, steps "fill can"(checked), "water". Chip `↻ weekly` shows.
26. Set status Done: original appears in Completed; a new "Water plants" appears in Active with status To Do, same priority, tag, repeat, notes, and both steps unchecked. Toast "Done. Next repeat added." shown.
27. Click Undo within 6s: new copy is gone, original back in Active with its previous status, steps still as before.
28. Mark Done again (toast again, new copy created), then set the original to To Do and again to Done: no additional copy is created (Active ends with the earlier copy plus the reopened original, nothing new).
29. Delete the copy, reload, set the original (Done) to To Do and back to Done: still no new copy (`spawned` persisted).
30. Mark the new copy Done: it spawns its own next copy (chain continues).
31. Set Repeat to none on a task and mark Done: no copy, no toast. A non-recurring task Done: no toast.
32. Export then import after step 26: copy/original counts identical; undo on import returns to the previous state; completed original still does not respawn when re-toggled.
33. Notes with `<b>x</b>` render as literal text. Notes survive reload and export.

**Regression**
34. Add, change priority/status, delete + undo, Clear completed + undo, edit text, search, priority filter, reload: all behave as before, and counts read correctly with each filter combination.
35. Delete a task that has steps/tags, undo: restored in the same position with steps/tags/notes intact.

### v6 checklist (continues the numbering; use the console hooks above for dates, and note "today" in each step is the real current date)
**Storage / compatibility**
36. Console: `localStorage["todo-tracker-items"]='[{"task":"A","due":"2026-02-30"},{"task":"B","due":"2026-13-01"},{"task":"C","due":"1999-12-31"},{"task":"D","due":20260101},{"task":"E","due":"2026-5-1"},{"task":"F","estimate":"30"},{"task":"G","estimate":99999},{"task":"H","estimate":0.4},{"task":"I","assignee":"  Dana   Lee  ","followUp":"2026-02-29"},{"task":"J","status":"Waiting"},{"task":"K","status":"Blocked"}]'`, reload. A-E have no due (no badge, empty date input); F no estimate; G shows 24h; H none; I shows assignee "Dana Lee", no follow-up (invalid date); J is Waiting and Active; K is To Do. No console errors.
37. Export, open the file: all items have 12 fields, `due`/`followUp` are strings, `estimate` a number. Import it back: identical. Import an old v5 backup: loads with defaults. Capacity and view are NOT in the file.

**Due dates + badges**
38. Add "Pay tax" with a due date of yesterday, "Board prep" due today, "Call bank" due tomorrow, "Plan trip" due in 10 days, using the add form's date input. Badges: red "Overdue 1d", amber "Due today", "Due tomorrow", muted "Due <date>". Text is readable in light and dark.
39. Open Details on "Pay tax", clear the date with the input's clear control: badge disappears and it survives reload. Type a date in the panel by keyboard only; Tab away: saved, focus is not lost.
40. Mark an overdue task Done: it moves to Completed with a plain muted "Due ..." badge (no red).

**Today view**
41. Click "Today" (button shows `aria-pressed="true"`; "All" false). Press `t` with focus on the page background: toggles back to All; `t` typed in the search box is just typed. Reload while in Today: stays in Today (key `todo-tracker-view`).
42. Setup: tasks A (Low, due yesterday), B (Hi, due today), C (Med, due today), D (Med, In Progress, no due), E (Hi, due tomorrow), F (Med, Waiting, followUp today, no due), G (Med, To Do, no due), H (Done, due yesterday). Today shows B, C(due today), A, D, F but not E, G, H. Order: Hi first (B), then Med by due ascending with no due last (C, then D and F in add order... check: C due today, then D, F with empty due), then Low (A). Completed section, its heading and Clear completed are hidden; heading reads "Today (5)".
43. In Today view with no matching tasks (mark all non-In-Progress items Done, move the In Progress item to To Do): text "Nothing due today." Add a priority filter that hides everything: text "No matching tasks." and the heading reads "(0 of N)".
44. In Today view add a task "Quick" with the due input empty: it appears in Today with "Due today". Add one with tomorrow's date: it does not appear (verify it in All). In All view add a task with no date: no due badge.
45. Combine filters in Today: search, priority, tag and person each reduce the list by AND; the planned total (below) does not change when filters hide rows.

**Recurring dates**
46. Weekly task due in 3 days: mark Done: copy due is old due + 7 days. Undo: copy removed, original status restored, original due unchanged.
47. Weekly task due 10 days ago (so several cycles behind): Done: copy is the first date on the original weekday strictly after today (same weekday as the old due), not overdue. Daily task due 5 days ago: copy due tomorrow. Daily task due today: due tomorrow. Daily due tomorrow completed early: due the day after tomorrow.
48. Recurring task with NO due date: Done: copy due = today + step (tomorrow / +7 / +1 month).
49. Monthly task due Jan 31 (set the date by keyboard; with `todayStr` overridden to Jan 31 if needed): Done -> copy due Feb 28 (29 in a leap year). Completing that copy gives Mar 28 (each spawn advances from its own due; the clamp drift is a documented limitation). Console `addMonths("2026-01-31",2)` returns `2026-03-31`.
50. Console date helpers: `addDays("2026-03-07",1)` and `addDays("2026-11-01",1)` (US DST days) and `addDays("2026-12-31",1)` return `2026-03-08`, `2026-11-02`, `2027-01-01`. `daysBetween("2026-03-01","2026-03-31")` is 30. With the OS timezone set to a UTC-negative zone and the clock at 20:00 local, the app's "today" is the local date, not tomorrow's UTC date (export filename too).
51. The spawn copy keeps `estimate` and `assignee`, has no follow-up, status To Do even if the original was Waiting.

**Midnight rollover**
52. With a task due tomorrow and the page open, run `todayStr = () => addDays(currentDay, 1); checkDay();` (a text field must NOT be focused). The task's badge becomes "Due today" and Today membership updates without reload. Focus a text field first and repeat: the field is not wiped; the update applies after leaving the field or on the next render. Switching away and back to the tab (visibility) also refreshes.

**Estimates, capacity, overbooked**
53. Panel Estimate select shows None/15m/30m/1h/2h/4h/Custom. Pick 30m: chip "⏱ 30m". Pick Custom, focus lands in the number input; type 90 + Enter: chip "⏱ 1h 30m", select shows Custom. Enter 0: estimate cleared. Enter 5000: stored 1440, hint about the 24h max. Enter -5 or `abc` (number inputs reject letters): `aria-invalid` and hint, not saved. Reload: values persist.
54. Today view with B (Hi, 2h), C (Med, 3h), A (Low, 2h) and D (Med In Progress, 1h), F (follow-up, no estimate), default capacity 6: bar reads "Planned 8h of 6h (1 without an estimate counted as 0)"; banner "Overbooked by 2h" with the button. Change capacity to 8: banner disappears (exactly equal is not overbooked). Capacity 0.5..24 accepted; 0, 25, empty revert to the previous value. Capacity survives reload; is not in an export.
55. Capacity 6 again. Click "Push lowest priority to tomorrow": excess is 2h; Low task A (2h) is pushed alone (due becomes tomorrow, leaves Today); toast "Pushed 1 task to tomorrow."; focus on the plan bar; banner gone. Undo: A's previous (overdue) due returns and the banner returns. Deleting A before undo then Undo is a harmless no-op for A.
56. Determinism and priority: with Low X (1h) and Med Y (3h) both due today and excess 1h, X is pushed first (Low before Med); with two Med tasks of 1h and 3h and excess 1h, the 3h task is pushed (larger first), then the prune pass confirms no smaller set. Two equal tasks: the later one in the list is pushed, every time.
57. Hi tasks and In Progress tasks are never pushed: with only a Hi task and an In Progress task over capacity, no button is shown; banner says "Nothing can be pushed automatically." With a Med task that has a follow-up of today, it is not pushed either.
58. Pushing an overdue task (due 3 days ago) sets due = tomorrow, not 2 days ago.
59. All view: no plan bar, no banner. Switching views does not lose focus on the view buttons.

**Delegation / waiting**
60. Set status Waiting on a task: it stays in Active, no spawn, sorts with its priority. Mark a repeating Waiting task Done: normal spawn. Move Done -> Waiting: back in Active.
61. In Details type assignee "dana" in a task, then "Dana" on another: the second adopts the first spelling ("dana" if that was first seen, per first-seen rule); datalist suggests known names; typing 60 characters stops at 40. `<b>x</b>` as an assignee renders literally.
62. Person dropdown lists distinct people sorted case-insensitively, plus "Unassigned" last; selecting a person shows only their tasks; combined with search/priority/tag is AND; header counts "(n of m)". Remove that person's last assignment: the filter resets to All people. Search text matching an assignee finds the task.
63. Summary line: "Dana: 3 open  Raj: 1 open" counts non-Done tasks across all tasks regardless of current filters; Done tasks are not counted; a person with only Done tasks is omitted; clicking sets the filter; with more than 8 people "+N more" appears.
64. A task with follow-up today (Waiting or any non-Done status, no due) appears in Today with badge "follow up"; follow-up yesterday shows "follow up 1d late"; tomorrow shows muted "follow up <date>" and is not in Today. Mark it Done or clear the date: leaves Today.

**Keyboard / accessibility / regression**
65. Every new control has a task-naming `aria-label` (due, estimate select, custom minutes, assignee, follow-up, capacity, view group, person filter, summary chips). Tab order is logical, focus rings visible in both themes. The plan bar and banner are `role=status`; no announcement fires when a render leaves their text unchanged.
66. Edge: no tasks at all in Today -> empty message, plan bar "Planned 0m of 6h", no banner. Rapidly toggling All/Today and filters never throws.
67. Regression: items 6-35 still pass (steps, tags, dark mode, shortcuts, recurrence without dates still spawn, undo, clear completed, import undo). Delete + Undo of a task keeps all new fields.

## Output
- `ToDo/index.html`

## Status
v1 built. Priority and Completed section added in v2. Text editing added in v3 (a date feature was tried and removed). Undo, clear completed, search/filter, counts and JSON backup added in v4.

**v5 built:** subtasks, tags + tag filter, dark mode (Auto/Light/Dark), keyboard shortcuts + accessibility, recurring tasks + notes, safe storage fallback. Built by a planner / coder / tester / docs agent pipeline.

Tester findings: tab-focus loss and a swallowed click after a blur-commit were fixed in a v5 follow-up; minor items were also fixed. CLAUDE.md and README.md are updated.

Open verification for v5 (needs the user, see the note above the manual checklist): reload persistence, real Export file download, OS dark-mode (`prefers-color-scheme`) in Auto, and the Ctrl/Meta shortcut guard.

Known limitations (v5): single-slot undo; reopening a completed recurring task leaves two active copies; no sync.

**v6 built:** due dates + Today view (feature 17), time estimates + daily capacity + push to tomorrow (18), delegation: Waiting status, assignee, follow-up, person filter (19). Built by the planner / coder / tester / bug-fix / docs agent pipeline (steps 10-17, checklist items 36-67). CLAUDE.md and README.md are updated.

Tester findings, fixed in the v6 follow-up: keyboard date entry caused a re-render bug (focus/value lost), custom-estimate state was not kept correctly, `checkDay()` could re-render while a field was being typed in (now skipped while a text/number/date/search field or textarea is focused), and `parseCapacity` did not default to 6 for empty/unusable values.

Not verified by the tester (the user should check): reload persistence of due/estimate/assignee/capacity/view, a real Export file download, a real midnight rollover and tab-switch refresh, OS dark mode in Auto, and behaviour under a different OS timezone.

Known limitations (v6): Today hides Completed (no completion timestamps); monthly clamp drift (Jan 31 -> Feb 28 -> Mar 28 across separate completions); capacity/view are per device and not in backups; tasks without an estimate count as 0 in the plan total; Hi priority is never auto-pushed; no start dates (only due and follow-up); single-slot undo.
