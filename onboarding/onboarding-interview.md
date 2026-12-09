# Onboarding interview · instructions for the AI

> Run this **automatically** right after reading the method folder, before any build or install.
> Called by Step 2 of `START.md`.

## How to run it

- Short blocks: **at most 4 questions at a time**, with numbered options whenever possible (the owner can answer "1, 3" or by voice note).
- Ask only what you don't know yet. If the answer already came up, confirm it in one line and move on.
- "I don't know" and "later" are valid answers: record them as `MISSING` or `LATER`.
- **Never ask for a key, password or token in chat.** When a tool needs a key, name the `.env` variable and let the owner paste it there.
- After each block, save the answers to `business/PROFILE.md` (create it on the first block, one heading per block) and say in one line what you already adjusted.
- **Allowed pre-adjustments during the interview** (inside this folder only): fill in `business/PROFILE.md`, draft `business/BRIEF.md`, mark forbidden rules and words in the draft `business/CLAUDE.md`, list the `.env` variables the plan uses. **Nothing is installed, created outside this folder, switched on or purchased** before the final OK.

---

## Block A · The business

A1. What do you sell and to whom? (the main product or service and the customer that works best)
A2. How do customers reach you today? 1) referral 2) Instagram 3) Google/Maps 4) WhatsApp 5) physical store 6) ads 7) other
A3. How do you close a sale? 1) quote 2) visit/assessment 3) booking 4) direct purchase 5) other - and how long it takes.
A4. Team and place: how many people, who does what, city and service area. Average ticket, if you want to share (optional).

Second round (if not answered yet):
A5. Where do you **lose the most time** today?
A6. Where do you **lose the most sales** (customer who reached out and vanished, slow quote, no follow-up)?

**Pre-adjustment:** sections 1 to 3 of the `business/BRIEF.md` draft.

## Block B · What already exists digitally

B1. Site and domain: do you have one? which address? who maintains it? 1) I have a site 2) domain only 3) nothing
B2. Social: Instagram, TikTok, YouTube, Facebook - which exist and which is the main one?
B3. Support and Google: WhatsApp Business? Google Business Profile claimed?
B4. Management and infrastructure: CRM or customer spreadsheet? stock and finance system? hosting or server already rented?

**Pre-adjustment:** the "What already exists" table in the BRIEF; a list of what can be reused and what is missing.

## Block C · AI and tools already subscribed

C1. Which of these do you already have, and on which plan?
1) Claude 2) ChatGPT 3) Gemini 4) a voice tool (e.g. ElevenLabs) 5) an image/video generation tool 6) Canva 7) a video editor 8) n8n 9) Make 10) Notion

For **each one they have**, answer in a short table:

| Tool | What can be connected | How |
|---|---|---|
| Claude | Claude Code + the method's agents; official connectors (Google, Notion, Canva...) | Paid plan; connectors in Settings -> Connectors; Claude Code installed |
| ChatGPT / Gemini | Second opinion, research, images; API use when a flow needs it | Key in `OPENAI_API_KEY` / `GEMINI_API_KEY`, only if a flow uses it |
| Voice tool | Narration, cloned voice (with consent), music, transcription | Connector or key in `.env` |
| Image/video generation | Generated images and video, talking characters | Key in `.env` |
| Canva | Pieces using the brand kit | Canva connector (OAuth) |
| Video editor | Manual editing and quick captions | No connection: files go back and forth through `business/content/` |
| n8n / Make | Automations (form -> database -> AI -> alert) | `N8N_URL` + `N8N_API_KEY` or `MAKE_API_KEY` |
| Notion | Knowledge base and documentation | Notion connector (OAuth) |

For **the ones they don't have**: say "worth it now" (the first delivery depends on it), "worth it later" (only in a later phase) or "not needed", with a one-line reason. Don't recommend a subscription the plan doesn't use. Prices change: tell them to check the tool's site.

C2. (reminder) Keys go straight into `business/.env`. Don't paste them here.

**Pre-adjustment:** list of `.env` variables that will be used; connector table for Step 6 of `START.md`.

## Block D · Google connections

D1. Which do you want to connect? 1) Calendar 2) Gmail 3) Drive 4) Business Profile 5) Search Console 6) Analytics 7) none for now

For each one chosen, explain:

| Connection | How to connect | What changes day to day |
|---|---|---|
| Google Calendar | Claude -> Settings -> Connectors -> Google Calendar -> authorize with the business account | The AI sees the calendar, suggests slots and prepares reminders (creating events only with an OK) |
| Gmail | Connectors -> Gmail -> authorize | The AI reads, summarizes and drafts replies; sending only with an OK |
| Google Drive | Connectors -> Google Drive -> authorize | The AI reads and organizes the business's documents and sheets |
| Business Profile | Done by the owner on Google's site; the AI guides step by step in the owner's browser | Complete listing, hours, photos, replies to reviews |
| Search Console | Verify the domain (DNS record) | See how the site shows up in search, submit the sitemap |
| Analytics | Create a GA4 property and add the tag to the site (`GOOGLE_ANALYTICS_ID`) | Know where visits and leads come from |

Authorization is always clicked by the owner. The AI never clicks "Allow".

## Block E · Where to start

E1. Which agents come in first? (pick 1 to 3)
1) Site Architect - sites 2) Messenger - app and WhatsApp 3) Operator - panel and CRM 4) Engineer - automations 5) Director - video and content 6) Strategist - traffic and prospecting
E2. What **win within 7 days** would make you say "it was worth it"? (e.g. every lead logged and answered in minutes; site live with a form; 10 approved posts)

If the owner doesn't know, suggest based on blocks A and B: the pain of losing sales usually points to Messenger + Engineer + Operator; the pain of not being found, to Site Architect + Strategist.

## Block F · Brand and tone

F1. Logo: do you have the file? 1) yes, vector 2) image only 3) no logo
F2. Colors and references: which brands, sites or profiles do you like (any sector)? And what do you absolutely not want?
F3. Tone of voice: 1) warm and simple 2) technical and precise 3) sophisticated 4) playful 5) other. Words that must never appear?
F4. Who approves what? (site, posts, automated messages, ads, spending)

**Pre-adjustment:** section 5 of the BRIEF and section 9 of the `business/CLAUDE.md` draft. No ready identity -> note "create as a board and approve".

## Block G · Rules

G1. What must **never** be published without your approval? (suggestion: everything public, paid or sent to customers)
G2. Any sector rules? (professional board, law, ad policy, bans on before/after, prices, testimonials)
G3. What sensitive data does the business handle? (health, financial, documents, minors) Who may see it?
G4. Data protection (GDPR, LGPD or local law): do you already have a privacy policy and a consent notice on the form? 1) yes 2) no 3) don't know

**Pre-adjustment:** sections 7 and 8 of the `business/CLAUDE.md` draft; `consent` fields in the data model.

---

## Closing the interview

Show on screen, in at most 25 lines, the **proposed ecosystem**:

1. **Agents** coming in now (and the ones left for later).
2. **Connectors** to switch on now, who switches them on and what is needed.
3. **The first 3 projects**, in order, each with "done when".
4. **The gates** for each project (copy -> visual direction -> build -> review -> publish).
5. **What is still `MISSING`.**

Ask: **"May I install and create what is listed above?"**

Only with the owner's written "yes" move on to Step 3 of `START.md`. Without it, nothing is installed, switched on or created outside `business/PROFILE.md` and the drafts.
