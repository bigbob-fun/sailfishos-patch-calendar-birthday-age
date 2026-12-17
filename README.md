# Birthdays: date and age on the home screen — Patchmanager patch for Sailfish OS

In the Events view, the Calendar widget lists a contact's birthday as "All day | First LAST", with neither the date nor the age. This patch shows the age the person turns on that day, the weekday and the date, and adds the ISO week number. Since 1.9, every other event uses the same two-line layout, and titles that do not fit scroll continuously.

Tested only on the **Jolla Phone (2026)** with **Sailfish OS 5.2.0.22**.

Discussion and feedback: https://forum.sailfishos.org/t/37700

![Version 1.9.4: long titles scroll (fake titles, town hidden)](screenshots/calendar-scrolling.gif)

Version 1.9.4 (fake titles, town hidden). Same recording as a video: [calendar-scrolling.mp4](screenshots/calendar-scrolling.mp4).

![Stock view and version 1.8.0 (fake names, town hidden)](screenshots/before-after.png)

Stock view (left) and version 1.8.0 of the patch (right), with fake names.

## What changes

| Where | Before | After |
|---|---|---|
| Birthday row | `All day │ First LAST` under a weekday header | cake icon, `First LAST (age) (week 51)` in the highlight colour, then `Weekday dd/mm/yy all day` underneath |
| Any other event | `11:35 │ Title` under a weekday header, long titles cut | calendar icon, `Title (week 52)` in the highlight colour, then `Weekday dd/mm/yy 11:35` (or `all day`) underneath |
| Long titles | cut with a fade | scroll continuously while the Events view is shown |
| Reminder | not shown | a small bell after the date |
| Week number | only if you subscribe to a week-number calendar, listed as an all-day event | computed (ISO 8601) and shown as a centred title above the widget, for the week of the first listed event |
| Today's date at the top | `Saturday 12 December 2026` | `Saturday 12 December 2026 (week 50)` |
| Week-number events from a calendar (`Week NN of YYYY`, `Semaine NN de AAAA`) | listed as all-day rows | hidden, since the title is now computed |
| Widget title | none | `Birthdays` when only birthdays are listed, otherwise `Calendar` |
| Weekday headers | one per day | none: the weekday is in each row's date line |

The age comes from the year in the birthday series (contactsd's "Birthdays" notebook, which uses the contact's birth date). The added texts are in French when the phone language is French, in English otherwise.

## Behaviour in detail

**Widget title** (next to the calendar icon)
- `Birthdays` when every upcoming event is a birthday; `Calendar` as soon as there is at least one other event, even if it is still behind "Show more...".
- Hidden week-number events do not count.

**Event titles**
- A birthday reads `First LAST (age) (week NN)`, any other event `Title (week NN)`. The age is the one reached that day.
- A title that fits stays still. A title that does not fit scrolls from right to left in an endless loop, without a pause, at a steady speed (2.5 times the font size per second).
- Only the title scrolls; the icon, the colour bar and the date line stay in place.
- Scrolling runs only while the Events view is shown. It restarts from the beginning of the title each time the view is shown again.
- A cancelled event stays struck through.

**Date line**
- `Weekday dd/mm/yy all day` for an all-day event, `Weekday dd/mm/yy 11:35` for the others (start time, in the phone's time format).
- Today's events read `Today` instead of the weekday. An event that began on an earlier day and is still running is listed as `Today`, with today's date.
- The bell follows the date when the event has a reminder, and is absent otherwise.

**Week numbers** (ISO 8601: weeks start on Monday, week 1 holds the first Thursday of the year)
- After today's date at the top: the current week.
- Centred title above the widget: the week of the first listed event, so it can be next week's number at the weekend.
- End of each title: the week of that event.

**Unchanged from stock**
- The widget lists up to 3 events of the next 7 days (4 if there are exactly 4), then "Show more..." for up to 6. It is not shown when there is no event.
- Tapping an event opens it in the Calendar app, after unlocking if the phone is locked.

## How it works

The patch touches three QML files:

- `/usr/lib64/qt5/qml/Sailfish/Calendar/CalendarWidgetDelegate.qml`: the two-line row, the scrolling title and the bell. A birthday is an all-day event whose instance id starts with `com.nokia.birthday/` or whose calendar is contactsd's birthday notebook. Its series start date (read with `org.nemomobile.calendar` `EventQuery`) gives the birth year; the same query tells whether an event has a reminder.
- `/usr/lib64/qt5/qml/Sailfish/Calendar/CalendarWidget.qml`: the week title, the icon line with its title, the hidden week-number rows and the spacing.
- `/usr/share/lipstick-jolla-home-qt5/eventsview/EventsViewList.qml`: the week number after today's date.

## Install

1. Install [Patchmanager](https://openrepos.net/content/patchmanager/patchmanager) 3.x.
2. As root, copy the `patch` folder to `/usr/share/patchmanager/patches/bigbob.fun-calendar-birthday-age/` (it must contain `patch.json` and `unified_diff.patch`).
3. In Settings → Patchmanager, apply **Birthdays: date and age on the home screen (bigbob.fun)**.
4. Restart the home screen (Patchmanager offers it). This closes the running apps.

To remove it, unapply the patch in Patchmanager and restart the home screen.

## Limits

- Only tested on the Jolla Phone (2026), Sailfish OS 5.2.0.22. The patch declares only that version as compatible.
- Scrolling redraws the screen all the time: on the Jolla Phone (2026), the home screen process used about 60 to 85 % of one core (out of 8) with the Events view open and a title scrolling. I have not measured how much of that comes from the patch. It stops when the view is hidden (0.1 % with the display off).
- The date line uses the `dd/mm/yy` format whatever the region settings.
- A hidden week-number event still takes one of the places in the list, so one event fewer may be shown before "Show more...".
- A contact whose birthday has no year would show a wrong age (not tested).

## Changes

**1.9.4** (since 1.8.0)

- Every event uses the two-line layout of the birthdays, with a calendar icon instead of the cake.
- Titles that do not fit scroll continuously.
- The reminder bell is shown for every event, right after the date and slightly smaller.
- The ISO week number of the event is added at the end of each title.
- No more weekday headers.

**1.8.0**: first published version.

## Licence

My changes are released under the BSD 3-Clause licence. The context lines inside `unified_diff.patch` come from Jolla's files and remain under their original licences (sailfish-components-calendar-qt5 and lipstick-jolla-home-qt5: proprietary, © Jolla Ltd.).

---

*(Written with help from Claude Code; tested and checked by me.)*
