# Implementation sequence, tracker mapping and release proof

This is planning only. No tasks were created or moved. Reconcile the existing contest tracker before opening new implementation work. Each item below is a proposed delivery slice, not a claim of completed code.

## Ordered plan

| Slice / priority | Outcome | Dependencies / reference | Verification and stop condition |
| --- | --- | --- | --- |
| F1 P0 | Native OpenBot dev baseline | 07, docs/deployment.md | Verified signed image, OAuth, chat, persistence; stop on missing entitlement/auth |
| F2 P0 | Tenant configuration and upgrade guard | F1, examples/fintech/, upgrade workflow | Config builds against matching release; no upstream drift; stop on incompatibility |
| F3 P0 | Approved policy and trusted actor mapping | 01, 06; parallel F1 | Two roles and two orgs, verified binding/revocation; stop if identity cannot be proven |
| F4 P0 | Independent Supabase schema and first transaction | F3, 06 | Local migrations, RLS, grants, rollback proof; stop on cross-tenant access |
| F5 P0 | Create/apply/review | F2/F4, 01 and 04 | Authenticated phone and organizer journeys, private media; stop on consent or leakage |
| M1 P0 | Public gallery, vote, integrity and close | F5, 02 | Approved data only, concurrency and duplicate receipt, no vote after close |
| M2 P0 | Judge, results and official publish | F4/F5 and M1 round contract, 02 | Assignment isolation, deterministic ties, exact snapshot approval |
| M3 P1 | Native read-only AI and GenUI | F1/F3, manual API from F5/M1 | Accurate answers, actor scope, guidance/continuation, refresh; stop on invented facts |
| M4 P1 | Editable AI builder and organizer suggestions | M3 and F5 | Approve/reject exact revision, retry once, no unauthorized action |
| M5 P0 | Independent audit, rehearsal and launch gate | M1/M2; M3/M4 only if shipped | End-to-end evidence, load/recovery, no critical findings |
| A1 P1 | Sponsor, venue, vendor and stakeholder features | MVP, approved commercial terms | Scoped reports/quotes, real consent, no fake data |
| A2 P1/P2 | Coaching, notifications and research | MVP and permission contracts | Useful AI evaluations, opt-in/STOP, source grounding and delivery dedupe |
| A3 P2 | Payment, discovery and scaling | Evidence of demand plus security/legal review | Signed webhook, reconciled money, scoped search, load/restore evidence |

Reference numbers refer to the other documents in this folder. Existing touch points: app/src/routes/, app/src/components/gallery/, app/src/lib/copilot/, api/openapi/ and agent-mastra/src/mastra/index.ts. Proposed additions: config/contest/, isolated contest feature modules, supabase/ migrations and tests/contest/. Exact new paths, route names and function signatures become ready only after the implementation owner maps the existing extension contracts and confirms current main.

## Existing requirement mapping (checked tracker titles)

| Existing issue | Plan slice |
| --- | --- |
| IPI-1401 | Competition epic, adapt to standalone |
| IPI-1402 | F3 fair rules and privacy |
| IPI-1403, IPI-1404, IPI-1405 | F5 creation, application and review |
| IPI-1406, IPI-1407, IPI-1408 | M1 gallery, one vote, abuse review |
| IPI-1409, IPI-1414 | M2 freeze, results and private judging |
| IPI-1410, IPI-1417 | M5 launch and independent security |
| IPI-1415, IPI-1416 | Notifications and sponsors; basic scope in MVP, growth A1/A2 |
| IPI-1394 | AI epic |
| IPI-1395, IPI-1396 | M3 verified facts and GenUI |
| IPI-1397, IPI-1398 | M4 drafts and operations |
| IPI-1399 | A2 sponsor research |
| IPI-1400 | AI release gate in M3/M4/M5 |

Tracker requirements were written for the earlier product; do not copy old paths, dependencies or production evidence. Propose an independent ContestOS project and adapt existing issues rather than duplicate them, preserving history. Do not move or edit issues without approval. F1-F4 are standalone foundation gaps.

## Evidence matrix

| Criterion | Cheapest reliable proof | Required live proof before launch |
| --- | --- | --- |
| Actor/tenant isolation | RLS and API negative tests, two real identities | Authenticated A/B browser journeys |
| Media/privacy | Signer/webhook tests and public projection checks | Upload, refresh, inspect network and forbidden URLs |
| Vote integrity | Transaction concurrency, race with close, duplicate/replay | Separate accounts, durable receipts and aggregate read-back |
| Judging and results | Deterministic fixtures and independent calculation | Real judge login and exact frozen/published result |
| AI truth and authorization | Tool contract/eval, malicious context and continuation cases | Stream, interrupt/approve/reject, refresh, no duplicate write |
| UX | Component checks, keyboard and responsive tests | Chrome and supported Safari/WebKit, light/dark screenshots |
| Deployment and upgrades | Native scripts, dependency lock, image identity | Railway terminal success, /health, /release where supported, logs |
| Recovery and capacity | Restore into isolated database, load profile | Rehearsal with approved synthetic dataset and recovery run |

Run static checks → focused tests → integration/RLS → types/lint → build → authenticated browser → live verification. Use native Bun scripts (format:check, lint, typecheck, build, test:ci) as applicable; inspect CI job scope and harness-specific commands instead of inventing flags. Mocks are not live proof. Do not weaken tests to pass CI. Use PASS, FAIL, BLOCKED, NOT VERIFIED or NOT APPLICABLE with evidence links.

## Definition of done

An organizer and contestant complete the core journey, two organizations remain isolated, voting and judging are reproducible under concurrent requests, results are frozen and human-approved, and release identity, health, recovery and authenticated journeys are demonstrated. For each shipped AI action, verify scope, exact approval, idempotency and read-back. Document unresolved non-critical risks and sign off independently. Do not declare launch-ready while any P0 is unverified.

**First implementation action after plan approval:** close deployment/authentication prerequisites and prove native OpenBot in development, in parallel with policy and identity design. Keep this plan updated as exact implementation paths and proof emerge.
