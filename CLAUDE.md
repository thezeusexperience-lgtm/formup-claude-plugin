# FormUp plugin for Claude

## What this is
- The FormUp plugin bundle for Anthropic's Claude directory. Started 2026-12-21 when Pat asked to get FormUp "submitted properly as an official claude plugin directory".
- The plugin is the `formup/` folder: `.claude-plugin/plugin.json`, `.mcp.json` (points at the FormUp MCP server), `skills/` (six skills), `README.md`, `LICENSE`. The listing icon is `.claude-plugin/icon.png`: the portal wants it there, and refuses a version whose README or any other file names a bundled image. People who install the plugin get only that folder.
- Repo-root files are not part of the plugin: this handbook, `AGENTS.md`, `README.md`, `directory-listing.md` (the text for every field of the portal's two forms, plus open items).
- This repository will be public. Nothing private goes in it: no customer names, no company ids, no tokens, no test logins.

## Where the server lives
- The MCP server is the `mcp` edge function in the app repo, `~/Projects/form-up-app/supabase/functions/mcp/index.ts`, Supabase project `tzykkmuspvunijeawxtm`. Its rules are in that repo's `CLAUDE.md`.
- Addresses since 2026-12-22: `https://mcp.useformup.com/mcp` is the one to name everywhere (a FormUp host with a FormUp favicon; Vercel project `formup-mcp-host`, folder `~/Projects/formup-mcp-host`, which has its own `CLAUDE.md`). The first address, `https://tzykkmuspvunijeawxtm.functions.supabase.co/mcp`, keeps working for good and must not be redirected or retired: people are connected on it.
- Tool titles and read-only or destructive annotations live in `supabase/functions/_shared/mcpToolMeta.ts` there. A new tool needs a row in that file and, if contractors will use it through Claude, a line in `formup/README.md` here.
- The tool lists and counts in `formup/README.md` and `directory-listing.md` (45 tools: 30 read, 15 write) must match the server.

## How submission works (checked 2026-12-21)
- The only route is the portal at https://claude.ai/directory/manage on a paid Claude plan. Pull requests to anthropics/claude-plugins-official are not read.
- Two submissions: the server as an MCP connector, then this repo as a Plugin bundle with plugin path `formup`. Pair them.
- Submitting means ticking legal acknowledgements. That step is Pat's.
- The repo may stay private through validation and submission; it must be public before the listing goes live.
- After the listing is live, a push to `main` is a new plugin version: it is scanned again. Raise `version` in `plugin.json` with every change.

## State on 2026-12-21
- Server version 1.7.0 (titles and annotations on all 45 tools) is live: deployed on Pat's "go" and checked against the local source.
- This repo is on GitHub as `thezeusexperience-lgtm/formup-claude-plugin`, private, branch `main`, pushed on the same "go". The manifest's repository, documentation and support links use that name; change all three together if the repo moves. Making it public is Pat's call.
- Portal forms filled on 2026-12-21 (Pat: "Fill the forms"), nothing submitted. The drafts live only in the two Chrome tabs they were typed in; closing a tab loses that draft, and `directory-listing.md` has the text to retype.
  - Connector form (7 steps in the portal, not the 10 the docs list): filled through Compliance. The portal read 45 tools, 30 read-only and 15 write, none flagged. Categories chosen: Productivity, Sales and marketing. Icon: https://useformup.com/logo.png. Left for Pat: the "I have run every tool" box, the seven policy boxes, Review and submit.
  - Plugin form (6 steps): filled through Compliance on Pat's "Tick it and continue". The upload-consent box for the private repo is ticked. Validation passed with 5 warnings, all expected (the four listing URL fields and `icon` are read only by the directory). The first run said "will be refused" because the README showed the bundled logo; fixed by moving it to `.claude-plugin/icon.png`. Data handling answers: reads and stores personal data, no other services, retained longer than 30 days (records Claude creates stay in FormUp), not for under 18. Auto-publish was on by default and left on. Left for Pat: the four boxes on Compliance, Review and submit.
  - The Content step shows the server as Unregistered and says its address "looks like the directory listing supabase". It becomes registered once the connector is submitted. This is the visible cost of the supabase.co address.
  - Names on the listing (Pat, 2026-12-22: "we want to say FormUp app, not the Zeus experience"): the public page's "By" and "Developer" lines come from `author.name` in `plugin.json`, checked against two published plugins whose GitHub owner has a different name. It is "FormUp app" from version 1.0.2. The GitHub owner name shows in two places only: the portal's own header ("by thezeusexperience-lgtm", seen by Pat alone) and the public page's Source link. Removing it from the Source link takes a GitHub organization for FormUp and a new submission, because a submission cannot change its repository.
- Submitted 2026-12-21: Pat ticked the acknowledgements and submitted both ("both submitted"). Seen in the portal right after: the connector "In review" (a reviewer is checking the listing), the plugin "Scanning" (security scan running). Status and reviewer feedback are at https://claude.ai/directory/manage; review mail goes to Pat's Claude sign-in address.
- While the plugin is with Anthropic, do not push to `main` unless it is a fix for a finding: every push is a new version and a new scan. This note was committed locally and left unpushed for that reason; it rides along with the next real change.
- After approval: select Publish on each listing. The plugin cannot be published until the repo is public.
- A few minutes after submitting, the connector was Approved ("Ready to publish") and shows the FormUp logo. The plugin's Listing tab reads its icon from `.claude-plugin/icon.png`; its page showed a letter placeholder while the scan was still running.
- Inside Claude the connector's icon is the favicon of the server's address. On supabase.co that is Supabase's icon; the custom icon replaces it in the directory listing only. The FormUp address (2026-12-22) serves the FormUp mark at `/favicon.ico`; the icon in Claude changes only after the listing names that address, and Claude may keep the old icon cached for a while. Not yet seen changed.
- Privacy policy: section 4.1 "Connecting an AI Assistant" went live on useformup.com on 2026-12-21 (Pat: "if privacy policy needs updating on website, do it and deploy vercel"). Source folder: `~/Projects/formup-next-site-deployed-2026-12-21`.
- Published 2026-12-21 (Pat: "Yes, publish"): the repo was made public and the connector's Publish was selected. The connector shows "Published. Live in the directory"; the portal says a new listing can take up to an hour to appear. Its page is https://claude.ai/directory/manage/formup.
- Plugin after that: its security scan had passed on `b32aea3`, but it could not go live from a private repo. With the repo public, "Submit latest version" was selected on its page (https://claude.ai/directory/manage/plugins/968cded4-a368-469d-af6e-190717f7e4ff) and the check was still running when last seen. Next: the directory policy result, possibly a reviewer, then Publish.
- Address change (Pat, 2026-12-21: "yes build it"; 2026-12-22: "yes" to changing the listing, pushing and resubmitting): `.mcp.json` names `https://mcp.useformup.com/mcp` and `plugin.json` is version 1.0.1. The order that was followed: the connector listing's Server URL was changed in the portal first (full editor, Connection & authentication), then this repo was pushed once. The portal keeps the old address live until a reviewer approves the edit, and says organizations already connected on the old address stay on it until they disconnect and connect again.
- 2026-12-22: the connector is live in the directory at https://claude.ai/directory/formup (labelled Community). The plugin's version 1.0.0 (`b32aea3`) was refused by the automated directory policy check after its scan passed. The check matches words in every file of the plugin folder: it names install steps, shell and package manager commands, `$VARIABLE` names, and settings or credentials file names. In `formup/README.md` that was the "Install and connect" steps and the name of the server pointer file. Both are reworded in the local 1.0.1, along with the phrase about an access token.
- Rule from that refusal: nothing in the `formup/` folder says "install", names a config file, or shows a command. The repo-root files are outside the plugin folder and are not checked.
- The portal reads the server's tool list signed in as Pat. On the new address it could not ("We read your server signed in as you. Add it as a custom connector"), so the edit went to review with the tool list read on 2026-12-21, which is the same server and the same 45 tools. Adding `https://mcp.useformup.com/mcp` as a custom connector in Pat's Claude account and selecting "Refresh from server" on the listing's Edit tab fixes that; the FormUp sign-in is Pat's step.
- Plugin 1.0.1 (`467fd8f`) was pushed and "Submit latest version" selected on 2026-12-22. About three minutes later the portal showed it Approved, "Publish when you're ready": scan passed, the only findings the five expected listing-field warnings. The README has no install line although `claude plugin validate` advises one; the directory's word check refuses install lines, so leave it out.
- Next: Publish on the plugin (Pat's yes), and the reviewer's answer on the connector's address edit. Status: https://claude.ai/directory/manage. Notes like this one stay in local commits until the next real change, because a push is a new version.

## Commands
- Check the plugin: `claude plugin validate ./formup --profile directory --strict` (passes on 2026-12-21; needs Claude Code 2.1.305 or later).
- Try it in a session: `claude --plugin-dir ./formup`.
- The portal's Validate button checks more than the command does (README length, license, name taken).

## Rules for the plugin folder
- No program code, hooks or scripts. If one is ever added, the README must say what it runs and what it sends.
- Skills are instructions only, with no `allowed-tools`. Any step that changes FormUp or reaches a customer says to show the user first and wait for a yes.
- Skills name tools and inputs exactly as the server defines them. Check `mcp/index.ts` and `_shared/mcpSales.ts` before editing a skill.
- No `.DS_Store`, no binaries except the icon, every non-image file under 256 KiB.
- Plain words, no emojis and no arrow glyphs, same as everything else Pat reads.

## Defaults chosen on 2026-12-21, not yet confirmed by Pat
- License of the plugin folder: MIT, copyright FormUp LLC. The app itself stays proprietary.
- Support link: the repository's issues page, with support@useformup.com in the README.
