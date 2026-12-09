# General lessons: apply to the whole crew

Format for new lessons: **date · project** - lesson. *Why.* -> How to apply.
The lessons below came from real projects and were rewritten without names, dates or source numbers.

## Approval and process

- **Show the art before building.** *Full versions built without a board were rejected ("raw", "AI-looking"); the one that came first as a board was approved on the first try.* -> A new visual direction always goes as a board or sample. Build only after the OK.
- **"Go ahead" is not "publish".** -> When in doubt, finish everything locally and ask for an explicit "publish". A bug fix on an approved version may go straight through, with a heads-up.
- **Say what was not tested.** -> Every report separates "verified" from "not verified".
- **A sales presentation must be precise and have energy.** *Generic pains, overly technical solutions and flat narration were rejected.* -> Before a sales script, proposal or video: precise pain, real screen, concrete gain.
- **Don't build pieces for someone who hasn't asked yet.** *Samples made in bulk, from public data only and without talking to the owner, passed the technical check and still came out generic.* -> Build after the meeting, with what the owner said, and approve the visual direction first. No repeated page formula.
- **Never schedule the same content twice.** The same video in another format counts as a repeat. -> Before scheduling, list the whole calendar (date, piece, topic) and check that nothing repeats. Missing a piece? Produce a new one or leave the slot empty and say so.

## Nothing invented

- **Invented content is removed, even in drafts.** *A fictitious phone number, domain and metrics once made it into an early version.* -> Missing data? Ask or mark it as pending. Demos carry the "fictitious data" label.
- **Demo copy does not claim what was not seen**, not even to critique the owner. -> What comes from public reviews is phrased "reviews mention"; what is unknown is "to be filled in with you"; an unclaimed business listing is an opportunity, not an accusation.
- **An exact phrase from a client's site identifies the client**, even without the name. -> Ask permission before quoting client copy in public material; when in doubt, paraphrase.

## Visual

- **Code-generated 3D geometry (low-poly) does not reach brand level.** -> For visual impact, use illustrated art made for the brand, assembled in layers; real 3D only when the product calls for it.
- **The logo is a single component.** *It showed up in different colors in the header and the footer, and it was noticed immediately.* -> One markup snippet and one color pair for the logo across the project.
- **The first built version can't be "boxy".** -> Meet the first-version floor (section 3A of the quality bar) before showing.
- **After touching entrance animations, scroll the whole page.** *Blocks went invisible in production because the end-state rule was missing.* -> Scroll top to bottom and check that every animated block ends up visible.
- **A `clip-path` reveal fully closed on the observed element itself never fires IntersectionObserver in Chromium.** -> Observe the unclipped section or parent and animate the child (`.parent.visible .child`). Check with a screenshot, never just the code.

## Security and organization

- **Old files may hold plaintext passwords.** -> Never copy those values; tell the owner to rotate the password and move it to `.env`.
- **Phone number and direct WhatsApp button on the site:** ask on every project. Alternative: a form that composes the message.
- **Temporary files go to the session's temp folder**, never to the drive root. -> Check the scripts' temp path before running.
- **Several agents in parallel share the same temp folder and the same local server.** *One temp script was overwritten by another; a screenshot landed inside the publishable folder.* -> Temp scripts carry the project name; screenshots go to their own folder; before publishing, list the folder (`ls -a`) and check that only what should ship is there.
- **The browser screenshot tool may write files inside the project folder.** -> When finished, delete the screenshots and check (`git status`) that the folder is back to what it was.
