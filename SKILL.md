---
name: ai-video-qc-lite
description: A free, simplified first-pass visual check for AI-generated short videos. Runs five basic visual checks — visual artifacts, temporal consistency, text distortion, unnatural movement, and scene continuity — and reports what it finds in plain language. Use for a quick look over a generated clip before deciding whether it needs a fuller review.
---

# AI Video QC — Lite

A first-pass visual check for AI-generated video. This Lite skill covers five common visual defect types only. It is a helper for spotting obvious problems early — it is **not** a complete quality review and it makes no publish / don't-publish decision.

For each check: watch the relevant frames, note the timestamp of anything you find, and describe it in one plain sentence. If a check finds nothing, say so — don't invent findings to fill the report.

## Check 1 — Visual artifacts

Look for rendering glitches in individual frames:

- Extra, missing, or merged fingers, limbs, or facial features
- Warped or melted edges on objects and characters
- Texture "crawling", shimmering, or patches that don't match the surrounding style
- Objects that appear, disappear, or change shape between neighbouring frames without a reason in the scene

## Check 2 — Temporal consistency

Watch the clip through at normal speed, then once more slowly:

- Do characters keep the same face, colours, clothing, and proportions from start to end?
- Do background elements (furniture, sky, props) stay stable, or do they drift, swap, or morph?
- Does the lighting stay consistent within a scene?

Flag any moment where something is one thing at second 3 and a different thing at second 8.

## Check 3 — Text distortion

Read **every** piece of text that appears on screen — signs, labels, captions baked into the render, letters being taught, numbers:

- Is every letter/character actually a real, correctly formed character?
- Are words spelled correctly?
- Does any text wobble, melt, or change between frames?

AI generators garble text constantly. If you can't read it cleanly, flag it with the timestamp.

## Check 4 — Unnatural movement

Watch how things move, not just how they look:

- Movement that is jerky, rubbery, or slides instead of stepping/turning
- Limbs bending the wrong way, or passing through objects or other characters
- Motion that speeds up or slows down for no reason
- Faces whose expressions shift oddly mid-movement

## Check 5 — Scene continuity

Check the joins and the story logic:

- Do scene cuts land cleanly, or does a cut land mid-action in a confusing place?
- Are the same props present before and after a cut within the same scene?
- Does the sequence make sense in order — nothing shown before it's introduced, nothing referenced after it's gone?

## Output format

Return a short report:

- **Video:** filename and duration
- One section per check (1–5), each either "Nothing found" or a list of findings with timestamps and one-sentence descriptions
- **Summary:** total findings, and the single most noticeable one

That's all. No scoring, no verdict, no publish gate — this Lite pass only reports what it sees.

## What this Lite skill does not do

This free version intentionally leaves out the deeper parts of a full QC review, including: script-to-screen line matching (spoken words vs. the exact objects and counts on screen), framing verification, face/mouth and lip-sync checks, audio and ending-completeness checks, export-spec verification, and the pass/fail publish gate. The full AI Video QC Skill (TheSkillSmith on Gumroad) covers those.

## Alternatives for better results

- Run this Lite pass on the *first* render, not the final one — artifacts are cheapest to spot early.
- Keep a simple list of what you find per video; the same artifact types tend to repeat for a given generator and prompt style.
