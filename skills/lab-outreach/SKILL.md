---
name: lab-outreach
description: Use when reaching out to labs — triage a batch of lab briefs into reach or drop, checkpoint with the user, then draft cold-call emails where every support offer passes a grounding audit. Appends the interaction concept on send. Not for brief creation (lab-brief), meeting prep (lab-meeting-prep), or filing contacts that already happened (log-contact).
user-invocable: true
---

# lab-outreach

Drafts cold-call outreach from the briefs in the outreach KB (repo `EPFL-ENAC/it4r-outreach-kb`, private; an OKF v0.3 bundle). Load the local `outreach-context` skill first when available for the clone path, sender identity, and local workflow. Campaign mode triages a batch and stops for the user's approval before drafting; targeted mode drafts for one lab. Every offer passes the grounding audit; nothing unsent lands in the repo.

## When to Use

- A campaign round: triage a set of lab briefs (for example an event cohort), checkpoint, then drafts.
- A targeted cold call of one lab.
- Don't use for: brief creation (lab-brief), meeting prep (lab-meeting-prep), filing contacts that already happened (log-contact).

## Prerequisites

- Briefs exist for the target labs. Missing ones: run lab-brief first, then continue here.
- The capabilities reference: `skills/lab-outreach/references/capabilities.md` in this kit. It governs what IT4R may offer.
- The KB README is the schema authority: OKF concept types, `x-it4r-*` fields, and stage vocabularies.
- The KB clone present (path in `outreach-context` when available); otherwise stop and tell the user.

## Procedure

1. Triage (campaign mode only). From the briefs, rank labs reach or drop with one-line reasons. Landscape findings weigh: an in-team engineer or a school data manager demotes or reshapes the angle; labs already supported elsewhere say so. Encode triage as each Lab concept's `x-it4r-stage` (active, latent, dropped) and update its `generated`. Present the table to the user and stop for approval before drafting anything.
2. Draft one email per approved lab. For each offer in the draft:
   a. Ground it in the brief's demonstrated work, ongoing work, or, only if the anchor artifact itself names the direction as planned, future work.
   b. Classify it: demonstrated / ongoing / future-leaning. A future-leaning offer without that named direction is rewritten toward demonstrated reality, not deleted.
   c. Adapt to the landscape: life-sciences schools with data managers get RSE-side offers only; labs with in-team engineers get complements, not duplicates.
3. Apply the outreach style: first-name salutations (non-professors), 'Best regards' + blank line + the sender's first name from `outreach-context`, body refers to 'IT4R team', 'data, code, and AI integration' with Oxford comma, short full sentences, capital first letters, no em dashes.
4. Deliver drafts in chat (MEDIA where useful). Drafts never enter the repo before they are sent.
5. On send (the user confirms): file `interactions/YYYY-MM-DD-<lab>-<slug>.md` as an Interaction concept with `type: Interaction`, `title`, `description`, `x-it4r-date`, `x-it4r-lab`, `x-it4r-channel`, `x-it4r-kind`, `x-it4r-outcome`, `x-it4r-follow-up`, and `generated`. Add `sources` only when the email rests on an in-bundle artifact or URL. Update the lab brief: `x-it4r-stage` active, `x-it4r-last-contact`, support-angle deltas, and `generated`. Create or update `engagements/<slug>.md` as an Engagement concept with `x-it4r-stage: contacted` when the email opens a concrete opportunity.
6. Rebuild PIPELINE.md and the directory `index.md` files (`python3 scripts/build_pipeline.py`, exit 0), append a dated bullet to `log.md`, commit with the configured git identity, NEVER push.
7. Report: triage decisions, drafts delivered, records filed, stages changed, TODOs open.

## Rules

- The grounding audit gate is absolute: no offer leaves a draft unclassified.
- One interaction record per lab per round, on send. Fold scheduling or thank-you replies into the record they belong to.
- Follow OKF v0.3: every concept carries `type`, `title`, and `description`; funnel state is `x-it4r-stage` (labs: active, latent, dropped; engagements: lead, contacted, in-discussion, signed, delivered, closed). OKF `status` is reserved for draft/stable/deprecated and is not funnel state.
- Update `generated` on meaningful edits (`<tool>/<model>`, never `human:`). Never write `verified` unless a named person confirmed the content and stated their id; never invent `sources`.
- Channel and kind vocabularies follow what sibling interaction records already use; the README fixes frontmatter fields and stages, not these values.

## Pitfalls

- Send status lives with the user, not in any tool: mark 'send status unverified' when filing on their word.
- Campaign rounds repeat: refresh stages (`x-it4r-stage`) from the clone before triaging; the last round's drops stay dropped unless the user reopens them.

## Verification

- No unsent draft exists under the repo path.
- Every filed record rebuilds the pipeline and directory indexes cleanly and is committed; nothing pushed.
- Every concept carries `type`, `title`, and `description`.
