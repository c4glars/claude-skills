---
name: layer-by-layer-polish
description: Use when something works but looks or feels cheap, flat, fake, amateur or unfinished and has to get clearly better - a 3D scene, game, app screen, website, video, slide deck or text - when someone asks for effects or "make it look great", or when round after round of fixes leaves the score or the impression unchanged. Türkçe - "güzelleştir", "kalitesini artır", "oyuncak gibi duruyor", "puan yerinde sayıyor".
---

# Layer by layer polish

Quality is a stack. Each layer only works on top of the one below it, and you only learn what worked when one thing changes at a time.

## The four artifacts

Produce these in order. They are the work, not paperwork about it.

**1. Fixed viewpoint.** The same camera, screen size, save file, paragraph or test script for every comparison, at the size the user really sees. Capture it before touching anything.

**2. Gap list.** Name what is missing, not what to add. "No shadow, so the house floats" is a gap. "Add bloom" is not. A requested effect goes on the list next to the gap it closes; with no gap by the end, it stays out, and the report says why and offers a capture with it.

**3. Layer order.** Sort the gaps into layers and work from the bottom.

| Layer | Question | 3D scene | Screen or website | Game loop | Text |
|---|---|---|---|---|---|
| 0 Base | Is the raw material good? | real models | real images, one typeface | a decision that matters | a claim worth reading |
| 1 Surface | What is it made of? | texture, roughness | type scale, colour | clear numbers and words | concrete examples |
| 2 Light | What matters, what belongs together? | shadow, bounce, contact | hierarchy, contrast, spacing | stakes and feedback | order, headings |
| 3 Links | Do the parts touch? | foam, reflection, wet ground | states, alignment, transitions | one choice changes the next | paragraphs that follow |
| 4 Mood | Is it one world? | fog, tone, grade | one accent, one voice | one theme and pace | one tone |
| 5 Motion | Is it alive? | wind, traces, particles | hover, entrance | surprise, rhythm | sentence rhythm |

If the base is weak, replace it first. Free real material beats effects on a placeholder. If it cannot be replaced, say so and lower the promise.

**4. Change ledger.** One row per change, filled in before the next change starts:

| # | Gap | Change | Before / after | Cost | Verdict |
|---|---|---|---|---|---|
| 1 | house floats | contact shadow | a1 / a2 | +0.4 ms | keep |

- One row is one change that can be switched off alone. A new font and a new palette are two rows.
- Verdict is `keep` when the named gap is visibly smaller from the fixed viewpoint, nothing else got worse and the cost fits. Anything else is `revert`.
- Cost is what the user pays: frame time, load time, reading time, attention.
- When people do the judging and a round is expensive, one round tests one gap.

## Finish

Compare the first capture with the last one. Then switch each kept change off once at the fixed viewpoint; if you cannot tell the two apart, the change goes. For rules, pacing and other things a still picture cannot show, compare two recordings or two runs of the same script. Report the before and after pair, the ledger, what was reverted, and what was not measured. Where taste decides, show two or three captures and let the owner choose.

## When something is short

| Situation | Do this |
|---|---|
| Deadline | Reserve the last fifth of the time for Finish. Cut from the top layer down, never from the base. Unfinished rows go in the report as not done. |
| Few review rounds | Spend them on the lowest open gaps. Judge the rest yourself from the captures and mark those rows "not reviewed". |
| No stated budget | Write one down before the first row (for example 16.7 ms a frame, or no slower than the first capture) and say it is your assumption. |
| Owner away | Pick the option closest to what already exists, record it as your choice, keep the other capture. Downloads, purchases and publishing still wait for a yes. |
| Only the owner has the material (data, originals, facts) | Ask for that one thing first, naming why. Never invent it. Meanwhile work on rows that do not depend on it. |

## When the number does not move

Three rounds of many fixes with a flat score means the gap sits in a lower layer than the fixes. Go down one layer, pick one gap, make one large change.

## Reference

For a 3D scene, or to phrase one-technique prompts, read [visual-layers.md](visual-layers.md): 35 techniques by layer, what each fixes, what it costs and when to skip it.
