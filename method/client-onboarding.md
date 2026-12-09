# Onboarding a business · phases 0 to 4

Applies both to your own business and to a client served with this method.
Times are rough references for a small project; they change with size.

---

## Phase 0 · Discovery (about 30 min)

1. **Understand the business:** what it sells, who buys, how deals close.
2. **Map the pains:** where it loses time, where it loses leads, where it has no visibility.
3. **Define the quick win:** what to automate first that shows a visible result within 7 days.
4. **Define the technical base:** own or shared server? WhatsApp or Telegram for alerts? Which tools does the business already pay for?

Output: `business/BRIEF.md` (template in `templates/BRIEF.template.md`), approved. The questions are in `onboarding/onboarding-interview.md` (answers go to `business/PROFILE.md`).

**Free diagnosis (optional, when the method is used to serve clients):** a document of at most 2 pages covering social profile, customer support (message the business as a customer and measure response time and quality), local search, and one ready example in the new standard. See `templates/business-master-prompt.md`.

---

## Phase 1 · Infrastructure (2 to 4 h)

1. Rent the server (VPS) or hosting, in the business's name.
2. Install: OS (Ubuntu), web server (nginx), certificate (certbot), database (PocketBase) and automation (n8n), each isolated (Docker when it makes sense).
3. Configure domain and SSL; DNS preferably behind a protection layer (Cloudflare or similar).
4. Create the business's data model (based on `templates/leads-crm-panel-spec.md`).
5. Turn on outside monitoring (uptime, SSL expiry, response time).
6. Daily backup configured and tested (restore once).

Gate: no real data before login, backup and SSL are working.

---

## Phase 2 · Lead pipeline (4 to 8 h)

1. Capture form (site) or WhatsApp entry point.
2. Automation flow: capture -> AI scores (hot, warm, cold + reason) -> alert on the team's phone.
3. Test with 5 test leads; then with 5 real leads, with the owner's OK.
4. Set up automatic follow-up (a single reminder, with buttons, signed by the team).
5. Every flow has an error path: if it fails, someone is notified.

---

## Phase 3 · Launch content (1 to 2 days)

1. Visual brief: colors, fonts, logo, tone of voice (created from scratch and approved as a board if they do not exist).
2. Editorial line and a calendar with no repeats.
3. Ten structured pieces (for example 5 short videos + 5 carousels), with the script approved before production.
4. Approval before publishing (Telegram, email or in the conversation).
5. Staggered publishing, checked on the profile after each post.

---

## Phase 4 · Delivery and hand-off (about 2 h)

1. Lead panel working, with per-person login.
2. Support answering automatically, with hand-off to a human.
3. Content pipeline running.
4. Documentation of what was delivered (in a shared folder or in `business/`).
5. Training: how to approve content, how to read the numbers, what to do when something fails.
6. `/crew close` with the project's lessons.

---

## After: monthly measurement

Monthly report (reach, saves, leads, response time, sales when the business shares them) and a meeting with four decisions: **stop · keep · double down · test**. What did not work is said out loud.
