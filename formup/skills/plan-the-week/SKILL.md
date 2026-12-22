---
name: plan-the-week
description: Lay out the crew schedule for a week from FormUp and find the gaps. Use when the user asks about this week's or next week's schedule, where a crew is, who is free, or to schedule jobs.
---

# Plan the week

Show the week the way a dispatcher needs it: every day, every crew, and what is missing.

## Read the schedule

1. `schedule_range` with `start_date` and `end_date` (YYYY-MM-DD) for the week the user means. Ask which week only if it is truly unclear; "this week" and "next week" follow the calendar.
2. `list_crews` for the crews, their members and lead.
3. `crew_schedule` for one crew on one date when the user asks about a single crew.
4. `projects_overview` for active jobs, their end dates and the next day each is scheduled.
5. `team_hours` with `week: "this"` or `"last"` when the user wants hours against the plan.

## Lay it out

A table with one row per day and one column per crew. In each cell: the job, the start time and the address. Under the table list:

- **Unassigned**: jobs on the calendar with nobody on them (`unassigned: true`).
- **Open crews**: crews with a free day.
- **Not scheduled**: active jobs with no day on the calendar, especially ones near their end date or marked behind.

## Fill the gaps

Suggest a fix for each gap: which crew, which day, and why. Wait for the user to agree before changing anything.

To schedule, call `add_schedule_entry` with the `date`, the `project_id` from `list_projects` (or the `project_name`), optional `start_time` and `end_time` as HH:MM, and `crew` to assign that crew's members. Scheduling is limited to managers and the office. Confirm each entry back to the user after it saves.

If the user wants the crew told, offer `post_team_message` with the `channel` set to the crew name. It posts to team chat and sends a push notification, so show the message first.
