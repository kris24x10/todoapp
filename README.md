# To-Do Tracker

A simple to-do list that runs in your browser. Track tasks with a status, priority and due date, add steps, tags, notes, repeats, time estimates and assignees. No install, no account, no server.

## Open it
Double-click `index.html`. It opens in your default browser.

## Features and how to use them
- **Add a task:** type in "New task...", pick a priority (Hi, Med, Low), press Add or Enter.
- **Status and priority:** use the dropdowns on each row. Active shows tasks that are not Done, sorted Hi, Med, Low. Done tasks move to Completed. Changing status back moves them to Active.
- **Edit text:** double-click the task text, or Tab to it and press Enter or F2. Enter or clicking away saves; Esc cancels.
- **Delete / Clear completed:** the X button deletes one task; "Clear completed" removes all Done tasks. Both show an Undo toast for 6 seconds.
- **Details panel:** click "Details" on a row (a badge such as 2/5 shows step progress).
  - **Steps:** type a step and press Enter; tick the checkbox to finish it; X removes it (Undo available).
  - **Tags:** type tags separated by commas or spaces (`#` is optional). Click a tag chip in a row to filter by it.
  - **Repeat:** None, Daily, Weekly or Monthly. When a repeating task is marked Done, a fresh copy is added as To Do (steps reset). Undo is offered.
  - **Notes:** free text, saved automatically.
  - **Due date, Estimate, Assigned to, Follow-up:** see the sections below.
- **Search and filters:** search matches task text, tags and assignee; combine with the priority, tag and person dropdowns. Headings show counts like "Active (2 of 7)".
- **Due dates:** pick a date in the add form, or in Details under "Due date" (clear it with the date field's clear control). Badges show "Overdue 2d", "Due today", "Due tomorrow" or "Due Dec 24". Repeating tasks now get real dates: when marked Done, the copy is due on the next occurrence of the cadence after today (daily +1 day, weekly +7, monthly +1 month).
- **Today view:** click "Today" (or press `t`) to switch from All. It shows open tasks that are overdue or due today, In Progress, or with a follow-up due; sorted by priority then due date. Completed is hidden there. A task added in Today with no date is due today. Your choice of view is remembered.
- **Estimates and capacity:** set an estimate in Details (15m to 4h, or Custom up to 24h); rows show a chip like "1h 30m". In Today view the plan bar shows "Planned 5h 30m of 6h"; set your daily capacity (0.5 to 24 hours, default 6) there.
- **Push to tomorrow:** when planned time exceeds capacity, an "Overbooked" banner offers "Push lowest priority to tomorrow". It moves Low then Med overdue/due-today tasks (larger estimates first) to tomorrow until the day fits, with Undo. High priority and In Progress tasks are never pushed.
- **Waiting, assignee, follow-up:** set a task's status to Waiting when you depend on someone. In Details fill "Assigned to" (suggests known names) and a "Follow-up date"; a task whose follow-up is due shows "follow up" and appears in Today. Use the "All people" dropdown or the "Dana: 3 open" summary buttons to see one person's tasks.
- **Theme:** the "Theme" button cycles Auto (follows your system), Light, Dark.
- **Export / Import backup:** Export downloads a JSON file; Import replaces your current tasks after asking (Undo available).

## Keyboard shortcuts
- `/` focus search
- `n` focus the new-task box
- `t` toggle All / Today view
- `Esc` leave the current field; close open Details panels; clear search
- `Enter` / `F2` on a focused task text: edit it
- Shortcuts are ignored while typing in a field and when Ctrl, Cmd or Alt is held.

## Data, backups and privacy
Everything stays in your browser's local storage on this device. Nothing is sent anywhere. Clearing site data, or using a different browser or profile, removes or hides your tasks, so use Export for backups. If your browser blocks storage (some private modes), a notice appears and tasks last only until the tab closes.

## Limitations
- Undo remembers only the most recent action.
- Reopening a completed recurring task leaves two active copies; delete the extra one.
- No sync between devices or browsers.
- Dates now exist (due and follow-up), but there are no start dates, times of day or reminders.
- Monthly repeats clamp to month end and each copy advances from its own due date, so Jan 31 becomes Feb 28, then Mar 28.
- Daily capacity and your Today/All choice are saved per device and are not included in Export backups.
- Tasks without an estimate count as 0 minutes in the planned total (the bar tells you how many).
- High priority tasks are never pushed automatically.
- Today hides Completed, since completion times are not recorded.
- No drag reordering, or editing/reordering of step text.
