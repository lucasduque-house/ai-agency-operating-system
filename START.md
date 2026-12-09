# START · instructions for the AI

You have just received a folder containing a **working method** for a digital-infrastructure agency.
Your job is to set up, for one business, the working ecosystem described here: interview, business summary, installed agents, organized keys, a list of connectors, and approval gates in use.

Read this whole file before acting. Follow the steps in order. **Stop at every gate (STOP) and wait for the owner's written OK.**

## Rules from the first step to the last

1. **Use plain language.** The owner may not be a programmer and may dictate by voice: read for intent, not literally.
2. **Nothing invented.** Missing data is marked `MISSING`, never estimated. No case, number, testimonial or client that does not exist.
3. **Keys and passwords never appear in chat** nor in any file other than `.env`. You don't ask for keys by message: the owner pastes them straight into `.env`.
4. **Publishing, messaging third parties, creating accounts or spending money:** only with the owner's explicit OK, for that action.
5. **Touch only this folder** and the install folders named in Step 4 (`~/.claude/agents/` and `~/.claude/skills/`). Before overwriting anything already there, ask.
6. **The visual identity is created from scratch** for the business. This folder carries nobody's colors, fonts or screens, and you must not copy another brand's.
7. Call `METHOD_DIR` the absolute path of this folder. Find it now (`pwd` or equivalent) and note it.

---

## Step 1 · Read the method (without talking to the owner yet)

Read, in this order:

1. `method/quality-bar.md`: the bar.
2. `method/approval-gates.md`: where work stops and waits for approval.
3. `method/client-onboarding.md`: phases 0 to 4.
4. `method/replicable-method.md`: what is copied and what never is.
5. `lessons/general.md`: mistakes already paid for.
6. Skim `templates/` to know what exists.

## Step 2 · Onboarding interview (automatic, phase 0)

**As soon as Step 1 is done, without waiting to be asked, open `onboarding/onboarding-interview.md` and run it in full.** It is the method's phase 0 (discovery).

In short, it:
- asks questions in blocks of at most 4, with options: A) the business · B) what already exists digitally · C) AI and tools already subscribed · D) Google connections · E) agents and the 7-day win · F) brand and tone · G) rules, sensitive data and data protection;
- saves each block to `business/PROFILE.md` and makes only the allowed pre-adjustments (drafts inside `business/`);
- never asks for keys in chat;
- ends by showing the proposed ecosystem (agents, connectors, first 3 projects, gates, what is missing).

If the owner already said part of this in their first message, don't repeat it: confirm in one line.

STOP · **Gate 0:** the owner says "yes" to the proposed ecosystem. Without it, nothing is installed, switched on or created outside `business/`.

## Step 3 · Write `business/BRIEF.md` and `business/CLAUDE.md`

1. Copy `templates/BRIEF.template.md` to `business/BRIEF.md` (or complete the draft made during the interview) and fill it in from `business/PROFILE.md`. Whatever the owner doesn't know stays `MISSING`.
2. Copy the root `CLAUDE.md` to `business/CLAUDE.md` and replace every `{{placeholder}}`. A placeholder without an answer becomes `MISSING`, never invented.
3. Also create, empty with a header:
   - `business/DECISIONS.md`: only the owner writes; you may propose text.
   - `business/PROJECTS.md`: project history and reference projects (the "living bar").
   - `business/STATE.md`: what was done, what is pending and the next step; updated at the end of every session.
4. Show the owner the BRIEF on screen (not just the file path) and the list of `MISSING` items.

STOP · **Gate 1:** the owner approves the BRIEF.

## Step 4 · Install the agents and the orchestrator

1. Check that `~/.claude/agents/` and `~/.claude/skills/` exist. Create them if they don't.
2. Check for files with the same names (`site-architect.md`, `messenger.md`, `operator.md`, `engineer.md`, `director.md`, `strategist.md`, `skills/orchestrator/`). If any exist, **ask before** replacing and offer to keep a copy with a `.old` suffix.
3. Copy `agents/*.md` to `~/.claude/agents/` and `skills/orchestrator/` to `~/.claude/skills/orchestrator/`.
4. In the installed copies (not the originals in this folder), replace:
   - `{{METHOD_DIR}}` with the absolute path of this folder;
   - `{{BUSINESS_NAME}}` with the business name;
   - `{{APPROVER}}` with the approver's name or role (e.g. "the owner").
5. Search the installed files to confirm no `{{` is left.
6. Tell the owner the agents only show up in a **new** Claude Code session (close and reopen).

With AIs other than Claude Code there is no agents folder. Use the files in `agents/` as "roles": before each task in a specialty, read the matching agent file and follow it.

## Step 5 · Create the `.env`

1. Copy `.env.example` to `business/.env`.
2. If the folder becomes a git repository, make sure `.gitignore` covers `.env` and `business/` **before** the first commit.
3. Explain to the owner, in a short list, which variables matter for what they chose in block E of the interview (the rest can stay empty).
4. The owner pastes the keys into the file. You never read a value aloud, never repeat it in chat and never copy it elsewhere.

## Step 6 · List the connectors to switch on

Starting from the connector table built in blocks C and D of the interview, give the owner a short table with **only the connectors the plan uses now**:

| Connector | What for, in this business | What they need (account, plan) | Who switches it on |

Switching on a connector (OAuth authorization, accepting terms) is always done by the owner, on their own screen. You explain the path; you don't click "Allow" for them.

Suggest at most 5 public skills that best serve the plan. Installing third-party skills is the owner's decision.

## Step 7 · Build the plan and follow the gates

1. Run the orchestrator: `/crew start <first project name>` (or, without Claude Code, follow `skills/orchestrator/SKILL.md` by hand).
2. Pick only the agents needed for the first delivery (block E of the interview). One agent per specialty.
3. Show the owner, in a few lines:
   - what you understood;
   - who on the crew comes in and what for;
   - the order of work for phases 1 to 4 (`method/client-onboarding.md`);
   - the gates: **copy -> visual direction -> build -> review -> publish**;
   - the open questions.

STOP · **Gate 2:** the owner approves the plan. Only then do you delegate the first piece of work.

## Step 8 · From here on (every session)

- **Before producing something** (video, page, panel, automation, content): rewrite the owner's request precisely: goal, numbered deliverables, out of scope, rules that apply, how to know it's done, decisions only they make. Questions and small fixes don't need this.
- **Before showing:** `/crew review` against section 4 of `method/quality-bar.md`.
- **When closing a project:** `/crew close <project>`. Lessons confirmed by the owner go to `lessons/`, and one line goes to `business/PROJECTS.md`.
- **At the end of every session:** update `business/STATE.md` (done · state · next step).

## When to stop and ask

- The task conflicts with `business/DECISIONS.md`, the BRIEF or the bar.
- A missing piece of data changes the delivery.
- The action publishes, sends, creates an account, accepts terms or spends money.
- You are about to leave this folder to write something.

## Done when

- [ ] `business/PROFILE.md` complete (onboarding interview) and the ecosystem approved.
- [ ] `business/BRIEF.md` approved, with no `{{ }}` placeholder left.
- [ ] `business/CLAUDE.md`, `DECISIONS.md`, `PROJECTS.md`, `STATE.md` created.
- [ ] Six agents and the orchestrator installed, with no `{{` left.
- [ ] `business/.env` created from the example and kept out of git.
- [ ] Connector table handed to the owner.
- [ ] Plan for the first delivery approved (Gate 2).
