---
name: new-estimate
description: Create a FormUp estimate, send it to the client, and send the contract for e-signature. Use when the user asks to write, draft, price or send an estimate, quote or proposal, to reuse a past estimate, or to send a contract to sign.
---

# New estimate, sent and signed

FormUp estimates go out in three steps: create, review in the app, send. This skill walks all three and the contract after it.

## 1. Create the estimate

Work out who it is for:

- An existing client: find them with `list_clients` and use the `contact_id`.
- Someone new: pass `client_name` with their phone and email. FormUp adds the client record. If several clients share that name, FormUp returns the list; ask the user which one.

Work out the price:

- From the user's numbers: build `line_items`. Each has a `description` and either `quantity` with `unit_price`, or a flat `amount`, in dollars. Add a `unit` such as sq ft, LF or each when it applies.
- From a past job: find it with `list_estimates` and pass `from_estimate_id` to start from that scope and those prices.

Read the line items and the total back to the user, then call `create_estimate`. It saves the estimate in FormUp and sends nothing. Never invent a price: if the user did not give one and there is no past estimate to copy, ask.

## 2. Review it in FormUp

A new estimate has to be opened once in FormUp before it can be sent: Estimates, tap the estimate, Preview and send. That builds the document the client sees. Tell the user this is the next step and wait for them to say it is done.

## 3. Send it

When the user asks to send it, tell them who it goes to and how, then call `send_estimate` with the `estimate_id`. The `channel` is `email` by default, or `text`, or `both`. The address and phone number come from the estimate. The client gets a link to view and approve it online.

This really sends. Call it once, for the estimate the user named.

## 4. Contract for e-signature

When the client says yes:

1. `list_contract_templates` shows what can be sent. The `template_id` "main" is the company's main contract.
2. Tell the user which contract and which email address, then call `send_contract_for_signature` with the `template_id` and exactly one of `contact_id`, `estimate_id` or `project_id`. Use `extra_terms` for anything specific to this job.
3. `get_signature_status` with the `signature_request_id` shows whether it was sent, viewed or signed, and returns the signed PDF once it is signed.

Then move the estimate along with `update_estimate` so the pipeline is right.

## Roles

Creating and sending estimates and contracts is limited to managers and the office. If FormUp refuses, say the user's role does not include it and stop.
