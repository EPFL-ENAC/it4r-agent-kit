# OKF v0.3 schema for the outreach KB

The repository README is the schema authority. This reference records the maintained bundle shape, trust rules, and optional-family decisions so a filing session does not have to re-derive them.

## Concept types

| `type` | Path | Purpose |
|---|---|---|
| `Lab` | `labs/<slug>.md` | One living brief per lab. |
| `Interaction` | `interactions/YYYY-MM-DD-<lab>-<slug>.md` | Append-only record of one contact. |
| `Engagement` | `engagements/<slug>.md` | One opportunity or agreement. |
| `Reference` | `sources/...md` | Verbatim source card; `resource` points at its poster JPEG. |

Every concept carries `type`, `title`, and `description`. `README.md`, `PIPELINE.md`, root `index.md`, `log.md`, and directory `index.md` files are not concepts.

## Frontmatter fields

OKF core fields stay unprefixed: `type`, `title`, `description`, `resource`, `sources`, `generated`, `verified`, `status`, `superseded_by`, `stale_after`. IT4R domain fields use the `x-it4r-*` namespace:

- Lab: `x-it4r-pi`, `x-it4r-institution`, `x-it4r-affiliation`, `x-it4r-stage`, `x-it4r-last-contact`, `x-it4r-event`.
- Interaction: `x-it4r-date`, `x-it4r-lab`, `x-it4r-channel`, `x-it4r-kind`, `x-it4r-outcome`, `x-it4r-follow-up`.
- Engagement: `x-it4r-lab`, `x-it4r-stage`, `x-it4r-amount`, `x-it4r-technologies`, `x-it4r-notion-url`, `x-it4r-app-urls`, `x-it4r-repo-urls`.

Funnel state is `x-it4r-stage`: labs use active, latent, dropped; engagements use lead, contacted, in-discussion, signed, delivered, closed. OKF `status` is knowledge lifecycle only: draft, stable, deprecated.

## Trust: generated and verified

- `generated: {by: <actor>, at: <RFC 3339 UTC>}` records the last meaningful content change. Agents use `<tool>/<model>`; a person editing directly uses `human:<id>`. Format-only or link-repair edits do not change it.
- `verified` is a list of `{by, at}` confirmation events. Add one only when a named person or process confirmed the content against its source. Writing new information is generation, not confirmation.
- A verification is current only when its `at` is at or after `generated.at`, or when `generated` is absent. Older events stay in the file as history and must not be deleted.
- Trust tiers are computed from current events: none is unverified, non-human actors only is machine-confirmed, any current `human:<id>` event is human-reviewed.
- Existing concepts migrated without trust fields stay unverified until a meaningful edit or a recorded human confirmation. Never backfill or imply verification.

## Sources and provenance

- `sources` entries hold `id`, `resource`, and `title`. In-bundle paths start with `/` from the bundle root and percent-encode spaces. Cite a poster card `.md`, not its JPEG.
- A `Reference` card uses `resource` for the underlying poster JPEG; it does not need a `sources` entry.
- Existing provenance is metadata-level. Per-claim Markdown footnotes are optional and were not retrofitted into existing bodies; omit `sources` when no source exists and never invent one.

## Optional families and current policy

- `status` with `superseded_by`: retire or replace a concept with `status: deprecated` and `superseded_by: /path/to/replacement.md`. Funnel stage never goes here.
- `stale_after`: an absolute RFC 3339 instant for a known review date. Omit when no date is known; never guess one.
- Attested Computation: not used. The KB publishes no sanctioned computed numbers; engagement amounts stay Notion-owned strings or TODO. Add the type only if the KB starts publishing derived metrics with an approved computation and deterministic attester.

## Generated views and validation

- `python3 scripts/build_pipeline.py` regenerates `PIPELINE.md` and the directory `index.md` files, then exits 0. Never hand-edit those outputs. Append a dated bullet to `log.md` for the change.
- The build script parses top-level scalar frontmatter only; nested `sources`, `generated`, and `verified` blocks are ignored for the pipeline and indexes, so pipeline-used fields must stay top-level scalars.
- On a structural rewrite, preserve the body bytes after the closing frontmatter fence and the original newline boundary; an extra separator inserts a blank line into every file.
- The official OKF validator (`open-knowledge-format/open-knowledge-format`, `skills/okf-generate/scripts/validate.py`) needs PyYAML. A conformant bundle reports zero errors; `README.md` and `PIPELINE.md` each raise an expected W120 non-concept warning, so run non-strict for exit 0.
