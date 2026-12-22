---
name: morning-brief
description: Build a contractor's start-of-day brief from FormUp. Use when the user asks what is on today, for a morning or daily brief, what needs attention, or where the crews are.
---

# Morning brief

Give the owner or office manager one short page that answers: where is everyone today, what is slipping, and who needs a call. Everything comes from the FormUp tools. Read only: this skill changes nothing in FormUp.

## Gather

Call these and keep going if one is refused (see Roles below):

1. `get_schedule` for today. Leave `date` out to get today in the company's own time zone. Note any job marked `unassigned: true`: it is on the calendar with nobody on it.
2. `projects_overview` for active jobs that are behind schedule or have a pile of open tasks.
3. `clients_follow_ups` for follow-ups due today or earlier.
4. `get_texts` with no ids for the latest texts clients sent in.
5. `ar_aging` for who owes money and how late.
6. `estimate_pipeline` for open estimate value, only if the user cares about sales today.

## Write the brief

Keep it to what a person can read in a minute, in this order:

- **Today's jobs**: one line per job with start time, crew and address. Put unassigned jobs first and say so plainly.
- **Needs attention**: jobs behind schedule, overdue follow-ups, client texts with no answer, invoices past due. Name the client and the number of days.
- **Money**: total outstanding and the oldest few invoices.
- **Suggested first calls**: at most three, each with the reason.

Use the names and numbers FormUp returned. Do not round money, and do not guess at a figure a tool did not return. If a section has nothing, write "Nothing due" and move on.

## Roles

FormUp limits clients, texts, estimates and money to office roles (owner, admin, manager, office, estimator), and money to the roles the owner allowed. A crew member's sign-in will be refused on those tools. When that happens, leave the section out and say once which sections were skipped and why. Do not retry.

## After the brief

Offer the obvious next step and wait for a yes before doing it: schedule the unassigned job (`add_schedule_entry`), text a client back (`send_text`), or log a call (`log_client_activity`). Those change FormUp or reach a real customer, so show the exact wording first.
