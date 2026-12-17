---
name: lab-meeting-prep
description: Use when a meeting with a lab is scheduled, usually after a positive reply to outreach — first understand their research well enough to discuss it, then ground the support pitch in what IT4R actually does. Two interactive rounds closed with a quiz. Uses the lab's living Lab concept in the OKF outreach KB as its base.
user-invocable: true
---

# Lab meeting prep

Prepare the user to meet a lab: first understand the research well enough to
discuss it, then ground the support pitch in what IT4R actually does. Runs
after a positive reply to outreach, or for any scheduled lab meeting. The
base is the lab's living brief in the outreach KB (repo
`EPFL-ENAC/it4r-outreach-kb`, an OKF v0.3 bundle).

## When to invoke

- A meeting is scheduled with a lab in the outreach KB.
- A repeat prep: the brief exists and the meeting focus moved.

## Prerequisites

- The Lab concept `labs/<slug>.md` in the KB clone. Run lab-brief first if it
  does not exist.
- The KB README is the schema authority: OKF concept types, `x-it4r-*`
  fields, stages, sources, and generated conventions.
- The capabilities reference:
  `skills/lab-outreach/references/capabilities.md` in this kit.
- For the interactive parts, this skill follows the kit's `socratic-mode`
  conventions in round 1; the closing quiz is the kit's `quiz-me` skill,
  offered as a recommendation.

## Method

1. Load the brief, its interaction records, and its engagements from the
   clone. If OpenViking is available, run a scoped search under
   `viking://resources/EPFL-ENAC/it4r-outreach-kb` for anything the brief
   predates. The clone is the source of truth; the index can lag an hour.
2. Deepen and refresh the brief, two passes, deltas only, never a rewrite:
   - Deepen: the outreach-stage brief was deliberately shallow. Add the
     technical layer the meeting needs, methods, datasets, and the software
     stack, so the discussion can get technical.
   - Refresh: research what changed since the brief was written (new papers,
     preprints, repos, hires, funding), so the meeting does not run on stale
     output.
   - Update `generated` on the brief and add `sources` entries for new
     in-bundle cards or external URLs the additions rest on.
3. Round 1, understand the research: walk the user through the science with
   guiding questions, one at a time (socratic conventions: hint ladder from
   question to concrete hint to fact; the user does the thinking). End by
   writing a plain-language research explainer into the brief: what the lab
   does, how, and why it matters, in sentences the user can reuse in the
   meeting.
4. Round 2, support mapping: list the pain points the brief and interactions
   actually evidence. Map each to a capability from the reference. Audit
   every offer (demonstrated / ongoing / future-leaning; future-leaning only
   if the lab's own artifacts name the direction). Adapt to the landscape:
   data managers present means RSE-side only; in-team engineers mean
   complements. Output: the pitch and pain-point questions to ask in the
   meeting.
5. Offer to close with the kit's quiz-me skill: 3-5 questions on the research
   and the pitch, weighted toward weak spots. Recommended, not mandatory;
   skip it when the user declines. Then file the prep session as an
   Interaction concept (`interactions/YYYY-MM-DD-<lab>-<slug>.md`, kind
   matching sibling vocabulary) with `type: Interaction`, `title`,
   `description`, `x-it4r-date`, `x-it4r-lab`, `x-it4r-channel`,
   `x-it4r-kind`, `x-it4r-outcome`, `x-it4r-follow-up` set to the meeting,
   `generated`, and `sources` when the prep rests on a card or URL. Rebuild
   the pipeline and directory indexes (`python3 scripts/build_pipeline.py`,
   exit 0), append a dated bullet to `log.md`, commit with the user's git
   identity, never push.
6. Verify-before-meeting: re-check every specific capability claim against
   the wiki sources in the capabilities reference on the day of the meeting,
   and report what changed or could not be verified.

## Rules

- The explainer must be discussable, not encyclopedic: if the user cannot
  retell it in three sentences, rewrite it.
- Offers come from the capabilities reference, never from general knowledge
  of what EPFL might provide.
- Round 1 finishes before round 2 starts; do not mix science and pitch.
- Follow OKF v0.3: every concept carries `type`, `title`, and `description`;
  update `generated` on meaningful edits (`<tool>/<model>`, never `human:`);
  never write `verified` unless a named person confirmed the content and
  stated their id; never invent `sources`.

## Pitfalls

- Prior meeting-prep records exist for some labs: read them and their
  `x-it4r-follow-up` fields first, so the prep builds on the last session
  instead of repeating it.
- Interaction records filed after the brief carry the freshest pain points:
  mine them before researching outward.

## Verification

- Brief updated with deltas, explainer written, audited pitch and questions
  delivered, prep record filed, pipeline and indexes rebuilt, committed,
  nothing pushed.
