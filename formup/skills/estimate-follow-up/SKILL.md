---
name: estimate-follow-up
description: Find FormUp estimates that were sent and never answered, and draft the follow-ups. Use when the user asks which estimates are still open, who to follow up with, to chase quotes, or how the sales pipeline looks.
---

# Estimate follow-up

Estimates that sit unanswered are the cheapest work a contractor can win back. Find them, rank them, and draft a short check-in for each. Nothing is sent without the user's yes.

## Find the open estimates

1. `estimate_pipeline` for the count and value in each stage and the win rate. This is the one-line summary at the top.
2. `list_estimates` for the open ones. Filter by `status` or `stage` if the user named one; otherwise read the list and keep the estimates that were sent and have no decision.
3. `get_estimate` on the ones worth chasing, for the scope, the total and when it was sent.
4. `get_texts` with the `estimate_id` to see the conversation so far, and `get_client` for the last contact and any follow-up note.

## Rank them

Order by what is most likely to close: recently viewed or replied, larger totals, and anything the client asked a question about. Say how many days each has been waiting. Leave out estimates the client already approved, signed or declined.

## Draft the follow-ups

Write one message per client, in the company's voice: short, by name, about their project, with one clear question. No pressure lines and no discount unless the user offers one. Show every draft to the user before anything goes out.

## Send only what the user approves

For each draft the user approves, pick the path they want:

- `send_estimate` with `follow_up: true` resends the estimate link as a check-in, with the draft as the optional `note`. The channel is email by default, or `text`, or `both`.
- `send_text` with the `estimate_id` sends the draft as a plain text from the company's business number.

Both really reach the customer. Tell the user who it goes to and how, then send. After sending, record it with `log_client_activity` and set the next follow-up date with `update_client` if the user gives one.

## Moving the estimate

When the user says a client said yes or no, use `update_estimate` to move the stage or status. Do not mark anything approved on a guess.
