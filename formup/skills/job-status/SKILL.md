---
name: job-status
description: Produce a status report for one FormUp job. Use when the user asks how a job or project is going, for a job summary or client update, about a job's budget, costs or profit, or what is left to do on a job.
---

# Job status

One page on one job: where it stands, what is left, and how the money looks.

## Find the job

If the user gave a name, client or address, call `list_projects` with it as the `query` and use the match. If more than one job matches, ask which. Never guess a `project_id`.

## Gather

1. `get_project` for the job, its open tasks and photo count.
2. `list_tasks` with the `project_id` and `only_open: true` for what is left.
3. `list_daily_reports` with the `project_id` for the last few field reports.
4. `schedule_range` for the next two weeks to see when the crew is back on it.
5. `project_financials` for contract value, estimated cost, receipts logged, projected profit, actual profit to date, collected and outstanding.
6. `list_expenses` with the `project_id` when the user asks where the money went.

Steps 5 and 6 are limited to the roles the owner allowed to see money. If they are refused, leave the money section out and say so once.

## Write the report

- **Status**: one sentence. On track, behind, or waiting on something, with the reason.
- **Done recently**: from the daily reports, in plain words.
- **Left to do**: open tasks, with due dates if they have them.
- **Next on site**: the next scheduled day and crew.
- **Money**: quote each figure by the name FormUp gives it. Projected profit is contract minus estimated cost. It is not cash in the bank, so never call it actual profit.

## Versions

- For the owner: everything above.
- For the client: status, done recently, left to do and next on site. Leave out costs, profit and internal notes.

## Follow-through

Offer, and wait for a yes: add a task (`create_task`), log a cost (`add_expense`), or schedule the next day (`add_schedule_entry`).
