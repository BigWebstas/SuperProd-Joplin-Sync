# Changelog

All notable changes to **Joplin Notes Sync**. Each version links to its
[GitHub release](https://github.com/BigWebstas/SuperProd-Joplin-Sync/releases),
which carries the full write-up and the installable zip.

The format loosely follows [Keep a Changelog](https://keepachangelog.com/).
Every user-visible change bumps `version` in `manifest.json` and
`package.json`, plus `PLUGIN_VERSION` in `plugin.js`.

## [1.15.2] - 2026-11-30

### Fixed
- **Two-way task notes no longer overwrite newer Super Productivity edits.** The
  plugin read a task's creation time as its last change, so when a note changed
  on both sides the Joplin text always won, and the two-minute wait before
  pulling into a recently edited task never applied. It now reads the task's
  last-modified time.

### Removed
- **The built-in update check.** The plugin no longer contacts GitHub; the
  update snack and the plugin page banner are gone. Update from Super
  Productivity's plugin list.

## [1.15.1] - 2026-11-19

### Fixed
- **Large syncs no longer time out.** The per-call limit for the sync and
  daily-summary scripts was 25 s (30 s in the manifest), so projects with many
  tasks and changes failed with "Script execution timed out after 25000ms".
  All are now 120 s.

### Changed
- **Default auto-sync interval is now 5 minutes** (was 60 s). Only affects
  installs that haven't set the interval themselves.

## [1.15.0] - 2026-11-11

### Added
- **Habits in daily summaries** (`dailySummaryHabits`, on by default, needs
  "Write daily summary notes"). Each day's note lists the habits (counters) you
  logged that day: counts, or time for stopwatch habits. Only enabled habits
  with activity that day are shown, since Super Productivity doesn't share
  streak targets with plugins. A day with only habits still gets a note.

## [1.14.0] - 2026-11-11

### Added
- **Charts in daily summaries** (`dailySummaryCharts`, on by default, needs
  "Write daily summary notes"). Mermaid pie charts at the top of each day's
  note: time by project, time by task, and completed tasks by project. A chart
  with fewer than two slices is left out. Rendered by Joplin's viewer.
- **Icon on the “Daily summaries” notebook** (a 📅 on a blue tile), drawn like
  the project icons and controlled by the same “Icons and colours” setting.
- **Sync progress.** The plugin page shows a progress bar with a percentage, the
  current project and elapsed time while a sync runs, and picks up an
  auto-sync already in progress.
- **Failure dialog.** When a sync fails, a dialog shows the error with a hint
  for common causes (Node permission, missing token, Joplin not reachable) and
  a Retry button. A manual sync always shows it; automatic syncs show it once
  per distinct error and stay quiet until a sync succeeds again.
- **Test suite.** `npm test` runs 15 tests against a fake Super Productivity API
  and a mock Joplin.

### Changed
- **Settings are grouped by category and the descriptions are shorter.** The
  list is ordered General, Tasks, Task note extras, Projects, Daily summary, and
  each title starts with its category. Setting keys and defaults are unchanged,
  so existing configuration carries over.
- **The plugin page's settings summary** lists every option, grouped like the
  settings dialog, and flags options that are on but inactive because task-note
  sync is off.

### Fixed
- **"Plugin data exceeds maximum size of 256KB" sync failure.** The saved
  two-way sync state held the full text of every task note. It now holds a
  short fingerprint per note instead (about 8 KB for 300 two-KB notes), and
  existing state is converted on the next sync.
- **Long syncs no longer look like "Not synced yet".** The page used to give up
  waiting after 15 seconds (a first sync of a big library takes longer) while
  the sync kept running. **Sync now** returns immediately and the page follows
  the progress. An unexpected error during a sync is now stored and shown as
  "Failed: …".
- **Transient Joplin errors are retried.** Connection errors, HTTP 429/502/503/504
  and timeouts on repeatable requests are retried with a short backoff before a
  sync is reported as failed. A timed-out note creation is never retried, so it
  can't create a duplicate.

## [1.13.0] - 2026-11-11

### Added
- **Keep archived tasks in Joplin** setting (`syncArchivedTasks`, off by
  default, needs "Sync task notes"). Archived tasks keep their Joplin notes
  instead of being deleted or moved to "Archive". They are one-way. If the
  archive can't be read, the sync run is skipped.
- **Sync issue references** setting (`syncTaskIssueLinks`, off by default, needs
  "Sync task notes"). Adds the issue provider and id to the bottom of the note
  for tasks imported from an issue tracker; clickable only when the id is a web
  URL, since Super Productivity doesn't expose issue-provider settings.
- **Sync repeat rule** setting (`syncTaskRepeatInfo`, off by default, needs
  "Sync task notes"). Adds a line such as "Repeats every 2 weeks (Mon, Wed)" to
  notes of tasks created by a repeating-task setup.
- **Write daily summary notes** setting (`syncDailySummary`, off by default).
  One note per day in a "Daily summaries" notebook with the tasks completed and
  time tracked that day; the last 7 days are refreshed each sync. Runs in its
  own small Node script, so the main sync script's size budget is unchanged.

## [1.12.0] - 2026-10-03

### Added
- **Done state syncs back from Joplin.** With "Sync task due dates and done
  state" on, ticking or unticking a task's Joplin to-do now marks the task
  done or not done in Super Productivity. Pulled only when the task itself
  hasn't changed since the last sync; one-way when "One-way task notes" is on.
- **Note dates.** Joplin's created/updated dates on synced notes now come from
  the Super Productivity note or task instead of the sync time. Existing notes
  get their created date corrected on the next sync.
- **Sync task attachments as links** setting (`syncTaskAttachments`, off by
  default, needs "Sync task notes"). Lists a task's links, images and files at
  the bottom of its Joplin note. Files are linked, not copied.

### Changed
- The Node sync script is sent without its comments, roughly halving its size
  and leaving more room for note content per call on Windows.

## [1.11.0] - 2026-10-03

### Added
- **Update checker.** Once per app launch the plugin asks GitHub for the
  latest release. If it's newer than the installed version, a snack says so
  and the plugin page shows a banner linking to the release. The page header
  now also shows the installed version. Failures (offline, rate limit, no
  Node permission) are silent.

## [1.10.0] - 2026-09-28

### Added
- **Sync subtasks as a checklist** setting (`syncTaskSubtasks`, off by
  default, needs "Sync task notes"). Appends a markdown checklist of each
  task's subtasks to the bottom of its Joplin note.
- **Sync task time estimate/spent** setting (`syncTaskTimeStats`, off by
  default, needs "Sync task notes"). Appends a one-line time-tracking summary
  to the bottom of each task's Joplin note.
- **Sync a project task index note** setting (`syncProjectIndex`, off by
  default, needs "Sync task notes"). Creates an "Overview" note per project
  linking every one of its task notes.

  All three are one-way (Super Productivity → Joplin) and regenerated in full
  on every sync. The subtask checklist and time stats live in their own
  delimited block in the note body (separate from the notes text itself), so
  they can't collide with the two-way task-notes content diff.

### Fixed
- `syncTaskDueDates`'s `todo_completed` timestamp now uses the task's own
  "marked done at" field (`doneOn`) when available, instead of only
  approximating it from `updated`/`created`.

## [1.9.0] - 2026-09-28

### Added
- **Sync task due dates and done state** setting (`syncTaskDueDates`, off by
  default, needs "Sync task notes"). Each task's Joplin note becomes a real
  to-do: due date+time or due day maps to Joplin's `todo_due`, and the task's
  done state maps to `todo_completed`/the checkbox, instead of the
  `[Done] ` title prefix. Always one-way (Super Productivity → Joplin).
  These live in Joplin's native to-do fields, not the note body, so they
  can't collide with the two-way task-notes content diff.

## [1.8.2] - 2026-09-09

### Removed
- The "Joplin Sync" button in Super Productivity's header. Sync still runs on
  the interval, on config/note changes, and from the "Sync Now" button on the
  plugin page. The `registerHeaderButton` permission is dropped from the
  manifest — re-grant is not needed since nothing is added.

## [1.8.1] - 2026-09-02

### Fixed
- `spawn ENAMETOOLONG`: 1.8.0 built the project-icon SVG (colour parser, emoji
  map, SVG assembly) inside `NODE_SYNC_SCRIPT`, growing it enough that the
  script plus a project's note payload overflowed the single Windows
  command-line argument `executeNodeScript` spawns Node with.

### Changed
- Icon building moved to the browser-side plugin code. The Node script only
  reads the finished `FolderIcon` value and writes it; the SVG is a
  percent-encoded data URL (no `Buffer`/`btoa`).
- Notes and task notes now sync in **separate** `executeNodeScript` calls, so
  one call's args are bounded by the script size plus a single chunk plus fixed
  overhead regardless of the other array. The common case (no task notes) still
  makes one call per project.
- `MAX_PROJECT_PAYLOAD_CHARS` is derived from `NODE_SYNC_SCRIPT.length`, so
  future script growth tightens the payload budget instead of silently blowing
  the limit again.

## [1.8.0] - 2026-09-02 — broken, use 1.8.1

> Fails with `spawn ENAMETOOLONG` on any sync large enough to hit the Windows
> command-line limit. Superseded by [1.8.1](#181---2026-09-02), which ships the
> same feature fixed.

### Added
- **Sync project icons and colours** setting (`syncProjectIcons`, off by
  default). Each project's Joplin sub-notebook gets a custom icon: the
  project's icon glyph on a tile filled with the project's theme colour.
  Joplin notebooks have no colour field, so the colour is carried inside an
  SVG data-URL icon. The glyph is an emoji for common Super Productivity icon
  names, else the project title's first letter. One-way (SP → Joplin),
  best-effort — a failed icon write is reported but never blocks the note sync.
  Only projects with at least one synced note get an icon.

## [1.7.0] - 2026-08-27

### Fixed
- Duplicate Joplin notes from multi-device races: two devices could each create
  a note for the same source before Joplin's own sync propagated the other.
  A sync on either device now detects any group of notes sharing one
  `sp-note-id`/`sp-task-id` marker and collapses it, keeping the most recently
  updated one and removing (or archiving) the rest.

## [1.6.0] - 2026-08-21

### Added
- **Sync task tags** setting (off by default, only with **Sync task notes**).
  Sets each task's Joplin note to carry the same Joplin tags as the task's
  Super Productivity tags, creating any missing Joplin tag by title. Always
  one-way (SP → Joplin), independent of **One-way task notes**.

## [1.5.0] - 2026-08-18

### Added
- **One-way task notes (Super Productivity → Joplin)** setting (off by
  default). Makes task notes behave like project notes: SP is always the
  source of truth, Joplin edits are never pulled, and `updateTask` is never
  called for task notes — so the multi-device pull race can't happen.

## [1.4.0] - 2026-08-14

### Added
- **Archive removed notes instead of deleting** setting (off by default). A
  Joplin note whose source note/task no longer exists on the SP side is moved
  into an `Archive` sub-notebook instead of being deleted. Also covers a task's
  notes being cleared to empty. Archived notes drop out of future matching.

## [1.3.0] - 2026-08-13

### Added
- With **Sync task notes** on, a completed task's Joplin note title gets a
  `[Done] ` prefix, removed again when the task is un-completed. Pushes on the
  done-state change alone, not only on a notes-content edit. One-way.

## [1.2.2] - 2026-08-13

### Fixed
- `spawn ENAMETOOLONG` recurring on Windows: two-way task notes had eaten the
  per-project headroom from 1.1.2.
  - Dropped the redundant `content` field from the payload (recoverable from
    `body` via `stripTaskMarker`).
  - A project's notes and task notes are now chunked across as many
    `executeNodeScript` calls as needed to stay under a size budget.
    Orphan-deletion only runs on the last chunk, against the full id list.

## [1.2.1] - 2026-08-13

### Changed
- **Two-way task notes sync is back** (opt-in), after the 1.1.1 revert. Edits
  on either side reconcile against a persisted per-task "last synced" baseline
  (`persistDataSynced`); real conflicts resolve last-write-wins. Requires
  re-granting `updateTask`, `persistDataSynced`, `loadSyncedData` on upgrade.
- The sync-state baseline is keyed on the normalized calendar-occurrence id, so
  a recurring event's baseline survives across daily occurrences.

### Added
- Heuristic multi-device race mitigation: a pull into a task is withheld for
  2 minutes after the task last changed on the SP side, and for 60 seconds
  after a burst of task updates that looks like an incoming remote sync.
  Pushing to Joplin is never gated. This narrows, not closes, the window —
  plugins have no visibility into Super Productivity's own sync state.
- New plugin icon (rotating sync arrow with a "J"). The header sync button uses
  the built-in `refresh` icon.

## [1.1.5] - 2026-08-13

### Fixed
- Duplicate task notes for recurring calendar-imported tasks (Google/ICS).
  - The per-occurrence task id (with the day's start time baked in) was used
    as the sync key, so every occurrence looked new. The trailing occurrence
    timestamp is now stripped first.
  - `MARKER_RE`/`TASK_MARKER_RE` only matched `[a-zA-Z0-9_-]+`, so calendar
    ids containing `@` and `.` never matched existing notes. The regex now
    matches any non-whitespace id.

## [1.1.3] - 2026-08-13

### Changed
- Repo housekeeping only: added a root `.gitignore` for `.idea/`. No functional
  plugin change from 1.1.2.

## [1.1.2] - 2026-08-13

### Fixed
- `spawn ENAMETOOLONG` on Windows: the plugin now makes one `executeNodeScript`
  call per project instead of one call for everything, keeping each command
  line short regardless of total notes volume.

## [1.1.1] - 2026-08-13

### Changed
- Task notes reverted to one-way (SP → Joplin) after 1.1.0's two-way sync
  caused Super Productivity to duplicate tasks on multi-device setups (a
  scheduled `updateTask` racing with SP's own cross-device sync). `updateTask`,
  `persistDataSynced`, `loadSyncedData` dropped from the manifest.
- Installing 1.1.1 stops new duplicates; existing duplicate tasks and their
  Joplin notes must be cleaned up by hand.

## [1.1.0] - 2026-08-13

### Added
- **Sync task notes** setting (off by default). Syncs each task's own Notes
  field with a `Tasks` sub-notebook per project. Two-way, last-write-wins by
  timestamp, no merge UI. Adds `updateTask`, `persistDataSynced`,
  `loadSyncedData` to the manifest — re-grant on upgrade.

## [1.0.0] - 2026-08-13

### Added
- One-way sync of Super Productivity project notes into Joplin notebooks via
  Joplin's local Web Clipper API. Desktop only.

[1.12.0]: https://github.com/BigWebstas/SuperProd-Joplin-Sync/releases/tag/v1.12.0
[1.11.0]: https://github.com/BigWebstas/SuperProd-Joplin-Sync/releases/tag/v1.11.0
[1.10.0]: https://github.com/BigWebstas/SuperProd-Joplin-Sync/releases/tag/v1.10.0
[1.9.0]: https://github.com/BigWebstas/SuperProd-Joplin-Sync/releases/tag/v1.9.0
[1.8.1]: https://github.com/BigWebstas/SuperProd-Joplin-Sync/releases/tag/v1.8.1
[1.8.0]: https://github.com/BigWebstas/SuperProd-Joplin-Sync/releases/tag/v1.8.0
[1.7.0]: https://github.com/BigWebstas/SuperProd-Joplin-Sync/releases/tag/v1.7.0
[1.6.0]: https://github.com/BigWebstas/SuperProd-Joplin-Sync/releases/tag/v1.6.0
[1.5.0]: https://github.com/BigWebstas/SuperProd-Joplin-Sync/releases/tag/v1.5.0
[1.4.0]: https://github.com/BigWebstas/SuperProd-Joplin-Sync/releases/tag/v1.4.0
[1.3.0]: https://github.com/BigWebstas/SuperProd-Joplin-Sync/releases/tag/v1.3.0
[1.2.2]: https://github.com/BigWebstas/SuperProd-Joplin-Sync/releases/tag/v1.2.2
[1.2.1]: https://github.com/BigWebstas/SuperProd-Joplin-Sync/releases/tag/v1.2.1
[1.1.5]: https://github.com/BigWebstas/SuperProd-Joplin-Sync/releases/tag/v1.1.5
[1.1.3]: https://github.com/BigWebstas/SuperProd-Joplin-Sync/releases/tag/v1.1.3
[1.1.2]: https://github.com/BigWebstas/SuperProd-Joplin-Sync/releases/tag/v1.1.2
[1.1.1]: https://github.com/BigWebstas/SuperProd-Joplin-Sync/releases/tag/v1.1.1
[1.1.0]: https://github.com/BigWebstas/SuperProd-Joplin-Sync/releases/tag/v1.1.0
[1.0.0]: https://github.com/BigWebstas/SuperProd-Joplin-Sync/releases/tag/v1.0.0
