# IT4R capabilities reference

Source of truth for what ENAC IT4R can offer in outreach. Every offer made by
lab-outreach and lab-meeting-prep must come from this file, adapted to the
lab's landscape.

## Verify-before-meeting

Specific claims made in a meeting must be re-checked against the wiki sources
below on the day of the meeting. The wiki is the authority for
infrastructure; this file is the distilled offer. If this file and the wiki
disagree, the wiki wins: fix this file via a branch and PR in this kit repo,
then use the wiki version.

## What IT4R offers

### Software engineering (RSE)

- Pilots and project work with labs: designing and building research
  software, ports, and pipelines. Evidence in the KB engagements: modalshift
  (signed, GTFS and MOTIS tooling), lnco-home-testing, uphummel-apathy-support,
  lorach-vr-calibration-prototype, lpdi-sparc-pipeline.
- Maintenance, reproducibility, and key-person risk reduction for existing
  lab software.
- Embedded RSE: integrate a research software engineer into the lab at an
  agreed percentage (for example 10 to 25 percent), with on-site presence once
  a week to fit into the lab's research processes. This mirrors the SV-IT
  data manager placement model in the SV faculty. The alternative is project
  mode with a defined objective; only effective hours are billed, at the FNS
  U1 rate of 98 CHF per hour.

### Data management

- Data management plans (for example SNSF ORD), privacy and legal compliance
  analysis, data flow documentation, Data Help Desk support.
- Guardrail: life-sciences schools have their own data managers. There, offer
  only RSE-side work, never duplicate data management.

### AI engineering

- GenAI integration, agentic tooling, AI pipelines packaged for
  reproducibility, model hosting on EPFL infrastructure.
- RCP AIaaS: OpenAI-compatible endpoint at https://inference.rcp.epfl.ch/v1.
  Basic key: 1 concurrent request. Premium key: 5 concurrent requests. The
  model list is restricted; verify the current list against the endpoint
  before promising a model.

### Infrastructure IT4R runs (wiki: Service catalog)

- Kubernetes hosting, public via enac-k8s.epfl.ch; Keycloak SSO for apps;
  Git LFS server; CDNs; enac-ai-reviewer (AI review bot for GitHub PRs and
  issues); VMs via XaaS load balancers (public and EPFL-only); package
  publishing via GitHub and GitLab; monitoring.
- Source: viking://resources/EPFL-ENAC/wiki/Wiki/Service catalog.md

### Via RCP (wiki: IT4R x RCP)

- Storage as a service; hardware as a service (HaaS, GPU machines via RCP);
  container as a service (runai; service-account usage is an open item); AI
  as a service.
- Source: viking://resources/EPFL-ENAC/wiki/Wiki/IT4R x RCP.md

## What IT4R does not claim

- Central EPFL ITS services (identity, Gaspar, Exchange, central HPC
  allocations): never promise them.
- GPU capacity beyond what RCP actually grants: describe as 'we can request',
  not 'we provide'.
- Anything not in this file: agree it with the team before offering it, then
  add it here.

## Maintenance

- Update via a branch and PR in this kit repo when the wiki changes or after
  a review corrects an offer.
- Version 0.1.0, drafted from the wiki and the KB engagements. Pending the
  team's review pass before first real use.
