---
name: log-contact
description: Use after any lab contact — a quick chat, coffee, call, email reply, or meeting — to file it into the outreach KB from rough notes or a transcript. Distills the contact into an OKF interaction concept, updates the lab brief and engagement stage, regenerates the pipeline and directory indexes, and commits. The agentic skills lab-brief, lab-outreach, and lab-meeting-prep file their own records inline.
user-invocable: true
---

# Log contact

File a contact into the outreach KB (repo `EPFL-ENAC/it4r-outreach-kb`,
private). The repository is an OKF v0.3 bundle; its README is the schema
authority. Read it if the schema below seems off.

## When to invoke

The user shares rough notes, a transcript, or an outcome from any outreach
contact: quick chat, coffee, call, email reply, meeting. The agentic skills
lab-brief, lab-outreach, and lab-meeting-prep file their own records inline;
use this skill for ad-hoc contacts and for outcomes those sessions left
unfiled.

## Method

1. Identify the lab. If `labs/<slug>.md` does not exist, create the brief
   from the shallow template in the README as a Lab concept (`type: Lab`,
   `title`, `description`, and the `x-it4r-*` fields) and mark every
   unverified field TODO.
2. Write `interactions/YYYY-MM-DD-<lab>-<short-slug>.md` as an Interaction
   concept. Frontmatter: `type: Interaction`, `title`, `description` (one
   sentence), `x-it4r-date`, `x-it4r-lab`, `x-it4r-channel`, `x-it4r-kind`,
   `x-it4r-outcome`, `x-it4r-follow-up`, and
   `generated: {by: <tool>/<model>, at: <RFC 3339 UTC>}`. Add `sources`
   entries when the contact rests on an in-bundle artifact (for example a
   poster card under `/sources/`) or an external URL; never invent a source.
   The body is distilled prose. Never archive raw transcripts; they stay in
   the chat. Match channel and kind to the vocabulary already used in
   sibling interaction records; the README fixes frontmatter fields but not
   these values. Before writing, cross-check the stated date against
   existing records for the lab: a meeting cannot predate its own prep
   record. When shared notes carry no date, read the Notion section's block
   children and use their created/edited timestamps (converted to local
   time) as the date, reconciled with any prep record, and state the basis
   in one line in the record body. If the dates conflict, ask the user; if
   they do not answer, file as stated with the conflict flagged in the
   record, then patch every occurrence when they answer.
3. If a prior meeting-prep record prepared this contact, update that record's
   `x-it4r-follow-up` to point at the new interaction record instead of
   leaving a stale TODO.
4. Update the lab brief: `x-it4r-last-contact`, `x-it4r-stage`, people, and
   support-angle deltas only. Do not rewrite sections that did not change.
   Update `generated` because the brief changed.
5. If the contact implies an opportunity or moves one, create or update
   `engagements/<slug>.md` as an Engagement concept (`type: Engagement`,
   `title`, `description`, `x-it4r-lab`, `x-it4r-stage`,
   `x-it4r-technologies`, `x-it4r-notion-url`, `x-it4r-app-urls`,
   `x-it4r-repo-urls`, `generated`). Notion stays canonical for signed
   agreements: mirror the few searchable fields and link the page. A Notion
   discussion section often pairs with a standalone page for the artifact it
   produced (pilot request, agreement, meeting): take dates and request
   details from the standalone page, put its URL in the engagement's
   `x-it4r-notion-url`, and link both pages from the lab brief. Access
   paths, integration setup, and where team setup docs live:
   `references/notion-seeding.md`.
6. Run `python3 scripts/build_pipeline.py` inside the repo; it regenerates
   PIPELINE.md and the directory `index.md` files and must exit 0 before
   committing.
7. Append a dated bullet to `log.md` for the filing.
8. Commit with the user's git identity. Never push; the user pushes from
   their machine.
9. Report what was filed: file paths, stage changes, and TODOs left open.

## Rules

- Follow OKF v0.3: every concept carries `type`, `title`, and `description`;
  funnel state lives in `x-it4r-stage` (labs: active, latent, dropped;
  engagements: lead, contacted, in-discussion, signed, delivered, closed).
  OKF `status` is reserved for the knowledge lifecycle draft, stable,
  deprecated, and is not funnel state.
- Update `generated` on every meaningful create or edit, with your tool and
  model as `<producer>/<version>` (for example `hermes-agent/<model>` or
  `claude-code/<model>`; never `human:`). Never write `verified` unless a
  named person has confirmed the content; use their stated id as
  `human:<id>` and the current RFC 3339 UTC time. Never backfill or imply
  verification.
- `sources` entries carry `id`, `resource`, and `title`. In-bundle resources
  are paths from the bundle root with a leading `/` and percent-encoded
  spaces. Cite a poster card by its `/sources/foundations-day-2026/...md`
  path, not its JPEG. Omit `sources` when no source exists; never invent one.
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
