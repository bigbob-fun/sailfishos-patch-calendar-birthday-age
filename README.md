# Birthdays: date and age on the home screen — Patchmanager patch for Sailfish OS

In the Events view, the Calendar widget lists a contact's birthday as "All day | First LAST", with neither the date nor the age. This patch shows the age the person turns on that day, the weekday and the date, and adds the ISO week number.

Tested only on the **Jolla Phone (2026)** with **Sailfish OS 5.2.0.22**.

Discussion and feedback: https://forum.sailfishos.org/t/37700

![Before and after (fake names, town hidden)](screenshots/before-after.png)

## What changes

| Where | Before | After |
|---|---|---|
| Birthday row | `All day │ First LAST` under a weekday header | cake icon, `First LAST (age)` in the highlight colour, a bell if the birthday has a reminder, then `Weekday dd/mm/yy all day` underneath |
| Week number | only if you subscribe to a week-number calendar, listed as an all-day event | computed (ISO 8601) and shown as a centred title above the widget, for the week of the first listed event |
| Today's date at the top | `Saturday 12 December 2026` | `Saturday 12 December 2026 (week 50)` |
| Week-number events from a calendar (`Week NN of YYYY`, `Semaine NN de AAAA`) | listed as all-day rows | hidden, since the title is now computed |
| Widget title | none | `Birthdays` when only birthdays are listed, otherwise `Calendar` |
| Days holding only birthdays | weekday header + rows | no separate header: the weekday is in each row's date line |

The age comes from the year in the birthday series (contactsd's "Birthdays" notebook, which uses the contact's birth date). The added texts are in French when the phone language is French, in English otherwise.

## How it works

The patch touches three QML files:

- `/usr/lib64/qt5/qml/Sailfish/Calendar/CalendarWidgetDelegate.qml`: the birthday row. A birthday is an all-day event whose instance id starts with `com.nokia.birthday/` or whose calendar is contactsd's birthday notebook. Its series start date (read with `org.nemomobile.calendar` `EventQuery`) gives the birth year.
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
- The date line uses the `dd/mm/yy` format whatever the region settings.
- A contact whose birthday has no year would show a wrong age (not tested).

## Licence

My changes are released under the BSD 3-Clause licence. The context lines inside `unified_diff.patch` come from Jolla's files and remain under their original licences (sailfish-components-calendar-qt5 and lipstick-jolla-home-qt5: proprietary, © Jolla Ltd.).

---

*(Written with help from Claude Code; tested and checked by me.)*
