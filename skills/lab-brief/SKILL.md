---
name: lab-brief
description: Use when scouting an EPFL lab or researcher for outreach — an EPFL person name, a lab, a poster, or a paper must become a ground-truth brief in the OKF outreach KB. Resolves the anchor, runs the prior-contact and landscape checks, and writes or updates the Lab concept at labs/<slug>.md. Not for drafting outreach (lab-outreach) or meeting prep (lab-meeting-prep).
user-invocable: true
---

# lab-brief

Ground-truth discovery for outreach. Resolves an anchor (EPFL person, lab, poster, or paper) into a living brief at `labs/<slug>.md` in the outreach KB (repo `EPFL-ENAC/it4r-outreach-kb`, private), an OKF v0.3 bundle. Load the local `outreach-context` skill first when available: it supplies the clone path, user identity, OpenViking resource URI, and host-push workflow. It does not draft outreach emails or prepare meetings; the sibling skills own those.

## When to Use

- A campaign: a batch of posters or cards from an event, one brief per lab.
- A targeted lab to scout, with no specific artifact.
- A deep standalone brief on one lab, on request.
- Don't use for: filing a contact (log-contact), drafting emails (lab-outreach), meeting prep (lab-meeting-prep).

## Prerequisites

- A local clone of the outreach KB; `outreach-context` gives its path when available. If the clone or `scripts/build_pipeline.py` is missing, stop and tell the user instead of improvising.
- The KB repo README defines the schema: OKF concept types, frontmatter fields, stages, file naming. Where this skill and the README disagree, the README wins; fix this skill via a branch and PR in this kit repo.

## Depth dial

- Shallow (default for outreach): enough ground truth to be pertinent, not to explain the science. Research the lab page, PI and key people, 2-3 recent outputs, and tooling signals (GitHub orgs, job ads, news).
- Deep (on request, or as input to lab-meeting-prep): adds research themes, methods, datasets, software stack, and collaborations.

## Procedure

1. Resolve the anchor to one lab and one slug. A person resolves to their lab; a poster or paper resolves to the authors' lab. For campaign cards, check `sources/` first: the card may already carry the facts. If `labs/<slug>.md` already exists, update it instead of overwriting, deltas only.
2. Run the prior-contact check, layered, and record every finding with its source:
   a. The mounted clone first: search `labs/`, `interactions/`, `engagements/`, and `PIPELINE.md` for the lab and people names. The clone is the source of truth.
   b. A scoped OpenViking search under the resource URI in `outreach-context`, if the setup indexes the KB. The index can lag up to an hour behind a push; when clone and index disagree, trust the clone.
   c. Notion, best-effort, for projects and agreements (access paths in the log-contact skill's `references/notion-seeding.md`). Read it via the API-key internal integration MCP server, never the hosted OAuth connector, which lacks the privileges. Skip silently if unreachable. An empty Notion search is partial evidence only: the integration sees just the pages connected to it, so never file it as proof of no prior contact.
   d. One batched question to the user listing labs whose prior contact came back empty or uncertain. Never one question per lab. The user's own recollection of prior contact (an interview series, a discussion) is a valid source layer: record it as "per the user" with the context, not as a bare assertion.
3. Research the lab on the web: official page, recent papers, GitHub organizations, news. Shallow stays at pertinence; deep goes into methods and data. EPFL group sites follow `www.epfl.ch/labs/<slug>/` with predictable `people/`, `research/`, `publications/` subpages: fetch them directly instead of guessing URLs. The site slug often differs from the unit slug (unit UPLEM serves at `labs/lemaitrelab/lemaitre-lab/`); when the guess 404s, take the real URL from the PI's people.epfl.ch profile or a web search, never from the unit code. When the web-extract backend is search-only, curl the pages and strip HTML with a small python script. For a deep brief, pull the full text of 1-2 recent papers and read their methods sections: that is where a lab's actual analysis stack shows up (statistical software, workflow managers, code and data deposits), and lab pages rarely say it. Full text that works: bioRxiv `<doi-path>.full` with a browser User-Agent, eLife `api.elifesciences.org/articles/<id>` (the JSON `body` field), Europe PMC `fullTextXML` (flaky, retry via the eLife API). NCBI PMC E-utilities title search returns irrelevant papers for method-worded queries; do not treat its first hit as the paper. Unauthenticated GitHub user and org searches routinely return empty or validation errors: a miss is "no dedicated org found", marked unverified, never a bare absence claim, unless the user confirms it.
4. Run the landscape check (mandatory, prominent section in the brief): in-team software engineers or data scientists (news, GitHub, job ads), school-level data managers, other EPFL support units, and any prior IT4R contact. Source-attributed: each claim carries where it came from, or an explicit unverified mark. Cross-check research-page credits against the official unit directory before calling anyone in-team: lab pages credit core-facility staff as "lab IT" for a project, and the unit directory (search.epfl.ch, JS-only; use the team page or ask the user) is the authority on membership.
5. Write or update `labs/<slug>.md` as an OKF Lab concept: `type: Lab`, `title` (lab name), `description` (one sentence), `x-it4r-pi`, `x-it4r-institution`, `x-it4r-affiliation`, `x-it4r-stage`, `x-it4r-last-contact`, `x-it4r-event` when the anchor is an event, and `generated: {by: <tool>/<model>, at: <RFC 3339 UTC>}`. Add `sources` entries (`id`, `resource`, `title`) for in-bundle poster cards and external URLs the brief rests on; paths from the bundle root start with `/` and percent-encode spaces. TODO for unknowns, never invented values; the landscape and prior-contact section near the top; a notes section for candid assessments. When the brief is anchored to a scheduled meeting (interview series, invited talk), add a short Meeting context section near the top with the date and purpose: lab-meeting-prep consumes it as deltas. For a themed interview (for example on GenAI practices), keep the brief research-first: the body covers the science, methods, and analysis structure; the theme's angles land in the notes section, not as the organizing frame. Resolve `affiliation` from the official EPFL unit path on people.epfl.ch or the verbatim event card; the README fixes the vocabulary and the multi-value rule.
6. Rebuild PIPELINE.md and the directory `index.md` files: `python3 scripts/build_pipeline.py` inside the repo, must exit 0. Append a dated bullet to `log.md`. Commit with the configured git identity. NEVER push; the user pushes from the host.
7. Report: brief path, `x-it4r-stage` set, landscape findings, prior-contact findings with sources, TODOs left open.

## Rules

- One living brief per lab. Update, never fork.
- Follow OKF v0.3: every concept carries `type`, `title`, and `description`; funnel state is `x-it4r-stage` (active, latent, dropped). OKF `status` is reserved for draft/stable/deprecated and is not funnel state.
- Update `generated` on every meaningful create or edit with your tool and model as `<producer>/<version>` (never `human:`). Never write `verified` unless a named person confirmed the content and stated their id (`human:<id>`); existing concepts stay unverified, never backfill verification. Never invent `sources`; omit the field when there is none.
- Never invent values. TODO marks unknowns; unverified claims say so in the text.
- Distill: short full sentences, capital first letters, no em dashes.
- The repository is private; candid assessments are allowed in the brief.

## Pitfalls

- If the clone shares git state with a host worktree, prune before branch switches, and expect the user's pushes to have moved origin.
- Campaign mode with many labs: batch the research, batch the question in step 2d, and commit once at the end.

## Verification

- `build_pipeline.py` exits 0, tree committed, no push attempted.
- Every concept carries `type`, `title`, and `description`; every landscape and prior-contact claim in the brief carries a source or an unverified mark.
