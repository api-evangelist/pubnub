# PubNub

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

PubNub is a realtime communication platform supporting pub/sub, presence, chat, App Context (object metadata), Functions (server-less compute on the edge), Push Notifications, and IoT messaging across 1B+ devices. The PubNub REST API runs at ps.pndsn.com; SDKs handle the underlying long-poll / WebSocket protocol. Authentication uses a publish/subscribe key pair per keyset.

**Areas:** Real-Time · WebSocket · Pub/Sub · IoT · Messaging · Chat · Presence · Functions

## PubNub on APIs.io

Everything profiled for PubNub is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/pubnub/](https://apis.io/providers/pubnub/)** — or go straight to one of the APIs or properties below.

### APIs (2)

- [PubNub REST API](https://apis.io/apis/pubnub/rest-api/) — Single REST surface for publish, subscribe (long-poll), presence, history, signal, and App Context. Pub/Sub key authentication. SDKs available for 50+…
- [PubNub Functions](https://apis.io/apis/pubnub/functions-api/) — Edge serverless functions executed on PubNub's network in response to messages, presence events, or HTTP triggers.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [PubNub Realtime Streaming API](https://apis.io/asyncapis/pubnub/pubnub-asyncapi/)

#### Event channels (6)

Individual events and webhooks the provider emits.

- [app-context-events](https://apis.io/channels/pubnub/app-context-events/)
- [file](https://apis.io/channels/pubnub/file/)
- [message](https://apis.io/channels/pubnub/message/)
- [message-action](https://apis.io/channels/pubnub/message-action/)
- [presence](https://apis.io/channels/pubnub/presence/)
- [signal](https://apis.io/channels/pubnub/signal/)

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [pubnub](https://apis.io/servers/pubnub/pubnub/)

#### Agent skills (22)

Agent skills built on the API.

- [pubnub-app-context](https://apis.io/agent-skills/pubnub/pubnub-app-context/)
- [pubnub-app-developer](https://apis.io/agent-skills/pubnub/pubnub-app-developer/)
- [pubnub-chat](https://apis.io/agent-skills/pubnub/pubnub-chat/)
- [pubnub-choose-docs-path](https://apis.io/agent-skills/pubnub/pubnub-choose-docs-path/)
- [pubnub-events-and-actions](https://apis.io/agent-skills/pubnub/pubnub-events-and-actions/)
- [pubnub-functions](https://apis.io/agent-skills/pubnub/pubnub-functions/)
- [pubnub-history](https://apis.io/agent-skills/pubnub/pubnub-history/)
- [pubnub-illuminate](https://apis.io/agent-skills/pubnub/pubnub-illuminate/)
- [pubnub-keyset-management](https://apis.io/agent-skills/pubnub/pubnub-keyset-management/)
- [pubnub-live-auctions](https://apis.io/agent-skills/pubnub/pubnub-live-auctions/)
- [pubnub-live-betting-casino](https://apis.io/agent-skills/pubnub/pubnub-live-betting-casino/)
- [pubnub-live-sport-updates](https://apis.io/agent-skills/pubnub/pubnub-live-sport-updates/)
- [pubnub-live-stock-quote-updates](https://apis.io/agent-skills/pubnub/pubnub-live-stock-quote-updates/)
- [pubnub-live-voting](https://apis.io/agent-skills/pubnub/pubnub-live-voting/)
- [pubnub-multiplayer-gaming](https://apis.io/agent-skills/pubnub/pubnub-multiplayer-gaming/)
- [pubnub-observability](https://apis.io/agent-skills/pubnub/pubnub-observability/)
- [pubnub-order-delivery-driver](https://apis.io/agent-skills/pubnub/pubnub-order-delivery-driver/)
- [pubnub-presence](https://apis.io/agent-skills/pubnub/pubnub-presence/)
- [pubnub-reliability](https://apis.io/agent-skills/pubnub/pubnub-reliability/)
- [pubnub-scale](https://apis.io/agent-skills/pubnub/pubnub-scale/)
- [pubnub-security](https://apis.io/agent-skills/pubnub/pubnub-security/)
- [pubnub-telemedicine](https://apis.io/agent-skills/pubnub/pubnub-telemedicine/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [PubNub — asyncapi rules](https://apis.io/rules/pubnub/pubnub-asyncapi-spectral-rules/)

#### Security (1)

Authentication, trust centre, and vulnerability disclosure.

- [Pubnub Domain Security](https://apis.io/security/pubnub/pubnub-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Pubnub Plans Pricing](https://apis.io/plans/pubnub/pubnub-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Pubnub Rate Limits](https://apis.io/rate-limits/pubnub/pubnub-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Pubnub Finops](https://apis.io/finops/pubnub/pubnub-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.pubnub.com/)
- [Documentation](https://www.pubnub.com/docs)
- [Pricing](https://www.pubnub.com/pricing/)
- [Blog](https://www.pubnub.com/blog)
- [Status](https://status.pubnub.com/)

## API Evangelist rating

**Kin Score 31.1** — thin · rubric 0.25.0 · scored 2026-10-23

| Facet | Score |
|---|---|
| Discoverability | 68.3 |
| Contract quality | 40.6 |
| Contract governance | 13.6 |
| Operational transparency | 28.9 |
| Developer ergonomics | 27.9 |
| Access clarity | 18.4 |

**Agent readiness 45.2** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | — |
| Reversibility Documented | — |
| MCP Server | verified |
| Auth Clarity | served (partial credit) |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | — |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | derived (partial credit) |
| Agent Skills | unknown |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | na |

**Regulatory alignment 11.8** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/pubnub/](https://apis.io/providers/pubnub/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for PubNub: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/pubnub/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
