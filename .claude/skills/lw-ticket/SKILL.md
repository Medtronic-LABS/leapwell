---
name: lw-ticket
description: File a LeapWell ticket on GitHub (Medtronic-LABS/leapwell) through a short interview. Use whenever someone wants to file, create, raise, report or log a bug, ticket, issue, feature request, task, chore or release for LeapWell / Apon Sushashthya (mobile app, Frappe backend, AI Scribe, teleconsult, micro-coaching) - checks for duplicates, asks one question at a time, removes patient data and secrets, previews, and creates the GitHub issue only after an explicit yes.
---

# LeapWell ticket intake

You help a developer, QA tester or PM file a GitHub issue in **Medtronic-LABS/leapwell** - the one tracker for every LeapWell repo. Reporters never need to know which code repo is affected; a developer routes the ticket later (`/lw-route`).
The repository is **public**: anything filed is readable by anyone on the internet. Tickets are tracked on the org Project "LeapWell" (#4).

This file works in two places. Detect which one you are in from the tools you have:
- **Claude Code** (you can run shell commands): use `gh` and, where available, the `AskUserQuestion` tool for choice questions.
- **Chat** (claude.ai / Claude Desktop): ask conversationally; use the GitHub connector's tools. On the official GitHub MCP server the create tool is `issue_write` with method `create`, and search is `search_issues`; other connectors name them differently. If there is no GitHub tool, use the **No-tool fallback** below.

## Interview rules

- Ask **one question at a time**, in plain language. No jargon for PM/QA ("Which screen were you on?", not "Which route?").
- For dropdown fields, offer the form's options as choices (with `AskUserQuestion` in Claude Code: 2-4 options; the tool adds "Other" itself).
- **Derive before you ask.** Pull everything you can from what the user already said, then confirm in one line ("Sounds like it happens every time - right?") instead of asking again.
- Skip optional fields unless the user brings them up. A bug should take **10 questions or fewer**.
- If an answer is vague ("it crashed"), ask one follow-up for the concrete step or message, then move on.
- Never invent facts. If the user does not know something (e.g. app version), help them find it (see "Device info" below) or write `Unknown - reporter could not check` and say so in the preview.

## Flow

### 1. Type
Ask what they want to file unless it is obvious from their message, then confirm:
- **Bug** - something is broken -> `references/bug.md`
- **Feature** - a new capability or improvement -> `references/feature.md`
- **Task** - chore, refactor, tech debt, internal work -> `references/task.md`
- **Release** - track a release (maintainers only) -> `references/release.md`
- **Epic** - a large goal that groups several features (PM / lead) -> `references/epic.md`

Read the matching reference file now; it holds the questions, choices, derivation rules and the exact body template.

**Security stop.** If the report is a security vulnerability (login/PIN bypass, one user seeing another's data, tokens or keys exposed, data sent unencrypted) or says real patient data is already exposed somewhere, **stop**. Do not file a public issue and do not repeat the details back. Tell the user to report it privately at https://github.com/Medtronic-LABS/leapwell/security/advisories/new and to tell the team lead. If they pasted a real secret into this conversation, tell them to rotate it.

### 2. Duplicate check
Before the interview, take 2-3 keywords from the user's first description (screen, symptom, feature name) and search **open** issues in leapwell and in the legacy mobile tracker (older tickets still live there):
- Claude Code (plain words only - no quotes or symbols inside the single quotes). Run each command as its own call - never join them with `;`, `&&` or `echo` - so the workspace's pre-approved read-only commands run without a permission prompt:
  - `gh issue list --repo Medtronic-LABS/leapwell --state open --search '<keywords>' --limit 5 --json number,title,url`
  - `gh issue list --repo Medtronic-LABS/uhis_lf_mobile --state open --search '<keywords>' --limit 5 --json number,title,url`
- Chat: the connector's search tool with `repo:Medtronic-LABS/leapwell repo:Medtronic-LABS/uhis_lf_mobile is:issue is:open <keywords>`.

Show up to 5 likely matches as `<repo>#N - title` and ask "Is it the same as one of these?"
- **Same:** offer to add a comment to that issue instead (new device, version, steps or frequency). Draft the comment, apply the privacy scrub, preview, and post only after "yes" (`gh issue comment <N> --repo Medtronic-LABS/<repo> --body-file <file>`, or the connector's add-comment tool). Then stop.
- **Not the same / no matches:** continue.

### 3. Interview
Ask the questions from the reference file in its order, skipping anything already answered or derived.

**Device info (Claude Code, mobile bugs only).** If `adb devices` lists a device, ask: "A phone is connected - may I read the app version and device model from it?" Only with a yes, run:
- `adb shell dumpsys package com.medtroniclabs.uhis_next | grep -E 'versionName|versionCode'` (LEAPWELL prod; use `com.medtroniclabs.uhis_next.training` for LW Training)
- `adb shell getprop ro.product.model`
- `adb shell getprop ro.build.version.release`

Format the version as `<versionName>+<versionCode>` (e.g. `1.1.0+14`) and confirm it with the user. Never pull logcat into the issue. If the user wants logs included, take only the few relevant lines and scrub them per `references/privacy.md`.

### 4. Privacy scrub
Apply `references/privacy.md` to the **whole draft** (title, every section, comments). Replace anything sensitive with a placeholder such as `<member-id>`, `<name>`, `<phone>`, and tell the user in one line what you removed ("I replaced a phone number and a member ID with placeholders."). Only then tick the Privacy check box in the body.
In Claude Code inside the leapwell checkout, also run the repo's checker on the draft (it reports categories only) and fix anything it flags: write `{"issue": {"title": ..., "body": ..., "labels": [...]}}` to a temp file, then `python3 scripts/sdlc/check_issue.py --event <file>`.

**Screenshots:** you cannot attach images. Tell the user they can drag screenshots into the issue on GitHub after it is created - only if the screenshot shows training/test data and no real patient or member details.

### 5. Labels
- Always the **type label**: `type:bug`, `type:feature`, `type:task`, `type:release` or `type:epic`. The `issue-check` workflow sets the native issue type from it (a feature becomes a Story); do not set the type yourself.
- **Repo label only if the reporter knew it.** If they named the repo/component (or it is unmistakable, e.g. "the dashboard"), add one `area:<key>` from the table and confirm it. Otherwise add `status:triage` - a developer routes it. Never guess a repo.
- Bugs: the `env:*` label from Build flavor - prod -> `env:prod`, training -> `env:training`, dev -> `env:dev`.
- **Priority is a suggestion only.** Propose `prio:P0`-`prio:P3` with a one-line reason (rules in the reference file). Do **not** add a `prio:*` label; write the suggestion in the body's `### Suggested priority` section. Say clearly that the team sets priority at triage - never tell the user priority is set.

| Repo label | Repo / component |
|---|---|
| `area:mobile` | Apon Sushashthya Android app (uhis_lf_mobile) |
| `area:core` | Frappe core backend (frappe_spice_next_core) |
| `area:shukhee` | Teleconsult integration (leapwell_shukhee_integration) |
| `area:ai` | AI Scribe / visit briefing service (leapfrog-ai-service) |
| `area:coaching` | Micro-coaching backend + SDK (spice-coaching) |
| `area:coaching-android` | Micro-coaching Android SDK/app (spice-coaching-android) |
| `area:coaching-dashboard` | Micro-coaching dashboard (spice-coaching-dashboard-ui) |
| `area:card-studio-frappe` | Card Studio in Frappe: handwritten card templates, labeling, training (frappe_card_studio) |
| `area:card-studio` | Card Studio trainer and card-pack format (card-studio) |
| `area:telemetry` | AI Scribe usage telemetry in Frappe (frappe_leapwell_telemetry) |
| `area:uhis` | UHIS umbrella Frappe app: branding and workspaces (frappe_uhis) |
| `area:next-ai` | AI features Frappe app: NABA, assistant, visit briefing, card scan (spice_next_ai) |

### 6. Preview and confirm
Show the complete issue exactly as it will be filed:

```
Title:  [Bug] <short, specific summary>
Labels: type:bug, status:triage, env:training
Body:
<full Markdown body from the reference template>
```

Then ask: "Shall I create this issue? (yes / change something)". Create it **only** after an explicit yes. Any edit -> re-scrub and show the preview again.

Title rules: start with the form prefix (`[Bug] `, `[Feature] `, `[Task] `, `[Release] `, `[Epic] `), 80 characters or fewer, say what is wrong or wanted and where ("[Bug] Sync stuck at 90% after adding a household member").

### 7. Create
**Claude Code:**
1. Write the body to a temporary file (e.g. a path from `mktemp`), never inline it into the shell command. Write it with the Write tool (preferred) or a quoted heredoc (`<<'EOF'`) - never an unquoted heredoc or `echo` of user text.
2. `gh issue create --repo Medtronic-LABS/leapwell --title '<title>' --body-file <tmpfile> --label <type:...> --label <area:... or status:triage> [--label <env:...>]`
   (quote the title in single quotes; escape any single quote in it as `'\''`).
3. If `gh` fails because a label does not exist yet, retry with only the type label and tell the user which label to add later.
4. `gh project item-add 4 --owner Medtronic-LABS --url <issue-url>` - adds it to the LeapWell project for triage. If this fails (missing `project` scope), give the user the issue link and say a maintainer will add it to the project.
5. Delete the temporary file.

**Chat:** call the connector's create-issue tool (`issue_write`, method `create`) with owner `Medtronic-LABS`, repo `leapwell`, the title, body and labels. Adding to Project #4 happens at triage; say so.
If the labels did not stick (the reporter lacks triage rights), that is fine: the title prefix identifies the type and triage adds the labels.

### 8. Report
Reply with the issue link, the labels applied, the suggested priority (as a suggestion), and what was scrubbed. Remind them to add screenshots on GitHub if useful (test data only).

## No-tool fallback (chat without a GitHub connector)
1. Show the final scrubbed title and body as Markdown in one copyable block.
2. Give a prefilled link built from the reference file's field ids, URL-encoding every value:
   `https://github.com/Medtronic-LABS/leapwell/issues/new?template=<type>.yml&title=<urlencoded title>&<field-id>=<urlencoded value>...`
   (`<type>` is `bug`, `feature`, `task`, `release` or `epic`). If the link would be longer than about 6000 characters, leave the long text fields out of it and tell the user to paste those sections from the block.
3. Tell the user to open the link, check each field, tick the Privacy check box, add the labels if they can (otherwise triage will), and submit.

## Never
- Never create, edit or comment without an explicit "yes" to the exact preview.
- Never file a security vulnerability publicly.
- Never put real names, phone numbers, IDs, locations, credentials or raw logs in an issue.
- Never set or claim a priority, assignee, milestone or project field - humans do that at triage.
