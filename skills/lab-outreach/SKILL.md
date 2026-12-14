---
name: lab-outreach
description: Use when reaching out to labs — triage a batch of lab briefs into reach or drop, checkpoint with the user, then draft cold-call emails where every support offer passes a grounding audit. Appends the interaction record on send. Not for brief creation (lab-brief), meeting prep (lab-meeting-prep), or filing contacts that already happened (log-contact).
user-invocable: true
---

# Lab outreach

Draft cold-call outreach from the briefs in the outreach KB (repo
`EPFL-ENAC/it4r-outreach-kb`). Campaign mode triages a batch and stops for
the user's approval before drafting; targeted mode drafts for one lab. Every
offer passes the grounding audit. Nothing unsent lands in the repo.

## When to invoke

- A campaign round: triage a set of lab briefs, for example an event cohort,
  checkpoint, then drafts.
- A targeted cold call of one lab.

## Prerequisites

- Briefs exist for the target labs. Run lab-brief first for missing ones.
- The capabilities reference: `skills/lab-outreach/references/capabilities.md`
  in this kit. It governs what IT4R may offer. Review it before first use and
  keep it current; it encodes the team's offer, not one person's.

## Method

1. Triage (campaign mode only). From the briefs, rank labs reach or drop with
   one-line reasons. Landscape findings weigh: an in-team engineer or a
   school data manager demotes or reshapes the angle; labs already supported
   elsewhere say so. Encode triage as lab brief statuses (active, latent,
   dropped). Present the table and stop for approval before drafting.
2. Draft one email per approved lab. For each offer in the draft:
   - Ground it in the brief's demonstrated work, ongoing work, or, only if
     the anchor artifact itself names the direction as planned, future work.
   - Classify it: demonstrated / ongoing / future-leaning. A future-leaning
     offer without that named direction is rewritten toward demonstrated
     reality, not deleted.
   - Adapt to the landscape: life-sciences schools with data managers get
     RSE-side offers only; labs with in-team engineers get complements, not
     duplicates.
3. Apply the outreach style. House rules: the body refers to the IT4R team,
   uses 'data, code, and AI integration' with the Oxford comma, short full
   sentences, capital first letters, no em dashes. Personal rules, adapted
   per sender: first-name salutations for non-professors, 'Best regards'
   plus a blank line plus the first name as signature.
4. Deliver drafts in chat. Drafts never enter the repo before they are sent.
5. On send (the user confirms): file
   `interactions/YYYY-MM-DD-<lab>-<slug>.md` with frontmatter (date, lab,
   channel, kind, outcome, follow_up), distilled body, follow_up set. Update
   the brief: status contacted, last_contact, support-angle deltas. Create or
   update `engagements/<slug>.md` when the email opens a concrete
   opportunity.
6. Rebuild the pipeline view (`python3 scripts/build_pipeline.py`, exit 0),
   commit with the user's git identity, never push.
7. Report: triage decisions, drafts delivered, records filed, statuses
   changed, open TODOs.

## Rules

- The grounding audit gate is absolute: no offer leaves a draft unclassified.
- One interaction record per lab per round, on send.
- Statuses and vocabularies follow what sibling interaction records already
  use; the README fixes frontmatter fields, not value vocabularies.

## Pitfalls

- Send status lives with the user, not in any tool: mark 'send status
  unverified' when filing on their word.
- Campaign rounds repeat: refresh statuses from the clone before triaging;
  the last round's drops stay dropped unless the user reopens them.

## Verification

- No unsent draft exists under the repo path.
- Every filed record rebuilds the pipeline cleanly and is committed.
