# Edulink One for Home Assistant

[![Marketplace Custom](https://img.shields.io/badge/Marketplace-Custom-41BDF5.svg)](https://www.home-assistant.io/integrations/marketplace/#custom-repositories)
[![GitHub Release](https://img.shields.io/github/v/release/carpet/edulink)](https://github.com/carpet/edulink/releases)
[![Validate](https://github.com/carpet/edulink/actions/workflows/validate.yml/badge.svg)](https://github.com/carpet/edulink/actions/workflows/validate.yml)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2026.10%2B-41BDF5?logo=home-assistant)](https://www.home-assistant.io/)
[![License](https://img.shields.io/github/license/carpet/edulink)](https://github.com/carpet/edulink/blob/main/LICENSE)

Unofficial Home Assistant integration for [Edulink One](https://www.edulinkone.com/), the UK school parent/learner portal. Provides homework, timetable, catering and clubs sensors, optional achievement, behaviour and attendance sensors, unread message counts, plus calendars and a homework to-do list, for each child on a parent account (or for a learner's own account).

Not affiliated with or endorsed by Edulink One or its developers. Edulink has no public API: this integration uses the same JSON-RPC calls as the Edulink website and may break if they change.

## Installation (Marketplace)

[![Open your Home Assistant instance and open this repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=carpet&repository=edulink&category=integration)

Edulink One is not in the Marketplace catalogue, so add it as a custom repository. Use the button above, or add it manually:

1. **Settings, Marketplace**, **Add from link**, enter `https://github.com/carpet/edulink`, choose type **Integration** if asked, then **Add**. Adding a custom repository needs a GitHub connection, which the Marketplace sets up for you the first time.
2. Open the repository's page and select **Install**. Restart Home Assistant if the Marketplace asks you to.
3. **Settings, Devices & services, Add integration, Edulink One**, unless the setup page opened by itself after installing.
4. Enter your school's postcode or Edulink school code, then your Edulink username and password. Parent accounts with several children can choose which to add.

The Marketplace replaced HACS in Home Assistant 2026.11 and migrates HACS installations of this integration automatically, so there is nothing to do if you already had it. On 2026.10, install through HACS instead: three-dot menu, **Custom repositories**, add `https://github.com/carpet/edulink` as type **Integration**.

Schools that only allow Microsoft sign-in are not supported.

Your Edulink username and password are stored in Home Assistant's config entry storage. They are needed because Edulink sessions expire after about two hours idle.

## Entities

One device per child. Entities are only created for modules your school has enabled.

**Timetable** (updated every 6 hours and at midnight; time-based states recalculated on the minute. If an update fails, entities keep using the cached timetable while it still covers today)

| Entity | Description |
|---|---|
| `sensor.<child>_current_lesson` | Subject, or `Registration`, `Break`, `Not in school`. Attributes: room, period, start, end |
| `sensor.<child>_next_lesson` | Next lesson's subject (looks ahead across days, or only to the end of today if you turn on "Next lesson is today only" in the options). Same attributes |
| `sensor.<child>_school_day_start` / `_school_day_end` | Today's first/last period, or the next school day's once today has finished |
| `sensor.<child>_next_school_day` | Next date after today with a timetable. Attribute `lessons` |
| `sensor.<child>_lessons_today` / `_lessons_tomorrow` | Number of lessons that day (0 at weekends and holidays). Attribute `lessons` |
| `sensor.<child>_timetable_week` | Week letter for schools on a multi-week cycle (A/B), for the current or next school day |
| `sensor.<child>_kit_today` / `_kit_for_next_school_day` | Number of kit reminders for today's lessons / the next school day's, from the kit rules in options. Attributes: `items` (for example `PE kit`), `date` |
| `binary_sensor.<child>_school_today` / `_school_tomorrow` | On if there is a timetable that day. Holidays are detected automatically. School today stays on until midnight, or turns off when the last lesson ends if you turn on "School today ends after the last lesson" in the options |
| `calendar.<child>_timetable` | One event per lesson |

**Homework** (every 30 minutes, every 2 hours between 22:00 and 06:00; due today/tomorrow roll over at midnight)

| Entity | Description |
|---|---|
| `sensor.<child>_homework_outstanding` | Homework not marked complete and due within the next 7 days (set in options). Attribute `homework` lists them, each with `days_until_due` |
| `sensor.<child>_homework_urgency` | `today` (also when outstanding homework is already past its due date), `tomorrow`, `later` or `none`, from the soonest outstanding homework. Handy for colouring cards. `_due_today` counts only homework due that exact day, so it can be 0 while urgency is `today` |
| `sensor.<child>_homework_due_today` / `_due_tomorrow` | Outstanding homework due that day |
| `sensor.<child>_next_homework_due` | Earliest due date, with subject, task, status and description |
| `sensor.<child>_overdue_homework` | Disabled by default. Incomplete homework due in the last 14 days. Many schools do not track submission in Edulink, so this can be noisy |
| `todo.<child>_homework` | Current homework as a to-do list. Ticking an item marks it submitted in Edulink, and unticking it reverses that. Nothing else about an item can be edited |
| `calendar.<child>_homework` | All-day events on due dates. Homework marked submitted is left out unless you turn on "Show submitted homework in the calendar" in the options |

**Catering** (every 15 minutes 07:30 to 16:00 on school days, otherwise every 2 hours. School holidays are taken from the timetable, so catering polls slowly during half-term)

| Entity | Description |
|---|---|
| `sensor.<child>_catering_balance` | Balance in GBP |
| `binary_sensor.<child>_low_catering_balance` | On below the threshold set in options (default £5) |
| `sensor.<child>_last_purchase` | Time of last purchase. Attributes: items, total. Edulink only lists about the last four weeks of transactions, so this keeps the last value it saw (also across restarts) instead of going unknown |
| `sensor.<child>_spent_today` / `_spent_this_week` | Spend since midnight / Monday. Recorded as long-term statistics (resetting daily / weekly), so a statistics graph can chart spend per day or week. Spent today has attributes `purchases` and `items` (item names bought today) |
| `sensor.<child>_last_top_up` | Time of the last top-up. Attribute `amount`. Kept in the same way as the last purchase |
| `sensor.<child>_last_top_up_amount` | Amount of the last top-up in GBP. Kept in the same way as the last purchase |

**Clubs** (every 12 hours)

| Entity | Description |
|---|---|
| `sensor.<child>_next_club_session` | Start of the next session of a club the child belongs to. Attributes: `club`, `clubs` (names of the child's clubs). Edulink only gives the next session of each club, not a schedule |
| `sensor.<child>_club_sessions` | Number of club sessions still to come. Attribute `sessions` lists them, earliest first: `club`, `start`, `location` (at most one per club) |
| `sensor.<child>_<club name>` | One per club the child belongs to, named after the club: start of its next session. Attribute `location`. Unknown once a session starts, until Edulink gives the next one at the following poll. Sensors are added when the child joins a club and removed when they leave |

**School record** (every 12 hours. Disabled by default: enable them under the child's device if you want them)

| Entity | Description |
|---|---|
| `sensor.<child>_achievement_points_this_year` | Sum of achievement points since the academic year started (1 September by default, set in options). Recorded as a total that resets each year |
| `sensor.<child>_achievements_this_week` | Achievements since Monday |
| `sensor.<child>_last_achievement` | Date of the most recent achievement |
| `sensor.<child>_behaviour_events_this_year` | Behaviour events since the academic year started |
| `sensor.<child>_last_behaviour_event` | Date of the most recent behaviour event |
| `sensor.<child>_last_absence` | Most recent date marked absent in the attendance Edulink returns (recent months) |

Only counts, points and dates are exposed. Staff comments, incident details, lesson information, staff names and absence reasons are never read into Home Assistant. There is no attendance percentage, because the meaning of Edulink's monthly attendance counts has not been confirmed.

**Account** (device "Edulink One", every 30 minutes; not created if the account is not allowed to read these counts)

| Entity | Description |
|---|---|
| `sensor.edulink_one_new_messages` | Unread messages in Edulink |
| `sensor.edulink_one_new_forms` | New forms to complete |
| `sensor.edulink_one_new_noticeboard_items` | New noticeboard items |

These counts are relative to what has been seen in the Edulink app or website, so reading the items there clears them. If you add more than one Edulink account, each gets its own "Edulink One" device, and the second account's entity ids end in `_2` (for example `sensor.edulink_one_new_messages_2`).

Edulink returns the catering balance in pounds, as a whole number when there are no pence and a decimal otherwise (for example `13.5` for £13.50).

## Options

- Low-balance threshold (default £5).
- Homework update interval (default 30 minutes).
- Outstanding homework look-ahead: how many days ahead the outstanding homework and urgency sensors look (default 7).
- Show submitted homework in the calendar (default off).
- School today ends after the last lesson (default off): turns the School today sensor off when the day's last lesson has ended, instead of at midnight. School tomorrow is not affected.
- Next lesson is today only (default off): leaves the Next lesson sensor empty once the day's last lesson has started, instead of looking ahead to the next school day. Useful for a dashboard card that should disappear at the end of the day rather than show Monday's first lesson on a Friday afternoon.
- Kit reminders: one `subject keyword = item` rule per line. A keyword matches whole words in a lesson's subject, ignoring case. The defaults are:
  ```
  Physical Education = PE kit
  PE = PE kit
  Food = Food Tech ingredients
  Art = Art materials
  ```
  Clear the box to turn kit reminders off.
- Daytime catering update interval (default 15 minutes).
- Academic year start month (default 9, September): when achievement points and behaviour events this year reset.

## Example automations

```yaml
# Homework reminder at 18:00 if anything is due tomorrow
automation:
  - alias: Homework due tomorrow
    triggers:
      - trigger: time
        at: "18:00:00"
    conditions:
      - condition: numeric_state
        entity_id: sensor.alex_homework_due_tomorrow
        above: 0
    actions:
      - action: notify.mobile_app_phone
        data:
          title: Homework due tomorrow
          message: >
            {{ state_attr('sensor.alex_homework_due_tomorrow', 'homework')
               | map(attribute='subject') | join(', ') }}

  # Kit reminder the evening before (PE kit, ingredients and so on)
  - alias: Kit for tomorrow
    triggers:
      - trigger: time
        at: "19:30:00"
    conditions:
      - condition: state
        entity_id: binary_sensor.alex_school_tomorrow
        state: "on"
      - condition: numeric_state
        entity_id: sensor.alex_kit_for_next_school_day
        above: 0
    actions:
      - action: notify.mobile_app_phone
        data:
          message: >
            Pack for tomorrow:
            {{ state_attr('sensor.alex_kit_for_next_school_day', 'items') | join(', ') }}

  # Low dinner money
  - alias: Low catering balance
    triggers:
      - trigger: state
        entity_id: binary_sensor.alex_low_catering_balance
        to: "on"
    actions:
      - action: notify.mobile_app_phone
        data:
          message: "Catering balance is £{{ states('sensor.alex_catering_balance') }}"
```

After a failed update the integration retries after 15 minutes, doubling the wait after each further failure up to 2 hours (or the module's normal interval, if longer). If Edulink rate-limits a request, nothing more is sent for that module until the wait Edulink asks for has passed. If one child's data fails to load, the other children are unaffected and the failing child keeps their last values. Clubs, school record and account counts are optional: if one of them fails, its entities are unavailable until it recovers, and the rest of the integration loads as normal.

## Privacy

The integration is read-only apart from one action: ticking or unticking a homework item in the to-do list marks it submitted or not submitted in Edulink, as the Edulink website does. It reads timetable, homework, catering and clubs data, account unread counts, and, if the school enables them, achievement, behaviour and attendance records. It never reads medical, personal or document data.

Achievement, behaviour and attendance entities are disabled by default, so nothing about a child's school record is stored until you enable them. They expose counts, points and dates only.

Be aware of what ends up in Home Assistant's history. Sensor attributes include lesson subjects and rooms, homework subjects, tasks and descriptions, catering items bought, and club names and locations. Home Assistant's recorder keeps attributes along with states, so these are stored in your database and backups. Homework descriptions are the exception: they are teachers' free text and can mention staff, so they are excluded from the recorder. Teacher names are deliberately kept out of sensor attributes otherwise; they appear only in calendar event descriptions, which Home Assistant also excludes from the recorder. Exclude entities from the recorder if you do not want this history. The last purchase and last top-up sensors also keep their last value and attributes (items, total and amount) in Home Assistant's restore-state storage, so that they survive a restart. That storage is separate from the recorder and is included in backups, so excluding the entities from the recorder does not remove it. Disable those entities if you do not want it stored.

Diagnostics downloads contain counts only, never names, homework text or purchases.

## Development

```bash
pip install pytest-homeassistant ruff==0.17.8
pytest
ruff check . && ruff format --check .
```

CI also applies Home Assistant's `package_constraints.txt` for the matching version, so its dependency versions can differ from a plain local install.

Tests use synthetic fixtures in `tests/fixtures/`.
