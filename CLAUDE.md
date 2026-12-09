# CLAUDE.md · {{BUSINESS_NAME}}

> **For the AI:** this file is a TEMPLATE. If `business/CLAUDE.md` does not exist yet, do not work from here: read `START.md` and follow its steps. If `business/CLAUDE.md` exists, it is the valid version; read it, plus `business/STATE.md`, before any task.

---

## 1. The business

- **Name:** {{BUSINESS_NAME}}
- **What it does, in one sentence:** {{WHAT_IT_DOES}}
- **For whom:** {{IDEAL_CUSTOMER}}
- **Where it operates:** {{SERVICE_AREA}}
- **How customers arrive today:** {{ENTRY_CHANNELS}}
- **How sales close:** {{HOW_IT_CLOSES}}
- **The main pain:** {{MAIN_PAIN}}
- **First agreed delivery:** {{FIRST_DELIVERY}}

## 2. Who decides

- **Approver:** {{APPROVER}}. A strategist for their own business, not necessarily a programmer. Write in plain language and read for intent.
- **Others who validate data:** {{DATA_VALIDATORS}}
- `business/DECISIONS.md`: only {{APPROVER}} writes it. The AI may propose the text of an entry, never write it.

## 3. Where things live

| What | Where |
|---|---|
| Business summary | `business/BRIEF.md` |
| Direction decisions | `business/DECISIONS.md` |
| Work state | `business/STATE.md` |
| Projects and the living bar | `business/PROJECTS.md` |
| Keys and passwords | `business/.env` (never in chat, never in published code) |
| Quality bar | `method/quality-bar.md` |
| Gates | `method/approval-gates.md` |
| Lessons | `lessons/` |
| Site | `business/site/` |
| Automation flows | `business/automations/` (exported as JSON, named `{{BUSINESS_NAME}} - function`) |
| Content | `business/content/` |
| Panel | `business/panel/` |

**Live addresses:** site {{SITE_URL}} · panel {{PANEL_URL}} · social {{SOCIAL}}
**Hosting and publishing:** {{HOSTING}} · how to publish: {{HOW_TO_PUBLISH}} (always with a backup first).

## 4. The tracks (the crew)

| Agent | Track |
|---|---|
| Site Architect | Sites and pages |
| Messenger | App, support and WhatsApp |
| Operator | Management panel and CRM |
| Engineer | Automations and integrations |
| Director | Video and content |
| Strategist | Traffic, search and prospecting |

Orchestrator: `/crew start | review | close`. One agent per specialty; whoever isn't needed stays out.

## 5. Before any production: the request, rewritten

Before producing anything (video, page, app, panel, content, automation), open the reply with the request rewritten precisely:
- the goal in one sentence and who it is for;
- numbered deliverables, in the order they will be done (split tasks that came bundled);
- what is out of scope;
- the brand and sector rules that apply, and anything in the request that conflicts with them or with what the product does today;
- how we will know it is done;
- the decisions only {{APPROVER}} can make.

Keep it short. Questions, conversation and small fixes don't need this. After showing it, carry on with whatever doesn't depend on the approver.

## 6. Gates

`copy and positioning -> visual direction (board) -> build -> review -> publish`

Each gate belongs to {{APPROVER}}. No gate is skipped because it is "almost done". Details in `method/approval-gates.md`.

## 7. Rules that never break

1. Nothing invented: case, testimonial, client, number or partnership. Demos say "fictitious data" on screen.
2. No empty promises. Out: "guaranteed income", "results in 24 hours", "we replace your team", and any promise without data behind it.
3. Publishing, messaging real people, creating accounts or spending money: only with an explicit OK, for that version.
4. Keys and passwords only in `.env`.
5. Touch only this business's folders.
6. This business's visual identity is its own; it is not copied from or to another brand.
7. End-customer personal data: only what is needed, under the applicable data-protection law, never in a demo.

## 8. Sector and house rules

- **What can never be said or shown:** {{NEVER_LIST}}
- **Professional-board, legal or ad-platform rules:** {{SECTOR_RULES}}
- **Use of AI-generated images or voice:** {{AI_MEDIA_RULE}}

## 9. Brand

- **Tone of voice:** {{TONE}}
- **Visual identity:** {{IDENTITY}} (if it doesn't exist yet: create it as a board and approve it before building).
- **Tagline:** {{TAGLINE}}

## 10. Closing a session

When {{APPROVER}} says **"close"**: update `business/STATE.md` with
`DONE: ... | STATE: ... | NEXT: ... | DIRECTION: ...`
and, if a project finished, run `/crew close <project>`.
