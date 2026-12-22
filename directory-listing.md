# FormUp: Claude directory submission

Both submissions are made by hand at https://claude.ai/directory/manage, signed in to a paid Claude plan. Select Submit new. Submit the connector first, then the plugin, and pair them.

Rules checked on 2026-12-21 against claude.com/docs (connectors/building/submission, connectors/building/review-criteria, plugins/submit, plugins/pre-submission-checklist). The old routes (a pull request to anthropics/claude-plugins-official, the Console form) are closed.

## Submission 1: MCP connector

| Step | What to enter |
| - | - |
| 1. Connection | `https://tzykkmuspvunijeawxtm.functions.supabase.co/mcp`, or pick the FormUp custom connector already added to Claude. One URL for every user. |
| 2. Tools | Syncs by itself. Expect 45 tools: 30 read, 15 write, none flagged. If any are flagged for a missing title or annotation, the server update of 2026-12-21 (version 1.7.0) is not live yet. |
| 3. Listing | See Listing text below. |
| 4. Use cases | See Use cases below. Reads and writes: both. |
| 5. Company | FormUp LLC, https://useformup.com. Primary contact: the owner's email. |
| 6. Authentication | Sign-in required. OAuth. The server registers clients by itself (dynamic client registration), so there is no client ID or secret to enter. |
| 7. Data handling | The API is our own. No personal health data. No sponsored content. |
| 8. Test and launch | Confirm only after running every tool as a custom connector in Claude, signed in to the demo company (Cornerstone Flatwork LLC), never a real customer's company. Put no passwords in the portal. |
| 9. Compliance | Seven acknowledgements. Notes below. |
| 10. Review and submit | Read it over and submit. When it is approved, select Publish. |

### Listing text

**Name** (100 max): FormUp

**URL slug** (permanent once published): formup

**One-liner** (200 max): Construction management for contractors. Ask Claude about your jobs, schedule, crews, clients, estimates and invoices, and get the office work done.

**Description** (2,000 max):

FormUp is the app contractors run their business on: estimates, invoices, scheduling, time clock, crews, client records and e-signatures. Connect it to Claude and your company's records are one question away.

Ask what is on the schedule today and which jobs have nobody assigned. See which estimates are still waiting on an answer and have follow-ups drafted for you. Find out who owes you money and how late they are. Get a one-page status on any job, with open tasks, recent field reports and how the money looks against the budget.

Claude can also do the work, with your say-so: create an estimate from your numbers or from a past job, send it to the client, send the contract for e-signature, schedule a crew, add a task, log an expense, text a client from your business number, or post to team chat. Anything that changes your records or reaches a customer is marked so Claude asks first.

Claude sees only what your FormUp login is allowed to see. Client records, texts, estimates and invoices are limited to office roles, and money to the roles the owner chose. Crew members get the schedule, tasks and reports.

FormUp does not move money through Claude. Marking an invoice paid or logging an expense is a bookkeeping entry.

You need a FormUp account. Get the app at useformup.com.

**Categories** (1 to 5, pick the closest the portal offers): business operations, productivity, sales and CRM, finance, project management.

**Documentation URL**: https://github.com/thezeusexperience-lgtm/formup-claude-plugin/blob/main/formup/README.md (works once the repository is public)

**Privacy policy URL**: https://useformup.com/privacy-policy

**Support contact**: support@useformup.com

**Icon**: https://useformup.com/logo.png for the connector listing. The plugin carries its own copy as its icon file (560 by 560 PNG).

### Use cases

- Start-of-day brief: today's jobs, unassigned work, follow-ups due, overdue invoices.
- Sales follow-up: open estimates ranked, with check-ins drafted and sent on approval.
- Collections: accounts receivable by age, reminders drafted, payments recorded.
- Scheduling: the week by crew, gaps found, jobs put on the calendar.
- Job status: progress, open tasks and job costs for the owner, or a clean update for the client.
- Estimates and contracts: write an estimate, send it, send the contract to sign, check whether it was signed.

**What users need first**: a FormUp account that is an approved member of a company. Client and money tools need an office role.

### Compliance notes

| Acknowledgement | FormUp's position |
| - | - |
| Directory guidelines | Read the Software Directory Terms and Policy before ticking. |
| First-party API | Yes. The server reads and writes FormUp's own database. It sends texts and emails through the company's own connected number and mail account, as the app does. |
| Financial transactions | None. No tool charges, pays or transfers money. mark_invoice_paid and add_expense only record. |
| AI media generation | None. |
| Prompt injection | Tool descriptions say what each tool does and when a send is real. They do not direct Claude to other products or override its instructions. |
| Conversation data | The server receives only the inputs of each tool call. It does not ask for chat history or memory. |
| Public documentation | The plugin README. The repository must be public by the publish date. |

## Submission 2: Plugin bundle

| Field | What to enter |
| - | - |
| Repository | thezeusexperience-lgtm/formup-claude-plugin (on GitHub, private for now) |
| Plugin path | formup |
| Branch | main |

Select Validate, fix anything marked Blocking, then submit. The listing fields (icon, documentation, support, privacy policy, terms) are read from the plugin's manifest, so there is nothing else to type.

Data handling answers:

- Reads or stores personal data: yes, through the FormUp connector only. Client and team contact details are part of a contractor's records.
- Sends data to services other than its declared connector: no.
- Retention: the plugin stores nothing. FormUp keeps its own data as its privacy policy describes.
- Meant for people under 18: no.

Contact email: support@useformup.com. Four acknowledgements to read and tick.

The repository can stay private through validation and submission (the portal asks to install the Claude GitHub App on it and to confirm the upload for scanning). It has to be public before the listing can go live.

## Open items before publishing

1. **Server update.** Done 2026-12-21: version 1.7.0 is live with the title and the read-only or destructive annotation the directory requires on every tool. Check in the portal: the Tools step shows 45 tools and no flags.
2. **Server address.** The review criteria say the server's domain should match the service. FormUp's server answers on a supabase.co address, which is disclosed in the README. If a reviewer objects, the fix is to serve it from a useformup.com address.
3. **Privacy policy.** The policy at useformup.com/privacy-policy does not mention AI assistant connections. Proposed section:

   > **Connecting an AI assistant.** You can connect an AI assistant such as Claude or ChatGPT to your FormUp account. You sign in on a FormUp page and approve the connection; the assistant never receives your password. Once connected, the assistant can read and change the same records your FormUp role allows, and only when you ask it to. FormUp receives the request the assistant makes (for example a search term, a date, or the text of a message you asked it to send) and returns the result. FormUp does not receive your conversation with the assistant. What the assistant's provider does with the results is covered by that provider's own privacy policy. You can end the connection at any time by removing it in the assistant's settings or by revoking it in FormUp under Connect AI.

4. **Repository public.** Needed for the documentation link and for the plugin listing.
