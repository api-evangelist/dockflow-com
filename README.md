# Dockflow

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Dockflow is a container visibility platform for freight forwarders, shippers and logistics teams. It tracks ocean containers from carrier, terminal and AIS data, raises free-time and demurrage alerts and handles shipment documents. Its v3 REST API sends tradeflows and documents in and reads tracking events back by polling or webhook, with official SDKs for TypeScript, Python, C#, Java and PHP and a UAT sandbox with mock tracking. Account holders create API keys in the API Console per environment and scope. Dockflow also runs a hosted MCP server for AI assistants, an embeddable tracking widget and compatibility APIs for teams migrating from ShipsGo, project44, Windward and Cargoes Flow. Pricing is not published; new customers start with a demo.

**Areas:** Shipping · Logistics · Container Tracking · Freight Forwarding · Supply Chain

## Dockflow on APIs.io

Everything profiled for Dockflow is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/dockflow-com/](https://apis.io/providers/dockflow-com/)** — or go straight to one of the APIs or properties below.

### APIs (18)

- [Dockflow ShipsGo Compatibility API](https://apis.io/apis/dockflow-com/dockflow-com-shipsgo-compatibility-api/) — A compatibility API that answers in the shape of the ShipsGo API so teams migrating from ShipsGo to Dockflow container tracking can point existing…
- [Dockflow project44 Compatibility API](https://apis.io/apis/dockflow-com/dockflow-com-project44-compatibility-api/) — A compatibility API that answers in the shape of the project44 API so teams migrating from project44 to Dockflow container tracking can point existing…
- [Dockflow Windward Compatibility API](https://apis.io/apis/dockflow-com/dockflow-com-windward-compatibility-api/) — A compatibility API that answers in the shape of the Windward API so teams migrating from Windward to Dockflow container tracking can point existing…
- [Dockflow Cargoes Flow Compatibility API](https://apis.io/apis/dockflow-com/dockflow-com-cargoes-flow-compatibility-api/) — A compatibility API that answers in the shape of the Cargoes Flow API so teams migrating from Cargoes Flow to Dockflow container tracking can point existing…
- [Dockflow Documents API](https://apis.io/apis/dockflow-com/dockflow-com-documents-api/) — Upload, list, update and delete the documents attached to a tradeflow (bills of lading, invoices, packing lists, certificates). Needs the `downstream` scope.
- [Dockflow Tradeflows API](https://apis.io/apis/dockflow-com/dockflow-com-tradeflows-api/) — Create, update and delete tradeflows: a shipment with its containers, bill of lading, booking, carrier and parties. Dockflow then tracks it. Needs the…
- [Dockflow Upstream API](https://apis.io/apis/dockflow-com/dockflow-com-upstream-api/) — Poll the tracking data Dockflow resolved for your tradeflows: milestone events, locations, containers, shipment details and vessels, changed since a…
- [Dockflow Widget API](https://apis.io/apis/dockflow-com/dockflow-com-widget-api/) — Search one shipment by container, bill of lading or booking number for the embeddable tracking widget. Needs the `widget` scope, which a key cannot combine…
- [Dockflow Authorize API](https://apis.io/apis/dockflow-com/dockflow-com-authorize-api/) — The Authorize API from Dockflow, for authorize.
- [Dockflow Callback API](https://apis.io/apis/dockflow-com/dockflow-com-callback-api/) — The Callback API from Dockflow, for callback.
- [Dockflow Device Auth API](https://apis.io/apis/dockflow-com/dockflow-com-device-auth-api/) — The Device Auth API from Dockflow, for device auth.
- [Dockflow Dockflow MCP Proxy API](https://apis.io/apis/dockflow-com/dockflow-com-dockflow-mcp-proxy-api/) — The Dockflow MCP Proxy API from Dockflow, for dockflow mcp proxy.
- [Dockflow Health API](https://apis.io/apis/dockflow-com/dockflow-com-health-api/) — The Health API from Dockflow, for health.
- [Dockflow Logout API](https://apis.io/apis/dockflow-com/dockflow-com-logout-api/) — The Logout API from Dockflow, for logout.
- [Dockflow Public API](https://apis.io/apis/dockflow-com/dockflow-com-public-api/) — The Public API from Dockflow, for public.
- [Dockflow Register API](https://apis.io/apis/dockflow-com/dockflow-com-register-api/) — The Register API from Dockflow, for register.
- [Dockflow Token API](https://apis.io/apis/dockflow-com/dockflow-com-token-api/) — The Token API from Dockflow, for token.
- [Dockflow .well Known API](https://apis.io/apis/dockflow-com/dockflow-com-well-known-api/) — The .well Known API from Dockflow, for .well known.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Dockflow Com Webhooks](https://apis.io/asyncapis/dockflow-com/dockflow-com-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Dockflow Agentic Access](https://apis.io/agentic-access/dockflow-com/dockflow-com-agentic-access/)

#### JSON Schema (8)

The data models the API reads and writes.

- [DocumentUpdate](https://apis.io/schemas/dockflow-com/dockflow-com-document-update/)
- [DocumentUpload](https://apis.io/schemas/dockflow-com/dockflow-com-document-upload/)
- [DocumentUploadUrlRequest](https://apis.io/schemas/dockflow-com/dockflow-com-document-upload-url-request/)
- [DownstreamTradeflow](https://apis.io/schemas/dockflow-com/dockflow-com-downstream-tradeflow/)
- [NotifyRequest](https://apis.io/schemas/dockflow-com/dockflow-com-notify-request/)
- [TrackRequest](https://apis.io/schemas/dockflow-com/dockflow-com-track-request/)
- [UpstreamRecord](https://apis.io/schemas/dockflow-com/dockflow-com-upstream-record/)
- [WidgetSearchResult](https://apis.io/schemas/dockflow-com/dockflow-com-widget-search-result/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Dockflow Com Context](https://apis.io/jsonld/dockflow-com/dockflow-com-context/)

#### Overlays (4)

OpenAPI overlays, including conversational phrasing for each operation.

- [Dockflow V3Document Overlay](https://apis.io/overlays/dockflow-com/dockflow-com-v3document-overlay/)
- [Dockflow V3Downstream Overlay](https://apis.io/overlays/dockflow-com/dockflow-com-v3downstream-overlay/)
- [Dockflow V3Upstream Overlay](https://apis.io/overlays/dockflow-com/dockflow-com-v3upstream-overlay/)
- [Dockflow Widgetsearch Overlay](https://apis.io/overlays/dockflow-com/dockflow-com-widgetsearch-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Dockflow API Rules](https://apis.io/rules/dockflow-com/dockflow-com-rules/)

#### Security (4)

Authentication, trust centre, and vulnerability disclosure.

- [Dockflow Authentication](https://apis.io/security/dockflow-com/dockflow-com-authentication/)
- [Dockflow Domain Security](https://apis.io/security/dockflow-com/dockflow-com-domain-security/)
- [Dockflow Trust Center](https://apis.io/security/dockflow-com/dockflow-com-trust-center/)
- [Dockflow Vulnerability Disclosure](https://apis.io/security/dockflow-com/dockflow-com-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Dockflow Plans Pricing](https://apis.io/plans/dockflow-com/dockflow-com-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Dockflow Rate Limits](https://apis.io/rate-limits/dockflow-com/dockflow-com-rate-limits/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://dockflow.com/)
- [Documentation](https://docs.dockflow.com/)
- [Getting started](https://docs.dockflow.com/api/start/)
- [API reference](https://docs.dockflow.com/api-reference/)
- [Support](https://support.dockflow.com/)
- [Changelog](https://docs.dockflow.com/api/changelog/)
- [Blog](https://dockflow.com/blog/)
- [Security](https://dockflow.com/booking/security/)
- [Trust centre](https://dockflow.com/trust/)
- [Terms of service](https://docs.dockflow.com/legal/general-terms/)
- [Privacy policy](https://dockflow.com/privacy-policy/)
- [GitHub](https://github.com/Dockflow)
- [Status](https://status.dockflow.com)

## API Evangelist rating

**Kin Score 45.5** — developing · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 83.9 |
| Contract quality | 67.8 |
| Contract governance | 22.0 |
| Operational transparency | 28.6 |
| Developer ergonomics | 35.7 |
| Access clarity | 21.3 |

**Agent readiness 23.9** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | derived (partial credit) |
| OpenAPI Examples | partial |
| Rate Limit Signal | — |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 31.4** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/dockflow-com/](https://apis.io/providers/dockflow-com/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Dockflow: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/dockflow-com/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
