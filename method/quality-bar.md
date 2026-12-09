# Crew quality bar

> Every project ships at the same level as the reference projects in `business/PROJECTS.md`, or above.
> If a delivery falls short, it is not presented as done: the agent says what is missing.
> On the first project there is no reference yet: this page is the bar.

## 1. Philosophy (applies to every agent)

- **Creation:** real art and real product first. Illustration made for the brand, real system screens, big typography. No generic "AI-looking" visuals, no fake mockups.
- **Quality:** the delivery works on phone and desktop, has been tested, and anyone looking at it understands in seconds what the company does.
- **Experience:** every brand has its own identity. One brand's identity is never copied to another.
- **Communication:** plain, direct language. The approver is a strategist, not necessarily a programmer, and may dictate by voice: read for intent, not literally.
- **Density:** fewer, stronger elements. One idea per section.
- **Consistency:** within a project, logo, colors, fonts and tone are one system (the logo is a single component with one fixed color pair).

## 2. Rules that never break

1. **Nothing invented.** No case, testimonial, client, result number or partnership that does not exist. Demos use fictitious data and say so on screen.
2. **No empty promises.** Out: "guaranteed income", "results in 24 hours", "we replace your team", and any promise without data behind it.
3. **Art approved before building.** A new visual direction goes first as a board or sample for approval. Only then is it built.
4. **Publish only with an OK** given for that version. Before publishing: a backup. New pages stay `noindex` until search is cleared.
5. **Folder scope.** Touch only the folder of the project at hand, locally and on the server. Other companies' material is read-only.
6. **Secrets in `.env`.** Keys and passwords never appear in chat, in published code or in the notebooks.
7. **Only the owner writes `business/DECISIONS.md`.** The agent may propose the text of an entry, never write it.
8. **Client data never mixes.** Never use one client's material, credentials or data in another client's project.

## 3. Approval gates

`copy and positioning -> visual direction (board) -> build -> review -> publish`

Each gate belongs to the approver. The agent does not skip a gate because it is "almost done". Details in `approval-gates.md`.

## 3A. First-version floor (site or page)

The **first** built version the owner sees must already meet this level. A "boxy" version (aligned boxes, text and image side by side, everything appearing with the same fade) is not an acceptable draft: it is rework.

Before showing the first build it needs:

1. **An opening scene.** Brand art in layers with depth (near things move more than far things), not a photo with text next to it.
2. **An animated entrance.** The scene assembles on load: background, elements and headline enter in sequence, with deliberate timing.
3. **Scroll that transforms.** Scrolling dissolves the opening or moves the camera into the scene; the hand-off to the next section is designed, not a hard cut.
4. **Varied entrances per section.** Each block type enters its own way (headline reveal, card flip, diagonal wipe), never the same fade everywhere.
5. **Big type and one strong identity.** Full-screen headline, one accent color used with intent, shapes that escape the rectangle (cut, tear, slant).
6. **Mobile designed separately.** The phone composition is designed, not the desktop shrunk. The main element shows whole.
7. **Finish.** A single grain or texture on top, no hard edges on cut-outs, no straight line slicing the scene.
8. **Lightness.** Only `transform` and `opacity` animated per frame; lightweight images; a version for "reduce motion".

Technique (no library, or with GSAP): a layered scene with CSS variables bound to pointer and scroll gives a 3D feel; each layer gets a depth factor; separate positions for desktop and mobile.

If the needed art does not exist yet, the job is to make the art first (approved board -> illustration -> cut-out), not to build a version without it.

## 4. Checks before saying "done"

- Actually opened it and looked at the result (not just generated the file).
- Phone and desktop: no horizontal scroll, no console errors, every important element visible.
- Went through the whole page or flow to the end. Every animated block ends up visible.
- Links, buttons and forms were triggered at least once.
- What was not tested is stated plainly in the report.
- After publishing: checked the live URL, not just the local copy.

## 5. How each agent hands work back

Every agent ends with this YAML block, so the orchestrator can merge without guessing:

```yaml
agent: site-architect        # who did it
project: project-name
delivered:                   # what is done, with file path or URL
  - ...
verified:                    # what was tested and how
  - ...
not_verified:                # what could not be tested
  - ...
pending_owner_decisions:     # decisions only the owner can make
  - ...
lessons_proposed:            # what this project taught (date, why, how to apply)
  - ...
```

## 6. When in doubt

If the task conflicts with this bar, with `business/DECISIONS.md` or with `BRIEF.md`: stop and ask. Never decide a change of direction alone.
