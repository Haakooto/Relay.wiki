# Roadmap

Everything in the [Feature map](https://github.com/Haakooto/Relay/wiki/Feature-Map) that is not yet Approved (WIP, Lacking, Planned or Deferred), grouped by theme. Each item has its own [GitHub issue](https://github.com/Haakooto/Relay/issues). Want something else? [Open an issue](https://github.com/Haakooto/Relay/issues/new/choose).

| Status | Meaning |
|---|---|
| WIP | built, not yet verified on the device |
| Lacking | known gap, no fix yet |
| Planned | designed, no code |
| Deferred | pushed out past 1.0 |

## v1.1 (done)

The five v1.1 requests were merged in [PR #1](https://github.com/Haakooto/Relay/pull/1) and accepted on-device: [#5](https://github.com/Haakooto/Relay/issues/5), [#6](https://github.com/Haakooto/Relay/issues/6), [#7](https://github.com/Haakooto/Relay/issues/7), [#8](https://github.com/Haakooto/Relay/issues/8), [#9](https://github.com/Haakooto/Relay/issues/9).

## Reliability

Known gaps in the one thing the app must not get wrong: things ringing. Both are about what happens after a reboot.

| Item | Status | Summary | Spec | Issue |
|---|---|---|---|---|
| Alarms after a reboot, before the first unlock | Lacking | Relay isn't direct-boot aware yet, so alarms are re-armed only after you unlock once. Needs device-protected storage for the schedule table | [Spec §13, firing and reliability](https://github.com/Haakooto/Relay/wiki/Firing-Module#13--firing--reliability) | [#2](https://github.com/Haakooto/Relay/issues/2) |
| A run left waiting at a boundary or the end, after a reboot | Lacking | Shows on the Timers pane and in its notification, but doesn't ring again | [Spec §13, firing and reliability](https://github.com/Haakooto/Relay/wiki/Firing-Module#13--firing--reliability) | [#3](https://github.com/Haakooto/Relay/issues/3) |

## Calendar events

A Calendar pane for planning, a calendar widget, and a link to Google Calendar. Spec §10b gives the order: events and reminders, then the agenda widget, then write-out to Google, then the read-in overlay.

| Item | Status | Summary | Spec | Issue |
|---|---|---|---|---|
| Calendar pane: events and reminders | WIP | Spec §10b. Month grid, events and reminders with weekly/monthly/yearly repeats; reminders are ordinary schedules with a Notify target. Built, awaiting the device test | [Spec §10b, calendar](https://github.com/Haakooto/Relay/wiki/Panes-Spec#10b--calendar-changed) | [#14](https://github.com/Haakooto/Relay/issues/14) |
| Calendars: colours, defaults, show/hide | WIP | #34. Built, awaiting the device test | [Spec §10b, calendar](https://github.com/Haakooto/Relay/wiki/Panes-Spec#10b--calendar-changed) | [#34](https://github.com/Haakooto/Relay/issues/34) |
| Multi-day items as one entry | WIP | #35. Built, awaiting the device test | [Spec §10b, calendar](https://github.com/Haakooto/Relay/wiki/Panes-Spec#10b--calendar-changed) | [#35](https://github.com/Haakooto/Relay/issues/35) |
| Calendar widgets (agenda and month) | WIP | Spec §10b. A 7-day agenda and an interactive month grid, each with its own settings. Built, awaiting the device test | [Spec §10b, calendar](https://github.com/Haakooto/Relay/wiki/Panes-Spec#10b--calendar-changed) | [#15](https://github.com/Haakooto/Relay/issues/15) |
| Google Calendar link | Planned | Spec §10b. Through Android's CalendarContract (no OAuth): write Relay events out to a picked calendar, read Google events in as an overlay | [Spec §10b, calendar](https://github.com/Haakooto/Relay/wiki/Panes-Spec#10b--calendar-changed) | [#16](https://github.com/Haakooto/Relay/issues/16) |

## Bedtime

Replacing the stock Bedtime features, after a feasibility spike.

| Item | Status | Summary | Spec | Issue |
|---|---|---|---|---|
| Bedtime | Deferred | Feasibility spike first | [Spec §10, bedtime](https://github.com/Haakooto/Relay/wiki/Panes-Spec#10--bedtime-later) | [#12](https://github.com/Haakooto/Relay/issues/12) |

## Automation and assistants

Inbound: letting an on-phone assistant create alarms and timers in bulk, with all entry points sharing one command layer. Outbound: Relay running actions (webhooks, Tasker) on a schedule instead of ringing.

| Item | Status | Summary | Spec | Issue |
|---|---|---|---|---|
| Automation: standard clock intents, batch import, AppFunctions | Deferred | Spec §12 | [Spec §12, automation and assistants](https://github.com/Haakooto/Relay/wiki/Panes-Spec#12--automation--assistants-later) | [#13](https://github.com/Haakooto/Relay/issues/13) |
| Scheduled actions: webhooks and Tasker | Deferred | Not designed yet. A schedule fires a silent action (an HTTP request, or a hand-off to Tasker) instead of ringing; timing still goes through the firing module | [Spec §12, automation and assistants](https://github.com/Haakooto/Relay/wiki/Panes-Spec#12--automation--assistants-later) | [#19](https://github.com/Haakooto/Relay/issues/19) |

## Widgets

More home-screen widget types.

| Item | Status | Summary | Spec | Issue |
|---|---|---|---|---|
| World-clock list and next-alarm widgets | Deferred | After 1.0 | [Spec §09, widgets](https://github.com/Haakooto/Relay/wiki/Panes-Spec#09--widgets) | [#10](https://github.com/Haakooto/Relay/issues/10) |

## Stopwatch

Getting data out of the stopwatch.

| Item | Status | Summary | Spec | Issue |
|---|---|---|---|---|
| Export stopwatch laps (CSV) | Deferred | After 1.0 | [Spec §07, stopwatch](https://github.com/Haakooto/Relay/wiki/Panes-Spec#07--stopwatch-keep) | [#11](https://github.com/Haakooto/Relay/issues/11) |

## Localisation

Norwegian (Nynorsk) coverage.

| Item | Status | Summary | Spec | Issue |
|---|---|---|---|---|
| Error messages from the relay language in Norwegian | Lacking | chainlang messages are English only; the module has no Android strings | [Relay language](https://github.com/Haakooto/Relay/wiki/Relay-Language) | [#4](https://github.com/Haakooto/Relay/issues/4) |

## Declined and non-goals

- Editing recorded lap times: a stopwatch is a factual record (declined).
- Sync or backup to a server; lock-screen widgets (Android removed third-party keyguard widgets). See the [non-goals in the design spec](Design-Spec#non-goals).
