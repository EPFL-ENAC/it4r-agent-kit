# Notion as a source for the outreach KB

## Division of content (standing decision)

- Notion stays canonical for signed agreements only. The KB covers the funnel
  around it: labs, key people, contacts from first chat, opportunities and
  engagements, candid internal assessments.
- When seeding from Notion, mirror only the few searchable agreement fields
  (lab, amount, tech, app and repo URLs) into `engagements/` records and link
  the Notion page. Never copy whole Notion pages into the KB.

## Access paths

1. **Hosted Notion MCP (OAuth).** Install `https://mcp.notion.com/mcp` as a
   plain MCP server with OAuth auth, authorize the Notion account in the
   browser, and grant the connection access to the relevant workspace pages.
   Mutations need explicit user consent before installing.
2. **Internal integration token (`notion` skill / ntn CLI).** Create an
   internal integration at notion.so/profile/integrations in the team
   workspace, connect it to the target database and pages with read-content
   access, keep the secret in an environment variable (never in files or
   output). This matches the team's established scraper pattern and needs no
   OAuth.

Pitfall: an integration that is not connected to the dashboard page, its
parent pages, and every returned card answers 403/404 even with a valid
token. For the IT4R agreements dashboard, connect
`General / ENAC-IT4R Home / Advanced Services` and its parents.

## Finding team-internal setup docs

Only needed when filing requires a setup doc that is not in the KB, for
example the Notion integration steps above. Search in this order. The
ordering is a lesson, not a preference: the wiki's OpenViking index misses
pages, so an empty result there does not mean the wiki lacks the page.

1. OpenViking, scoped to `viking://resources/EPFL-ENAC/wiki`, if available.
2. The live wiki at `https://enac-it-wiki.epfl.ch/`: curl the index, list the
   nav hrefs, then curl individual pages and strip HTML (python re over the
   curl output).
3. The GitHub org:
   `https://api.github.com/search/repositories?q=org:EPFL-ENAC+<keyword>`
   (works unauthenticated) and the org repo listing sorted by update.
   Colleague-built tooling usually lives in an org repo, not the wiki; repo
   READMEs carry the setup steps. Code search needs auth; repo search does
   not.
