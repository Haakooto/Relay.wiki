# Roadmap

Everything in the [Feature map](https://github.com/Haakooto/Relay/wiki/Feature-Map) that is not yet Approved (WIP, Lacking, Planned or Deferred), grouped by theme. Each item has its own [GitHub issue](https://github.com/Haakooto/Relay/issues). Want something else? [Open an issue](https://github.com/Haakooto/Relay/issues/new/choose).

| Status | Meaning |
|---|---|
| WIP | built, not yet verified on the device |
| Lacking | known gap, no fix yet |
| Planned | designed, no code |
| Deferred | pushed out past 1.0 |

## v1.1

Requested after the v1.0 device test. Code is written but not yet compiled or tested on the device, so each is WIP until the on-device checklist passes.

| Item | Status | Summary | Spec | Issue |
|---|---|---|---|---|
| Quick-start buttons (4, configurable) | WIP | v1.1: moved out of the + menu to small buttons left of the +, one tap. Durations editable in Settings. Not yet built or device-tested | [Spec §05, the + menu](https://github.com/Haakooto/Relay/wiki/Panes-Spec#05--timers--relays) | [#5](https://github.com/Haakooto/Relay/issues/5) |
| Open on the last pane | WIP | App icon and widget tap open the last of Alarms / Timers / Stopwatch / Clock (Settings isn't remembered). Stored in DataStore last_pane | [Spec §09, widgets](https://github.com/Haakooto/Relay/wiki/Panes-Spec#09--widgets) | [#6](https://github.com/Haakooto/Relay/issues/6) |
| Timer length keypad | WIP | Own keypad: digits, h/m/s, backspace (long-press clears), +1m/+5m/+10m. Keyboard icon swaps to full text. New timers open empty with the keypad up, length first | [Spec §05, timer](https://github.com/Haakooto/Relay/wiki/Panes-Spec#05--timers--relays) | [#7](https://github.com/Haakooto/Relay/issues/7) |
| Warned timer | WIP | "Warn before the end" + cue on a timer: runs as two seamless steps, one countdown to the real end. DB v7 (warnSeconds, warnTone) with migration and test. 3 PlanBuilder tests | [Spec §05, warned timer](https://github.com/Haakooto/Relay/wiki/Panes-Spec#05--timers--relays) | [#8](https://github.com/Haakooto/Relay/issues/8) |
| Running timer / stopwatch notifications visible | WIP | Were on a LOW channel, so Android folded them under "Silent". New default-importance channels (timers_running, stopwatch_running) with no sound or vibration; old channels deleted | [Spec §13, notification channels](https://github.com/Haakooto/Relay/wiki/Firing-Module#13--firing--reliability) | [#9](https://github.com/Haakooto/Relay/issues/9) |

## Reliability

Known gaps in the one thing the app must not get wrong: things ringing. Both are about what happens after a reboot.

| Item | Status | Summary | Spec | Issue |
|---|---|---|---|---|
| Alarms after a reboot, before the first unlock | Lacking | Relay isn't direct-boot aware yet, so alarms are re-armed only after you unlock once. Needs device-protected storage for the schedule table | [Spec §13, firing and reliability](https://github.com/Haakooto/Relay/wiki/Firing-Module#13--firing--reliability) | [#2](https://github.com/Haakooto/Relay/issues/2) |
| A run left waiting at a boundary or the end, after a reboot | Lacking | Shows on the Timers pane and in its notification, but doesn't ring again | [Spec §13, firing and reliability](https://github.com/Haakooto/Relay/wiki/Firing-Module#13--firing--reliability) | [#3](https://github.com/Haakooto/Relay/issues/3) |

## Calendar events

Dated, titled events from the Alarms pane, a calendar widget, and a link to Google Calendar. Spec §10b gives the order: events and reminders, then the agenda widget, then write-out to Google, then the read-in overlay.

| Item | Status | Summary | Spec | Issue |
|---|---|---|---|---|
| Calendar events from the Alarms pane | Planned | Spec §10b. Dated, titled entries; reminders are ordinary schedules, so firing stays in one module | [Spec §10b, calendar events](https://github.com/Haakooto/Relay/wiki/Panes-Spec#10b--calendar-events-later) | [#14](https://github.com/Haakooto/Relay/issues/14) |
| Calendar widget (agenda, then month) | Planned | Spec §10b. Agenda as a native Glance list; month grid second | [Spec §10b, calendar events](https://github.com/Haakooto/Relay/wiki/Panes-Spec#10b--calendar-events-later) | [#15](https://github.com/Haakooto/Relay/issues/15) |
| Google Calendar link | Planned | Spec §10b. Through Android's CalendarContract (no OAuth): write Relay events out to a picked calendar, read Google events in as an overlay | [Spec §10b, calendar events](https://github.com/Haakooto/Relay/wiki/Panes-Spec#10b--calendar-events-later) | [#16](https://github.com/Haakooto/Relay/issues/16) |

## Bedtime

Replacing the stock Bedtime features, after a feasibility spike.

| Item | Status | Summary | Spec | Issue |
|---|---|---|---|---|
| Bedtime | Deferred | Feasibility spike first | [Spec §10, bedtime](https://github.com/Haakooto/Relay/wiki/Panes-Spec#10--bedtime-later) | [#12](https://github.com/Haakooto/Relay/issues/12) |

## Automation and assistants

Letting an on-phone assistant create alarms and timers in bulk. All entry points share one command layer.

| Item | Status | Summary | Spec | Issue |
|---|---|---|---|---|
| Automation: standard clock intents, batch import, AppFunctions | Deferred | Spec §12 | [Spec §12, automation and assistants](https://github.com/Haakooto/Relay/wiki/Panes-Spec#12--automation--assistants-later) | [#13](https://github.com/Haakooto/Relay/issues/13) |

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
