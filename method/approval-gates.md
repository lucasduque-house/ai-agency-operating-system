# Approval gates

A **gate** is a point where work stops and waits for a person. Without gates, the agent produces a lot and makes expensive mistakes.
Each gate is opened by the approver (the owner or whoever they name), **in writing**, for that version. An old approval, for another version, does not count.

## The general sequence

| # | Gate | What is shown | What opens it |
|---|---|---|---|
| 0 | **Understanding** | Summary of the business or the request, rewritten | "That's right" |
| 1 | **Copy and positioning** | Structure, copy, script as a table (screen + line), flow in text | "Approved, go ahead" |
| 2 | **Visual direction** | Board or sample: composition, color, type, art | "Approved, build it" |
| 3 | **Build** | First working version, already at the quality floor | Comments or "OK" |
| 4 | **Internal review** | `/crew review`: the orchestrator checks before showing | Passes the list in section 4 of the quality bar |
| 5 | **Publish** | What goes live, where, and the rollback plan (backup) | An explicit "publish" |

"Go ahead" is not "publish". When in doubt, finish everything locally and ask for "publish".
A bug fix on an already-approved version may go straight through, with a heads-up.

## Gates per track

**Site (Site Architect):** structure and copy -> board -> build at the floor -> review at 1440, 1920 and 390 px -> publish with a backup first and a check on the live URL.

**Support and WhatsApp (Messenger):** flow in text (buttons and messages) -> screens -> test with a test number -> first message to a real person only with an OK.

**Panel and CRM (Operator):** data model and screens in text -> visual direction -> demo with fictitious data -> real operation with login, only with an OK.

**Automation (Engineer):** design trigger -> steps -> result -> error path -> test with test data -> switch on in production only with an OK.

**Video and content (Director):** script as a table -> pilot in the agreed formats -> full series -> publish with an OK. No paid voice, image or video generated before the script is approved.

**Traffic and prospecting (Strategist):** plan with budget and metric -> creatives -> campaign live only with an OK -> report with fact, hypothesis and missing data.

## Actions that always stop, at any stage

- Publishing or changing something public.
- Sending a message, email or invite to third parties.
- Creating an account, accepting terms, authorizing a connector.
- Spending money or paid credits above what was agreed.
- Permanent deletion.
- Touching anything outside the business folder.

## How to ask for approval

- Show the material on screen, not just the file path.
- Separate: what changed versus the request (and why) · what needs the owner's decision · what was not tested.
- If the owner asks for a change: change only what was asked and keep the rest word for word.
