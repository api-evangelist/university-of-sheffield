# University of Sheffield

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

The University of Sheffield is a public research university in Sheffield, United Kingdom, and a member of the Russell Group. Its programmable footprint is small, decentralised and mostly indirect, and this profile says so rather than padding it. There is no central developer portal, no API gateway, no self-service key issuance and no documented course, timetable or student-information API. What the institution genuinely operates is one first-party research API — the Sheffield Solar API at api.solar.sheffield.ac.uk, which publishes its own OpenAPI 3.1 document and serves keyless PV_Live estimates of GB solar generation — and its own Shibboleth SAML identity provider at idp.shef.ac.uk, the authentication surface through which every bought platform is reached. Everything else that looks like a Sheffield API is a vendor's contract running under Sheffield's name: ORDA is figshare, White Rose Research Online and White Rose eTheses Online are EPrints instances shared with Leeds and York, and library discovery is Ex Libris Primo. Those are recorded here as tenant relationships, which they are, and not as Sheffield engineering, which they are not.

**Areas:** University · Higher Education · Education · United Kingdom · Russell Group · Research Data · Open Access · OAI-PMH · Identity Federation · Solar Energy · Energy Data · Research Computing

## University of Sheffield on APIs.io

Everything profiled for University of Sheffield is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/university-of-sheffield/](https://apis.io/providers/university-of-sheffield/)** — or go straight to one of the APIs or properties below.

### APIs (14)

- [University of Sheffield Shibboleth Identity Provider](https://apis.io/apis/university-of-sheffield/shibboleth-idp/) — The institution's own SAML 2.0 identity provider, entityID https://idp.shef.ac.uk/shibboleth, serving live Shibboleth metadata from Sheffield's own domain.…
- [ORDA — Online Research Data (figshare tenant)](https://apis.io/apis/university-of-sheffield/orda/) — ORDA is the University of Sheffield's research data repository at orda.shef.ac.uk. The records, the DOIs and the curation are Sheffield's; the platform and…
- [White Rose Research Online OAI-PMH](https://apis.io/apis/university-of-sheffield/wrro-oai/) — White Rose Research Online is the shared open-access outputs repository of the Universities of Leeds, Sheffield and York, running on EPrints and…
- [White Rose eTheses Online OAI-PMH](https://apis.io/apis/university-of-sheffield/wreo-oai/) — White Rose eTheses Online is the shared electronic theses repository of the same three universities, running on EPrints. Its OAI-PMH 2.0 interface…
- [University of Sheffield Admin API](https://apis.io/apis/university-of-sheffield/university-of-sheffield-admin-api/) — The admin API from University of Sheffield — 7 operation(s) for admin.
- [University of Sheffield API Auth API](https://apis.io/apis/university-of-sheffield/university-of-sheffield-api-auth-api/) — The api-auth API from University of Sheffield — 3 operation(s) for api-auth.
- [University of Sheffield Auth API](https://apis.io/apis/university-of-sheffield/university-of-sheffield-auth-api/) — The auth API from University of Sheffield — 6 operation(s) for auth.
- [University of Sheffield Health API](https://apis.io/apis/university-of-sheffield/university-of-sheffield-health-api/) — The health API from University of Sheffield — 2 operation(s) for health.
- [University of Sheffield Metrics API](https://apis.io/apis/university-of-sheffield/university-of-sheffield-metrics-api/) — The metrics API from University of Sheffield — 1 operation(s) for metrics.
- [University of Sheffield Pvforecast API](https://apis.io/apis/university-of-sheffield/university-of-sheffield-pvforecast-api/) — PV_Forecast API endpoints.
- [University of Sheffield Pvlive API](https://apis.io/apis/university-of-sheffield/university-of-sheffield-pvlive-api/) — PV_Live API endpoints.
- [University of Sheffield Pvlive Eu API](https://apis.io/apis/university-of-sheffield/university-of-sheffield-pvlive-eu-api/) — PV_Live EU API endpoints.
- [University of Sheffield User API](https://apis.io/apis/university-of-sheffield/university-of-sheffield-user-api/) — The User API from University of Sheffield — 7 operation(s) for user.
- [University of Sheffield Users API](https://apis.io/apis/university-of-sheffield/university-of-sheffield-users-api/) — The users API from University of Sheffield — 2 operation(s) for users.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [University of Sheffield Agentic Access](https://apis.io/agentic-access/university-of-sheffield/university-of-sheffield-agentic-access/)

#### JSON Schema (2)

The data models the API reads and writes.

- [PVLiveGenerationRow](https://apis.io/schemas/university-of-sheffield/university-of-sheffield-pvlive-generation-row/)
- [SheffieldSolarTabularResponse](https://apis.io/schemas/university-of-sheffield/university-of-sheffield-pvlive-response/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [University Of Sheffield Context](https://apis.io/jsonld/university-of-sheffield/university-of-sheffield-context/)

#### Vocabulary (1)

The provider's domain terms, defined.

- [University of Sheffield Research Data API Vocabulary](https://apis.io/vocabularies/university-of-sheffield/university-of-sheffield-vocabulary/)

#### Examples (4)

Example requests and responses.

- [University of Sheffield Pvforecast Auth Required Example](https://apis.io/examples/university-of-sheffield/university-of-sheffield-pvforecast-auth-required-example/)
- [University of Sheffield Pvlive Gsp Example](https://apis.io/examples/university-of-sheffield/university-of-sheffield-pvlive-gsp-example/)
- [University of Sheffield Pvlive Peakgeneration Example](https://apis.io/examples/university-of-sheffield/university-of-sheffield-pvlive-peakgeneration-example/)
- [University of Sheffield Pvlive Pes List Example](https://apis.io/examples/university-of-sheffield/university-of-sheffield-pvlive-pes-list-example/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [University of Sheffield API Rules](https://apis.io/rules/university-of-sheffield/university-of-sheffield-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [University of Sheffield Authentication](https://apis.io/security/university-of-sheffield/university-of-sheffield-authentication/)
- [University of Sheffield Domain Security](https://apis.io/security/university-of-sheffield/university-of-sheffield-domain-security/)

#### OAuth scopes (1)

The permissions the API asks for.

- [University of Sheffield Scopes](https://apis.io/scopes/university-of-sheffield/university-of-sheffield-scopes/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [University of Sheffield Plans Pricing](https://apis.io/plans/university-of-sheffield/university-of-sheffield-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [University of Sheffield Rate Limits](https://apis.io/rate-limits/university-of-sheffield/university-of-sheffield-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [University of Sheffield Finops](https://apis.io/finops/university-of-sheffield/university-of-sheffield-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.sheffield.ac.uk/)
- [Documentation](https://www.solar.sheffield.ac.uk/api/)
- [Getting started](https://docs.hpc.shef.ac.uk/en/latest/quickstart/index.html)
- [API reference](https://api.solar.sheffield.ac.uk/redoc)
- [Support](https://api.solar.sheffield.ac.uk/pvlive/contact)
- [Blog](https://sheffield.ac.uk/news)
- [Terms of service](https://www.sheffield.ac.uk/terms-and-conditions)
- [Privacy policy](https://www.sheffield.ac.uk/privacy)
- [GitHub](https://github.com/SheffieldUni)
- [Status](https://api.solar.sheffield.ac.uk/pvlive/uptime)

## API Evangelist rating

**Kin Score 40.0** — developing · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 66.1 |
| Contract quality | 56.7 |
| Contract governance | 11.4 |
| Operational transparency | 9.5 |
| Developer ergonomics | 45.2 |
| Access clarity | 34.0 |

**Agent readiness 24.4** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | — |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | partial |
| Rate Limit Signal | derived (partial credit) |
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
| Pagination Ratio | na |
| Operation Distinctiveness | mostly (partial credit) |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 28.4** — Education & Research

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/university-of-sheffield/](https://apis.io/providers/university-of-sheffield/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for University of Sheffield: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/university-of-sheffield/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
