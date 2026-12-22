---
name: collect-receivables
description: Review unpaid FormUp invoices and draft payment reminders. Use when the user asks who owes them money, about overdue invoices, accounts receivable, AR aging, or to chase payments.
---

# Collect receivables

Show the user who owes what and for how long, then help them ask for it. FormUp records invoices and payments; it does not move money, and neither does this skill.

## Get the picture

1. `ar_aging` for the total outstanding, the aging buckets and who owes the most.
2. `list_invoices` with `status: "overdue"` for the invoices past due. Use `client_query` for one client (leave off titles such as Mr. or Mrs.) or `project_id` for one job.
3. `get_invoice` when the user wants the line items or the payment history on one invoice.
4. `get_texts` with the client's `contact_id` to see whether anyone already asked.

These are office tools. If the sign-in is refused, tell the user their FormUp role does not include invoices and stop.

## Report

One table: client, invoice number, balance, due date, days late. Sort by days late, oldest first. Give the total at the bottom exactly as FormUp returned it.

## Draft reminders

Write a reminder per client that matches how late it is:

- A few days late: friendly, assumes it slipped by, names the invoice number and balance.
- A few weeks late: direct, asks for a payment date.
- Long overdue: firm and factual, asks for a call today. No threats and no legal language unless the user writes it.

Show every draft first. Send only the ones the user approves, with `send_text` and the client's `contact_id`. Then record the reminder with `log_client_activity`.

## When a payment comes in

Use `mark_invoice_paid` only when the user tells you the money arrived. It records the invoice as paid in FormUp. It does not charge a card or pull money from anyone.
