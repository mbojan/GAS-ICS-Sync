# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

GAS-ICS-Sync is a Google Apps Script (V8 runtime) project. It syncs ICS/iCal
feeds into Google Calendar more often than Google's built-in subscription,
which refreshes only every 12–24 h. There is no build step, package manager,
linter or test suite. The code runs only inside Apps Script, where `ScriptApp`,
`Calendar` (advanced service v3), `Tasks` (advanced service v1),
`UrlFetchApp`, `PropertiesService`, `MailApp` and `Utilities` are globals.

## Repository layout and branches

- `origin` is the user's fork (`mbojan/GAS-ICS-Sync`). `upstream` is
  `derekantrican/GAS-ICS-Sync`.
- `master` tracks the user's **deployed** Apps Script project (bound via
  `.clasp.json` → `scriptId`). It is `upstream/master` plus three
  commits:
  - `.clasp.json`.
  - The `Settings.local.gs` setup (`.gitignore` plus `filePushOrder`).
  - The per-feed `matchByContent` option in `Helpers.gs`, described under
    "Identity and change detection".

  To pick up new upstream work, run `git fetch upstream` and then `git rebase
  upstream/master` on `master`. `master` tracks `origin/master`, so after a
  rebase it diverges from the fork and needs `git push --force-with-lease`. Ask
  before any push. Upstream has tagged no release since `5.8`, and
  `checkForUpdate` still reports 5.8.
- **Private settings:** the user's real settings, including the private ICS feed
  URLs (anyone with the link can read the calendar), live in
  `Settings.local.gs`. Git ignores it (`*.local.gs`), but clasp pushes it. It
  redeclares the settings `var`s. `filePushOrder` in `.clasp.json` loads it
  after `Code.gs` and `filters.gs`, so its values win. It can also hold a
  private `var filters = [...]` (it has none today). Keep `Code.gs` and
  `filters.gs` identical to upstream, with placeholders. Never commit real
  settings or URLs, and never change a settings declaration to `let`/`const`,
  because redeclaring across files would then throw. `logSettings()` in that
  file confirms which values are active. Changes meant for upstream go on a new
  branch from `upstream/master`, not from `master`, which carries the fork-only
  commits.

## clasp (deploying to Apps Script)

clasp 3.x is installed globally and already logged in. `.clasp.json` has
`rootDir: ""`, so every `.gs`/`.js` file in the repo, plus
`appsscript.json`, is synced (`clasp status` lists them).

```sh
clasp status        # files that would be pushed
clasp pull          # overwrite local files with the deployed project
clasp push          # overwrite the deployed project with local files
clasp open-script   # open the Apps Script IDE
clasp logs          # recent execution logs (needs Cloud Logging set up)
```

`clasp push` changes the live script, which runs on a time trigger. Confirm
with the user before pushing. Run it from the repo root, because clasp
matches `filePushOrder` against paths relative to the current directory.
If `Settings.local.gs` loads first or goes missing, the next timed run syncs
the placeholder settings and creates the placeholder target calendars.

To run code, use the Apps Script IDE: run `install` to create triggers,
`startSync` for a single sync, `uninstall` to remove triggers.

## Architecture

Apps Script loads all files into one global scope, so no file imports
another. Configuration lives in global `var`s at the top of `Code.gs`, and
helpers read them directly.

- **`Code.gs`** has the user settings (`sourceCalendars`, feature flags such
  as `addEventsToCalendar`, `modifyExistingEvents`, `removeEventsFromCalendar`,
  `addTasks`, `emailSummary`), plus `install`/`uninstall` (time-based
  triggers for `startSync` and a daily `checkForUpdate`) and `startSync`,
  the main loop.
- **`Helpers.gs`** has all the sync logic.
- **`filters.gs`** holds user-defined `filters` that include or exclude
  events, applied by `filterResults` in `parseResponses`. Text properties
  are matched by regex. For `dtstart`/`dtend` with `<`/`>`, repeating series
  are trimmed (`modifyRecurrenceStart`/`modifyRecurrenceEnd`) rather than
  dropped. These filters replace the old `onlyFutureEvents` setting.
- **`ical.js.gs`** is the vendored [ical.js](https://github.com/kewisch/ical.js)
  library (exposes global `ICAL`). Don't edit it by hand.
- **`tzid.gs`** is a lookup table (`tzids`) of valid IANA zone names for
  normalizing event timezones.

### Sync flow (`startSync`)

1. **Lock:** the `LastRun` user property stops overlapping runs (6-minute
   window). It is reset to 0 at the end, so a run that crashes leaves it set
   until the window expires.
2. `condenseCalendarMap` groups `sourceCalendars` by target calendar name.
   Each target is then processed in turn.
3. **Per-target globals** (`calendarEvents`, `calendarEventsIds`,
   `icsEventsIds`, `calendarEventsMD5s`, `recurringEvents`, `targetCalendarId`)
   are reset for each target. The per-session globals (`addedEvents`,
   `modifiedEvents`, `removedEvents`, used for the email summary) are not.
   Any new state must follow this split.
4. `fetchSourceCalendars` gets the feeds, with a workaround for Microsoft
   feeds that wrap ICS in other content. `setupTargetCalendar` creates the
   target calendar if it is missing.
5. Existing events are listed with `privateExtendedProperty: "fromGAS=true"`,
   so the script only touches events it created.
6. `parseResponses` → `processEvent` → `createEvent` turns ICS VEVENTs into
   Calendar API v3 event resources.
7. `processEventCleanup` deletes script-created events that are gone from the
   feeds. `processTasks` optionally adds VTODOs as Google Tasks.
8. Recurrence overrides (VEVENTs with `RECURRENCE-ID`) are queued in
   `recurringEvents`. They are applied **after** all parent events exist, in
   `processEventInstance`.

### Identity and change detection

Each created event stores private extended properties:

- `fromGAS: "true"` marks events the script owns.
- `id` is the ICS UID. If a feed has no UIDs, one is generated from an MD5 of
  the event.
  - **Fork-only (not upstream):** a `sourceCalendars` row can have a 4th
    element, an options object. With `{matchByContent: true}`,
    `assignContentUids` (called in `parseResponses`) replaces each non-recurring
    event's UID with `content-<md5 of SUMMARY|DTSTART|DTEND|DURATION>`. Options
    travel through `condenseCalendarMap` and `fetchSourceCalendars` as the 3rd
    element of each source and response.
  - This exists for the Kozminski Outlook feed, whose publisher recreates
    all current and future events with new UIDs about once a day. Without
    it, past events pile up copies, because `removePastEventsFromCalendar`
    is false.
  - `dedupeDryRun`/`dedupeApply` in `Settings.local.gs` clean up duplicates
    left by earlier syncs.
- `rec-id` is `<uid>_<recurringEventId>`, used for recurrence instances.
- `MD5` is a digest of the ICS component, with `DTSTAMP` removed first so the
  digest stays stable. If the digest matches, `createEvent` returns `null`
  and the event is skipped.

So any change to how a VEVENT is serialized before hashing changes every
digest, and the next run rewrites every event.

### API calls

Wrap every Calendar/Tasks/UrlFetch call in `callWithBackoff(fn,
defaultMaxRetries)`. It retries with exponential backoff on the errors in
`backoffRecoverableErrors`: rate limits, internal errors, and HTTP
403/408/423/500/503/504. When retries run out it returns `null`, so callers
must handle `null`. Any other error is rethrown. Callers catch errors,
log them and set the global `reportOverallFailure = true`, then carry on.
At the end, `startSync` throws, so the run shows as failed in the Apps
Script Executions dashboard.

## Conventions

- Code style is ES5-ish: `var`, `function` expressions, occasional template
  literals. Match the style of the surrounding code.
- Users edit settings in place in `Code.gs`. A new setting goes in the
  SETTINGS block as a `var` with an inline comment explaining it.
- Bug reports and feature requests use the forms in `.github/ISSUE_TEMPLATE/`.
  Support happens on the project Discord and the
  [wiki](https://github.com/derekantrican/GAS-ICS-Sync/wiki).
