# Dashboards, user journeys and CopilotKit experience

**Goal:** one consistent product experience with role-appropriate information and actions. Use native OpenBot for trusted staff, and restricted business pages for everyone else. Route names below are proposed product routes, not existing routes.

## Dashboard catalog

| Role / proposed page | Content and data | Actions / chat example |
| --- | --- | --- |
| Organizer / organizer | Contests, pending reviews, round deadlines, integrity flags, sponsor commitments | Create/edit draft; "What needs my attention today?" |
| Contestant / my-application | Own status, portfolio, consent, deadlines, next step | Resume upload; "Help me prepare for my interview" |
| Judge / judging | Assigned entries, rubric, own draft and deadline | Save/submit; "Show my incomplete scorecards" |
| Fan / contests | Public rules, approved gallery, results, own receipt | Filter, vote manually; "When does Round 2 start?" |
| Sponsor / sponsor | Own contract, campaign assets, verified aggregate KPIs | Review deliverables; "Summarize our campaign performance" |
| Venue / venue | Own spaces, capacity, availability requests and confirmed bookings | Reply to request; "Draft a proposal for 500 guests" |
| Vendor / vendor | Own listings, quotes and assignments | Draft quotation; "What assignments are due next?" |
| Agency / talent | Opted-in profiles, verified skills and search filters | Request contact through consented flow |
| Stakeholder / reports | Authorized finance, registrations, sponsor and operations reports | Compare time periods and export permitted data |

Core: organizer and contestant. MVP: judge, fan, minimal sponsor details and reports. Advanced: dedicated sponsor, venue, vendor, agency and stakeholder portals. No private contact or judging data in public cards or broad AI context.

## Wireframes (concepts, not production screens)

```text
ORGANIZER DESKTOP
+-----------+--------------------------------+-----------------------+
| Navigation| Contest overview                | Ask ContestOS         |
| Contests  | Pending reviews | Round status  | What needs attention? |
| Entries   | Judge completion | Audit flags  | 3 missing scores      |
| Judges    | Filter / searchable table       | [Open scorecards]     |
| Results   | Selected entry + review action  | [Review draft]        |
+-----------+--------------------------------+-----------------------+

CONTESTANT MOBILE
+----------------------------------+
| My application       Step 2 of 4 |
| Status: Draft / saved at time    |
| [Personal details]               |
| [Private photo upload]           |
| [Consent and preview]            |
| [Save and resume] [Continue]     |
| Ask for help (restricted chat)   |
+----------------------------------+

JUDGE
+----------------------------------+
| Assigned contestant | Rubric     |
| Portfolio preview   | Interview  |
| Own saved draft     | Talent     |
|                     | Presentation|
| [Save draft]        [Submit]     |
+----------------------------------+
```

Use [app guidelines](../app-guidelines.md), [design system](../design-system.md), and the openbot-screen-layout, openbot-copy and openbot-data-access skills. Reuse PageShell, PageSection, PageRows, Item and native shadcn/Base UI primitives for staff pages. Use design tokens in light/dark, keyboard/focus, responsive layouts, accessible tables and readable status. Test actual phone size, not just desktop screenshot.

## Wizards and chat

Contest builder: details → eligibility and consent → dates/rounds → rubric → prizes/sponsor → review and approval. Application: identity/contact → eligibility → portfolio → consent → submit. Judge: assigned entry → score criteria → validate → final submit. Keep draft progress durable and resumable.

```mermaid
flowchart LR
  A[Dashboard or chat] --> B[Same authorized query or draft service]
  B --> C[Render form or table]
  C --> D[User edits]
  D --> E{Explicit approval required}
  E -->|Yes| F[Review exact revision]
  E -->|No| G[Validate allowed action]
  F --> G
  G --> H[Commit once and refresh]
```

Chat can navigate to authorized screens, set filters, prepare fields, show current facts and suggest next actions. Manual forms remain complete without an LLM. A frontend action may change a filter or route but cannot authorize a server write. A suggestion must identify the source and action; never auto-send it. Chat must use the same cache keys and canonical IDs as the page, not maintain a second data store.

## Native component reuse map

| Capability | Existing source at reviewed baseline | Use |
| --- | --- | --- |
| Gallery cards | app/src/components/gallery/cards.tsx | Approved entry or sponsor card |
| Chart | app/src/components/gallery/charts.tsx | Verified aggregates |
| Table | app/src/components/gallery/table.tsx | Reviews or judge completion |
| Form and decisions | app/src/components/gallery/form.tsx, decisions.tsx | Editable draft and explicit decision |
| Component registry | app/src/lib/copilot/gallery-registry.ts | Register/resolve supported component only if needed |
| Generative UI / A2UI | app/src/lib/copilot/generative-ui.ts, a2ui.ts | Native declarative renderer; sanitize and allowlist |
| Approval interface | app/src/components/approvals/inline-approval.tsx | Native review presentation; business validation still required |
| Data access | app/src/lib/client.ts and generated API pattern | Authorized queries, mutations and cache isolation |

Core uses existing primitives and static pages. Advanced UI can add interactive components, shared selection, maps and streaming where useful; do not add a second CopilotKit provider to the same OpenBot surface. A separate participant portal may use a supported CopilotKit integration only after a focused proof of identity and component compatibility.

Every page specifies loading/empty/error/forbidden states, stale-data indication, accessible focus after navigation, refresh/resume and retry. Only authorized aggregate data can stream to a chart. Never render raw model-generated HTML or scripts.
