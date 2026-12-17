---
name: lab-brief
description: Use when scouting an EPFL lab or researcher for outreach — an EPFL person name, a lab, a poster, or a paper must become a ground-truth brief in the OKF outreach KB. Resolves the anchor, runs the prior-contact and landscape checks, and writes or updates the Lab concept at labs/<slug>.md. Not for drafting outreach (lab-outreach) or meeting prep (lab-meeting-prep).
user-invocable: true
---

# Lab brief

Turn an outreach anchor into ground truth. The anchor is one of: an EPFL
person, a lab, a poster from an event, or a paper. The output is one living
brief per lab at `labs/<slug>.md` in the outreach knowledge base, the repo
`EPFL-ENAC/it4r-outreach-kb` (private), an OKF v0.3 bundle. The brief is what
lab-outreach and lab-meeting-prep build on; this skill does not draft emails
and does not prepare meetings.

## When to invoke

- A campaign: a batch of posters or cards from an event, one brief per lab.
- A targeted lab to scout, with no specific artifact.
- A deep standalone brief on one lab, on request.

## Prerequisites

- A local clone of the outreach KB. Record the path once per setup; the
  founding setup uses `/Outreach/it4r-outreach-kb`. If the clone or
  `scripts/build_pipeline.py` is missing, stop and ask instead of improvising.
- The KB repo README defines the schema: concept types, frontmatter fields,
  stages, file naming. Where this skill and the README disagree, the README
  wins; fix this skill via a PR in this kit repo.

## Depth dial

- Shallow (default for outreach): enough ground truth to be pertinent, not to
  explain the science. Lab page, PI and key people, two or three recent
  outputs, tooling signals (GitHub orgs, job ads, news).
- Deep (on request, or as input to lab-meeting-prep): adds research themes,
  methods, datasets, software stack, and collaborations.

## Method

1. Resolve the anchor to one lab and one slug. A person resolves to their
   lab; a poster or paper resolves to the authors' lab. For campaign cards,
   check `sources/` first: the card may already carry the facts. If
   `labs/<slug>.md` exists, update it with deltas instead of overwriting.
2. Run the prior-contact check, layered, and record every finding with its
   source:
   - The clone first: search `labs/`, `interactions/`, `engagements/`, and
     `PIPELINE.md` for the lab and people names. The clone is the source of
     truth.
   - OpenViking, if your setup has it: the repo is indexed at
     `viking://resources/EPFL-ENAC/it4r-outreach-kb` with an hourly sync. The
     index can lag an hour behind a push; when clone and index disagree, the
     clone wins.
   - Notion, best-effort, for projects and agreements. Access paths:
     `skills/log-contact/references/notion-seeding.md` in this kit. Skip
     silently if unreachable.
   - One batched question to the user listing labs whose prior contact came
     back empty or uncertain. Never one question per lab.
3. Research the lab on the web: official page, recent papers, GitHub
   organizations, news.
4. Run the landscape check, a mandatory and prominent section of the brief:
   in-team software engineers or data scientists (news, GitHub, job ads),
   school-level data managers, other EPFL support units, prior IT4R contact.
   Every claim carries its source or an explicit unverified mark.
5. Write or update the brief as an OKF Lab concept:
   - Frontmatter: `type: Lab`, `title` (lab name), `description` (one
     sentence), `x-it4r-pi`, `x-it4r-institution`, `x-it4r-affiliation`,
     `x-it4r-stage`, `x-it4r-last-contact`, `x-it4r-event` when the anchor
     is an event, and `generated: {by: <tool>/<model>, at: <RFC 3339 UTC>}`.
   - Add `sources` entries (`id`, `resource`, `title`) for in-bundle poster
     cards and for external URLs the brief actually rests on. Card paths are
     `/sources/foundations-day-2026/<card>.md` with spaces percent-encoded.
     Never invent a source; omit `sources` when there is none.
   - TODO for unknowns, never invented values. The landscape and
     prior-contact section sits near the top; a notes section holds candid
     assessments.
6. Rebuild the pipeline view and directory indexes
   (`python3 scripts/build_pipeline.py` inside the repo, must exit 0).
   Append a dated bullet to `log.md`. Commit with the user's git identity.
   Never push; the user pushes.
7. Report: brief path, `x-it4r-stage` set, landscape findings, prior-contact
   findings with sources, open TODOs.

## Rules

- One living brief per lab. Update, never fork.
- Follow OKF v0.3: every concept carries `type`, `title`, and `description`;
  funnel state is `x-it4r-stage` (active, latent, dropped). OKF `status` is
  reserved for draft, stable, deprecated, and is not funnel state.
- Update `generated` on every meaningful create or edit, with your tool and
  model as `<producer>/<version>` (never `human:`). Never write `verified`
  unless a named person confirmed the content and stated their id
  (`human:<id>`); never backfill verification.
- Never invent values. TODO marks unknowns; unverified claims say so in text.
- Distill: short full sentences, capital first letters.

## Pitfalls

- Campaign mode with many labs: batch the research, batch the question in
  step 2, and commit once at the end.

## Verification

- The pipeline script exits 0, the tree is committed, nothing was pushed.
- Every concept carries `type`, `title`, and `description`; every landscape
  and prior-contact claim carries a source or an unverified mark.
