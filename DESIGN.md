# Workout Scheduler ("Gantt") - Design Doc

Status: **Draft - in progress, not yet fully approved**
Date started: 2026-07-01

## 1. Context

Today, the summer workout schedule (which team trains when, at which location, with which coach) is planned entirely in a shared Google Sheet. More than 10 people (schedulers - base managers, general managers, admins) edit this sheet together. On top of the base schedule, events (camps, seminars, holidays, one-off events, org-wide disruptions like reserve duty) affect which workouts actually happen.

Reference screenshots of the current Google Sheet are in [`reference/sheet-screenshots/`](./reference/sheet-screenshots/). They show the sheet's structure: rows grouped by region/district ("מחוז"), team/location rows, day columns, colored cells for coach assignments, and highlighted cells for special events.

This project replaces that sheet with a purpose-built, shared scheduling tool inside the existing 5ed app (Expo/React Native + Supabase), directly wired to the real `team_workouts` data that coaches already see.

## 2. Goals

- Match the *look and feel* of today's sheet (region/team rows x day columns) so the 10+ schedulers don't need to relearn a new mental model.
- Solve the #1 pain point identified: **catching coach double-bookings and assignments during a coach's declared unavailability, live**, as the schedule is being built - instead of relying on someone noticing by eye.
- Support both the common case (one team, one coach) and the occasional joint/shared session (multiple teams + multiple coaches training together, e.g. a joint beach workout).
- Let coaches see their own upcoming assignments (including shared sessions they're staffing) and get notified when something affecting them personally changes.
- Let coaches (and managers) submit monthly unavailability constraints so schedulers know who's off-limits when, with live conflict-checking against those constraints while building the schedule.
- Overlay events (camps, seminars, holidays, one-off events, org-wide disruptions) as visual annotations on the grid.
- Support both a **week view** (detailed, editable grid) and a **month view** (compact overview, spot problem days at a glance, click through to the week).

## 3. Explicitly out of scope for v1

- Auto-generating recurring weekly schedules from a template. Schedule-building stays **manual, week by week**, matching today's workflow - this was a deliberate choice, not an oversight.
- A draft/publish gate before changes go live. Edits are **live immediately**; change notifications to coaches are **batched/delayed** instead, so schedulers can iterate without spamming coaches mid-edit.
- Auto-cancelling or auto-adjusting workouts when an event is created. For v1, events are **visual banners/annotations only** - schedulers decide manually whether to edit affected workouts.
- Resolving overlap with the existing draft `events-prd.html` PRD (a separate, already-drafted feature for optional, student-RSVP'd cross-team sessions where attendance doesn't count toward stats). This needs a conversation with Elad (the PRD's author) before we decide whether to merge data models. See "Open questions" below.

## 4. Data model

### New tables

| Table | Purpose | Key columns |
|---|---|---|
| `shared_sessions` | Groups multiple `team_workouts` into one joint session for display/coordination | `id`, `title`, `date`, `start_time`, `end_time`, `location`, `created_by`, timestamps |
| `shared_session_coaches` | Multiple coaches staffing a shared session | `shared_session_id`, `coach_id` |
| `coach_unavailability` | Declared unavailability (self-submitted by a coach, or entered by a manager) | `id`, `coach_id`, `start_date`, `end_date`, `start_time` (nullable), `end_time` (nullable), `note`, `created_by`, `created_at` |
| `schedule_events` | Lightweight org-wide annotations (holidays, one-off events, org disruptions) shown as banners on the grid | `id`, `title`, `start_date`, `end_date`, `type` (`holiday` \| `one_off` \| `org_disruption`), `target_teams`/`target_regions` (nullable - null means it affects everyone), `created_by`, timestamps |

### Extended tables

- `team_workouts`: add nullable `shared_session_id` -> `shared_sessions.id`, so a team's normal workout row can optionally be part of a joint session.

### Reused as-is

`team_workouts`, `team_workout_coaches`, `team_workouts_attendance`, `teams`, `profiles`. Seminars/camps (`seminars`, `competition_camp_teams`) feed into the same banner overlay as `schedule_events`, rather than duplicating that data into a new table.

### Why not reuse `events-prd.html`'s tables for `shared_sessions`

That PRD's `events` / `event_registrations` model is for **optional**, student-RSVP'd sessions that explicitly **don't** count toward attendance stats. Our `shared_sessions` concept is for **required** team training that happens to be joint - attendance from it must count toward normal team stats. Keeping them as separate tables for now avoids forcing incompatible semantics onto one model. This should be revisited with Elad; if it turns out the two concepts really are the same thing (or should share infrastructure), we can converge later since `shared_sessions` was deliberately kept lightweight.

## 5. Architecture decision: how the grid connects to real data

**Chosen approach: the grid edits `team_workouts` directly** (like today's `WorkoutManagementScreen` flow, just via a grid UI), with the new `shared_sessions` table as a lightweight grouping wrapper for the joint case.

Rejected alternative: a new dedicated `schedule_slots` table as the source of truth, auto-synced to `team_workouts` behind the scenes. Rejected because:
- The direct approach reuses everything that already works: attendance marking UI, coach assignment, attendance % stats, GM dashboards, push notifications - all already built around `team_workouts`.
- A separate synced layer means maintaining two data models that must always agree - a classic source of sync bugs, and roughly double the build effort. Given the summer timeline, that risk/time cost isn't justified without a strong reason.
- Since there's no draft/publish gate (edits are live), the "clean separation between planning and operational data" that the alternative would provide isn't actually needed.

## 6. Screens & navigation

- **New dedicated top-level tab** (e.g. "לוח אימונים" / Schedule Board), separate from the existing per-coach "אימונים" tab (`CoachWorkoutsScreen`), because this tool spans multiple teams/regions at once - a different job than a coach managing their own team.
  - `Base_Manager` / `General_Manager` / `Admin`: full edit rights, default-scoped to their own base, with a "show all" toggle to see everything (like the full sheet today).
  - `Coach`: same tab, but **read-only**, auto-scoped to their own team (cannot change scope or edit cells).
- The existing `CoachWorkoutsScreen` (coach's personal "my workouts" view) is **extended**, not replaced: it should also show shared sessions the coach is staffing, in addition to their own team's workouts. No new screen needed for this.
- Responsive: prioritized for **web** editing (dense grid, mouse/keyboard), usable on **mobile** for viewing and lighter editing.

### Grid UI concepts (validated via interactive HTML mockups - see [`mockups/`](./mockups/))

- **Team-centric grid** (rows = region -> team, columns = days), matching the current sheet's structure.
- **"לפי קבוצה" / "לפי מאמן" toggle** (by team / by coach) - flips the same grid to coach-rows, instantly surfacing anyone double-booked that week.
- **שבוע / חודש (week / month) toggle**:
  - Week = the detailed, editable grid.
  - Month = compact calendar overview with small status chips per day (normal / shared / conflict / event); click a day to jump into that week's detailed grid.
- **Scope toggle** ("🏠 הבסיס שלי בלבד" / "🌍 מציג הכל") - default to the scheduler's own base/region, one click to see everything.
- **Live conflict checking** when assigning a coach to a slot:
  - Red warning if the coach is already booked elsewhere at an overlapping time.
  - Orange/dashed warning if the coach has declared themselves unavailable at that time (via `coach_unavailability`).
- **Shared/joint session cells** are visually distinct (different color/border), showing multiple coaches and team count.
- **Event banner** across the top of the grid for the relevant date range, when a `schedule_events` (or seminar/camp) row overlaps the visible range.

## 7. Coach unavailability constraints

- A constraint represents **unavailability** (blackout time), not a positive availability preference. It can be either:
  - A whole date range (e.g. vacation, reserve duty), or
  - Specific individual dates/time slots.
- **Monthly reminder flow**: mid-month, a push notification prompts relevant people to submit unavailability for next month. (Reuses the existing cron -> edge-function -> push pattern already used for other reminders, e.g. `hamesh-reminder`.)
- **Who gets prompted**: `Coach`, `Base_Manager`, `General_Manager` (managers are often personally coaching sessions too, not just scheduling).
- **Enforcement**: not a hard block - if a scheduler assigns a coach during their declared unavailable time, the cell is flagged clearly (red/bold) with an explicit message that the coach marked themselves unavailable then. The scheduler can still proceed if they know better (e.g. the coach's situation changed), but can't miss it.

## 8. Notifications

- **Monthly constraint reminder**: mid-month push to `Coach` / `Base_Manager` / `General_Manager` to fill in next month's unavailability.
- **Change notifications to coaches**: triggered only when a change affects whether/when the coach personally needs to show up - i.e. they're added/removed as coach on a workout, or the date/time changes. Minor edits (e.g. a location typo fix) do **not** trigger a notification.
- **Batching**: since edits are live and schedulers iterate a lot while building a week, change notifications are **batched/delayed** (not sent per keystroke) so coaches aren't spammed mid-edit.

## 9. Events overlay

Four categories of "events" identified as needing to show up on the schedule:

1. **Seminars / competition camps** - already exist as data (`seminars`, `competition_camp_teams`).
2. **National holidays / chagim.**
3. **One-off special events** for specific teams (ad hoc, not in any existing table today).
4. **Org-wide disruptions** (e.g. reserve duty call-ups affecting multiple coaches at once).

For v1: all of these render as a **banner/highlight overlay** on the grid for the affected date range and teams/coaches. Schedulers see it and **manually** decide whether to edit/cancel affected workouts - no automation for v1 (see "Out of scope" above).

## 10. Roles & permissions

| Action | Roles |
|---|---|
| Edit the schedule grid (assign coaches, create/edit slots) | `Base_Manager`, `General_Manager`, `Admin` |
| View the schedule grid (read-only, scoped to own team) | `Coach` |
| Submit monthly unavailability constraints | `Coach`, `Base_Manager`, `General_Manager` |
| See own upcoming workouts (incl. shared sessions) | `Coach` (via extended `CoachWorkoutsScreen`) |

## 11. Open questions / risks

1. **Overlap with `events-prd.html`** - needs a conversation with Elad to decide whether `shared_sessions` and that PRD's `events` entity should eventually converge. Not blocking v1, since `shared_sessions` is deliberately lightweight.
2. Exact visual design polish (colors, spacing, iconography) beyond the throwaway HTML mockups is not finalized - those mockups were for validating direction/layout only, not final UI.
3. Full functional requirements for `schedule_events` (who can create them, targeting rules, etc.) haven't been detailed yet - only the concept and its display-only behavior for v1.
4. Detailed screen-by-screen and API/RPC design (e.g. a `get_schedule_board` RPC analogous to the existing `get_workout_status_board`) hasn't been written yet.

## 12. Mockups

Two interactive throwaway HTML mockups were built during brainstorming to validate direction (not production code, not final visual design):

- [`mockups/scheduler-mockup.html`](./mockups/scheduler-mockup.html) - initial team-grid with live conflict detection modal, shared session example, by-coach toggle, base-scope toggle.
- [`mockups/scheduler-mockup-v2.html`](./mockups/scheduler-mockup-v2.html) - adds the week/month scope toggle with a compact month overview.

Open these directly in a browser to view them.
