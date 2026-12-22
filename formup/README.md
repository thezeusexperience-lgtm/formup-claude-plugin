# FormUp for Claude

![FormUp logo](logo.png)

FormUp is construction management software for contractors: estimates, invoices, scheduling, time clock, crews, client records and e-signatures in one app. This plugin connects Claude to your FormUp company so you can ask about your jobs and get office work done in plain language.

Ask things like:

- "What's on the schedule today, and is anything unassigned?"
- "Which estimates are still waiting on an answer? Draft a follow-up for each."
- "Who owes us money and how late are they?"
- "How is the Miller patio job doing against its budget?"
- "Write an estimate for Dana Smith from the last stamped patio we did."
- "Put the Oak Street pour on Thursday at 7 with the flatwork crew."

## What you need

- A FormUp account. Get the app at [useformup.com](https://useformup.com).
- Claude with plugin or connector support.

Claude sees exactly what your FormUp login is allowed to see. Clients, texts, estimates and invoices are limited to office roles (owner, admin, manager, office, estimator). Money is limited to the roles the company owner allowed. A crew member who connects gets the schedule, tasks, reports and team tools, and nothing else.

## Install and connect

1. Install the FormUp plugin from the Claude directory.
2. The first time Claude uses FormUp, a FormUp sign-in page opens. Sign in with your FormUp email and password and approve the connection.
3. Ask Claude: "What's on my FormUp schedule today?"

To disconnect, remove the connector in Claude's settings. Access ends as soon as it is removed.

## What is in this plugin

The plugin holds no program code. It has two parts:

1. **A pointer to the FormUp server**, in the file named .mcp.json. Claude talks to FormUp's own server over HTTPS and nothing else.
2. **Six skills**, which are plain-text instructions that teach Claude how contractors use FormUp:

| Skill | What it does |
| - | - |
| morning-brief | Today's jobs, what is slipping, who needs a call |
| plan-the-week | The week by day and crew, with the gaps |
| job-status | One page on one job: progress, what is left, the money |
| new-estimate | Create an estimate, send it, send the contract to sign |
| estimate-follow-up | Estimates with no answer, ranked, with drafted follow-ups |
| collect-receivables | Unpaid invoices by age, with drafted reminders |

## Tools

The FormUp server offers 45 tools. Thirty only read. Fifteen create, change or send something, and Claude is told which is which so it can ask you first.

**Read only**

| Area | Tools |
| - | - |
| Search | search, fetch |
| Jobs | list_projects, get_project, projects_overview |
| Schedule and crews | get_schedule, schedule_range, list_crews, crew_schedule, crew_hours |
| Team | list_team, team_hours, list_tasks, list_daily_reports, recent_activity |
| Clients | list_clients, get_client, clients_follow_ups, get_texts |
| Estimates and contracts | list_estimates, get_estimate, estimate_pipeline, list_contract_templates, get_signature_status |
| Money | list_invoices, get_invoice, ar_aging, company_financials, project_financials, list_expenses |

**Create, change or send**

| Tool | What it does |
| - | - |
| create_task, complete_task | Add a task to a job, mark a task done |
| add_schedule_entry | Put a job on the calendar for a day and crew |
| submit_daily_report | File a daily field report |
| post_team_message | Post to team chat, with a push notification to the team |
| create_client, update_client, log_client_activity | Add or update a client or lead, log a call or note |
| send_text | Send one text message to one client or teammate from the company's business number |
| create_estimate, update_estimate | Save a new estimate, move an estimate to a new stage |
| send_estimate | Email or text the client a link to view and approve the estimate |
| send_contract_for_signature | Email a contract for e-signature through FormUp Sign |
| mark_invoice_paid | Record an invoice as paid |
| add_expense | Log a job expense |

Three tools reach people outside your company: send_text, send_estimate and send_contract_for_signature. Claude shows you who it goes to and the wording before it sends.

FormUp does not move money through Claude. mark_invoice_paid and add_expense are bookkeeping entries only.

## Privacy and data

- **Where your data goes.** Claude calls the FormUp server at `https://tzykkmuspvunijeawxtm.functions.supabase.co/mcp`. FormUp's backend runs on Supabase, which is why the address ends in supabase.co. The plugin contacts no other service, runs no code on your computer, and has no hooks or scripts.
- **Sign-in.** OAuth 2.1 with PKCE. You sign in on FormUp's own page. Claude never sees your password. It holds an access token that expires and refreshes, and that you can revoke by removing the connector.
- **What Claude receives.** Only the results of the tools it calls for you, limited by your FormUp role. This can include names, phone numbers, emails and addresses of your clients and team, because that is what a contractor's records contain.
- **What FormUp receives from Claude.** The tool name and the inputs for each call, such as a search term, a date or the text of a message you asked it to send. FormUp does not receive your conversation.
- **Retention.** Connecting Claude stores nothing new beyond the connection record and a last-used time. Your FormUp data is kept as described in the privacy policy.

Privacy policy: [useformup.com/privacy-policy](https://useformup.com/privacy-policy). Terms: [useformup.com/terms](https://useformup.com/terms).

## Support

Email support@useformup.com, or open an issue on this repository.

## License

The contents of this plugin are released under the MIT License. See the LICENSE file. The FormUp app and service are covered by FormUp's own terms.
