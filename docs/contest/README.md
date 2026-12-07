# ContestOS — product and implementation plan

**Status:** Proposed for review; documentation only. No feature, database, runtime or deployment is certified by this plan.

## Outcome

An independent AI-native platform for adult beauty pageants, fashion model searches and later creator contests. Organizers can run a fair competition from registration to published winners; contestants can apply and prepare; judges score privately; fans vote; sponsors, venues, vendors and stakeholders collaborate through scoped portals.

Example: a fictional Medellín Beauty & Fashion Awards with 100 adult entrants, five judges, three rounds and a free People's Choice award. All examples and numbers in these documents are illustrative.

## Decisions proposed

- Core first: native OpenBot staff workspace plus independent Supabase business data; a restricted, mobile-first public and participant experience.
- MVP: registration, private review, approved gallery, one free vote per authenticated account per round, private judging, official results; AI support and contest drafts only after these operations work manually.
- Advanced: sponsor/venue/vendor marketplace, coaching, analytics, notifications and optional monetization.
- Mastra is recommended for business-specific tools and workflows, not as a replacement for OpenBot's native chat, agents or approvals. Use the existing native Mastra integration and CopilotKit UI.
- No cross-project production dependency on iPix or MDE. No autonomous votes, judging, payouts, publication or disqualification.

## Read in order

| Document | Purpose |
| --- | --- |
| [01 — Core foundation](01-core.md) | Secure baseline and first vertical slice |
| [02 — MVP competition](02-mvp.md) | End-to-end competition and launch gates |
| [03 — Advanced features](03-advanced.md) | Marketplace, intelligence and revenue |
| [04 — Dashboards and journeys](04-experience.md) | Roles, screens, wireframes and chat |
| [05 — AI architecture](05-ai.md) | OpenBot, CopilotKit, Mastra and Gemini |
| [06 — Supabase and security](06-data-security.md) | Identity, logical schema, RLS and transactions |
| [07 — Deployments and upgrades](07-deployment-upgrades.md) | Railway, releases and rollback |
| [08 — Implementation and proof](08-implementation.md) | Sequencing, task mapping and test gates |
| [09 — References](09-references.md) | Official docs and exact source anchors |

## Current truth — 2026-12-06 (planning snapshot)

The reviewed main baseline is [cf5c3ae2](https://github.com/amoai-tech/contest/commit/cf5c3ae2dc0dea0a1158e6c0e9e2df1d7447e648). It is an imported OpenBot checkout, not a contest product. The repository contains the native app, API contract, Mastra harness, Fintech tenant example and upgrade workflow. No Contest-specific config or Supabase directory exists at that baseline. No contest-specific runtime or schema has been verified. The Railway project has an OpenBot image and persistent volume staged, but no live service in the inspected environment; OAuth, Intelligence entitlement, readiness and recovery are unverified. Existing contest requirements in the planning tracker are useful inputs, not proof of functionality in this repository.

The latest published upstream release observed during the deployment review was v1.2.12; it predates the imported main. Do not pair newer web code with an older API image without proving compatibility. See [deployment](07-deployment-upgrades.md).

## Scope boundaries

Core launch is web-first. Native mobile apps, Kubernetes, payment-linked votes, autonomous computer agents for external users, multi-agent swarms and bespoke infrastructure are out of scope. Paid votes are excluded from the initial model, not an assumed later feature. Approval of this plan does not authorize infrastructure changes or implementation.
