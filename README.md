# AI Agency Operating System

A working method for running a small digital-infrastructure agency with AI agents in [Claude Code](https://docs.claude.com/en/docs/claude-code/overview): **one orchestrator, six specialist agents, a written quality bar, approval gates, and lesson notebooks that act as the team's memory.**

This repository contains only the method: Markdown files you drop into a folder and open with Claude Code. No code to run, no brand, no client data.

## The idea

A single general-purpose AI session tends to do everything at once, skip steps and forget what it learned last week. This method splits the work the way a small agency would:

```mermaid
flowchart LR
    Owner([Business owner]) -- request --> O[Orchestrator<br>/crew]
    O --> A[Site Architect<br>sites and pages]
    O --> M[Messenger<br>app and WhatsApp]
    O --> P[Operator<br>panel and CRM]
    O --> E[Engineer<br>automations]
    O --> D[Director<br>video and content]
    O --> S[Strategist<br>traffic and prospecting]
    A & M & P & E & D & S -- YAML hand-back --> O
    O -- gate: show and wait for OK --> Owner
    O -- confirmed lessons --> L[(lessons/)]
```

- **Orchestrator** (`skills/orchestrator/`): rewrites the request, picks only the agents needed, delegates, reviews and merges.
- **Six specialists** (`agents/`): each one has a single responsibility and hands out-of-scope work back instead of improvising.
- **Quality bar** (`method/quality-bar.md`): what "done" means, including a floor for the first version anyone sees.
- **Approval gates** (`method/approval-gates.md`): `copy -> visual direction -> build -> review -> publish`. Publishing, messaging real people, creating accounts and spending money always stop and wait for a human.
- **Lesson notebooks** (`lessons/`): agents propose lessons in a structured hand-back; only lessons the owner confirms get written down, so the next project starts knowing them.
- **Onboarding interview** (`onboarding/`): short question blocks that turn a conversation with the owner into a brief, without ever asking for keys in chat.

## How to use

1. **Copy this folder** to your machine (or clone the repo).
2. **Open Claude Code inside it.**
3. **Say:** `read START.md and set up the ecosystem for <your business, e.g. "a dental clinic in Lisbon">`.

The AI runs the interview, shows the proposed setup, and only installs the agents into `~/.claude/agents/` and the orchestrator into `~/.claude/skills/` after your written "yes". From then on: `/crew start <project>`, `/crew review`, `/crew close <project>`.

Not using Claude Code? The agent files still work as role descriptions: before a task, have your AI read the matching file in `agents/` and follow it.

## What's inside

| Path | Purpose |
|---|---|
| `START.md` | Step-by-step setup script for the AI, with gates |
| `CLAUDE.md` | Template for the permanent project instructions |
| `agents/` | The six specialists (Claude Code subagent format) |
| `skills/orchestrator/SKILL.md` | The `/crew` orchestrator: start, review, close |
| `method/quality-bar.md` | The bar every delivery is held to |
| `method/approval-gates.md` | Where work stops and waits for a person |
| `method/client-onboarding.md` | Phases 0 to 4: discovery, infrastructure, lead pipeline, launch content, hand-off |
| `method/replicable-method.md` | What gets reused across brands, what never does, and traps already paid for |
| `onboarding/onboarding-interview.md` | The questions the AI asks the owner before building |
| `templates/` | Brief template, a master prompt for serving one business, a CRM/leads data model for PocketBase |
| `lessons/general.md` | Process and technique lessons that apply to every agent |
| `.env.example` | Variable names only, all empty |
| `business/` | Empty on purpose: the business's own material is created here and is git-ignored |

## Placeholders

Agent and skill files use three placeholders, replaced only in the installed copies:

| Placeholder | Replaced with |
|---|---|
| `{{METHOD_DIR}}` | Absolute path of this folder |
| `{{BUSINESS_NAME}}` | The business name |
| `{{APPROVER}}` | Who approves (a name or a role such as "the owner") |

## Honest limits

- **Accounts, keys, servers and memory are yours and start from zero.** Nothing here includes credentials, access or history. You create your own accounts and keep keys in a local `.env`.
- **Agents don't remember on their own.** Their memory is what gets written to `business/` and `lessons/`. If it isn't written, it's gone.
- **Not magic and not a promise of results.** The method organizes the work and avoids known mistakes; outcomes depend on the business, its content and its follow-through.
- **Quality depends on reviewing carefully.** Gates exist because the first version is rarely the best. Look before saying "OK".
- **Third-party tools mentioned here are paid and change price and terms.** Check before subscribing.

## License

MIT. See `LICENSE`.

---

Built by Lucas Duque · SantosDuque · santosduque.com.br
