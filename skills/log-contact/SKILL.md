---
name: log-contact
description: Use after any lab contact — a quick chat, coffee, call, email reply, or meeting — to file it into the outreach KB from rough notes or a transcript. Distills the contact into an interaction record, updates the lab brief and engagement status, regenerates the pipeline view, and commits. The agentic skills lab-brief, lab-outreach, and lab-meeting-prep file their own records inline.
user-invocable: true
---

# Log contact

File a contact into the outreach KB (repo `EPFL-ENAC/it4r-outreach-kb`,
private). The README in that repo is the schema authority; read it if the
schema below seems off.

## When to invoke

The user shares rough notes, a transcript, or an outcome from any outreach
contact: quick chat, coffee, call, email reply, meeting. The agentic skills
lab-brief, lab-outreach, and lab-meeting-prep file their own records inline;
use this skill for ad-hoc contacts and for outcomes those sessions left
unfiled.

## Method

1. Identify the lab. If `labs/<slug>.md` does not exist, create the brief
   from the shallow template in the README and mark every unverified field
   TODO.
2. Write `interactions/YYYY-MM-DD-<lab>-<short-slug>.md` with frontmatter
   (date, lab, channel, kind, outcome, follow_up) and a distilled body. Never
   archive raw transcripts; they stay in the chat. Match channel and kind to
   the vocabulary already used in sibling interaction records; the README
   fixes frontmatter fields but not these values. Before writing, cross-check
   the stated date against existing records for the lab: a meeting cannot
   predate its own prep record. When shared notes carry no date, read the
   Notion section's block children and use their created/edited timestamps
   (converted to local time) as the date, reconciled with any prep record,
   and state the basis in one line in the record body. If the dates conflict,
   ask the user; if they do not answer, file as stated with the conflict
   flagged in the record, then patch every occurrence when they answer.
3. If a prior meeting-prep record prepared this contact, update that record's
   follow_up to point at the new interaction record instead of leaving a
   stale TODO.
4. Update the lab brief: last_contact, status, people, and support-angle
   deltas only. Do not rewrite sections that did not change.
5. If the contact implies an opportunity or moves one, create or update
   `engagements/<slug>.md` (status, technologies, links). Notion stays
   canonical for signed agreements: mirror the few searchable fields and link
   the page. A Notion discussion section often pairs with a standalone page
   for the artifact it produced (pilot request, agreement, meeting): take
   dates and request details from the standalone page, put its URL in the
   engagement's notion_url, and link both pages from the lab brief. Access
   paths, integration setup, and where team setup docs live:
   `references/notion-seeding.md`.
6. Run `python3 scripts/build_pipeline.py` inside the repo; it must exit 0
   before committing.
7. Commit with the user's git identity. Never push; the user pushes from
   their machine.
8. Report what was filed: file paths, status changes, and TODOs left open.

## Rules

- Distill, do not dump: short full sentences, capital first letters, no em
  dashes.
- Never invent values. TODO marks unknowns; unverified claims say so (for
  example 'send status unverified').
- Treat personal names in rough notes as unverified spellings; check the
  verbatim cards in `sources/` for the canonical spelling first and use it
  when found, otherwise file as given. When the user corrects a filed fact (a
  name, a date, a truncated phrase), fix every occurrence across interaction
  record, lab brief, and engagement, including frontmatter and the
  interaction file name (git mv when the date changes), before rebuilding.
- One interaction file per contact with its own content; fold bare scheduling
  or thank-you follow-ups into the record they produced instead of creating
  near-empty files.
- A contact thread can cross from one lab into a parent organization or
  another team; file each new contact under the brief that owns the people
  involved, and cross-link both briefs in their Notes sections so the threads
  stay findable in both directions.
- Candid assessments belong in the record; the repo is private.
- If the repo mount or the pipeline script is missing, stop and tell the user
  instead of improvising.
- OpenViking indexing and syncing of this repo: always re-add with the
  canonical `to` URI `viking://resources/EPFL-ENAC/it4r-outreach-kb`;
  duplicate indexings cannot be deleted by agent tools.
- When a filing session ends with an unpushed commit and the OpenViking sync
  exists, tell the user the index is now stale until they push.
