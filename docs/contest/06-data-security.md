# Supabase — business data, identity and security

**Decision proposed:** create a dedicated ContestOS Supabase project for business data, with isolated development and production databases. OpenBot's platform PostgreSQL remains separate and migrates itself. Cloudinary stores contestant media; Supabase stores the authorized references and consent. No reuse of iPix/MDE credentials or production tables.

## Identity first (blocking spike)

Staff sign in to native OpenBot using its supported OAuth. Public/participant pages use Supabase Auth. Before cross-surface writes, prove an explicit, server-owned mapping from a verified OpenBot issuer/subject to the same canonical business actor. A matching email alone, browser organization ID, thread ID, user metadata or shared service token is never sufficient. Choose one documented binding flow (verified account linking or compatible trusted identity integration), prove revocation and membership changes, then decide whether a seamless shared sign-in is supportable. Do not invent a JWT issuer or pass a broad service-role key to agents. Staff business requests without a proven mapping fail closed.

Business API validates current identity and membership and uses user-scoped RLS where supported. If an internal trusted role is needed, limit grants to narrowly reviewed functions with explicit actor checks; it must never become a generic bypass. No browser-supplied actor claim is accepted. Anonymous fan access is limited to intentionally published fields; voter authentication requires a real non-anonymous account.

## Logical schema (proposal, not migrations)

| Entity group | Candidate records | Key constraints / access |
| --- | --- | --- |
| Identity | profiles, organizations, memberships, actor bindings | Unique issuer/subject, role and membership checks |
| Competition | contests, rule_versions, rounds, rubric_versions, criteria | Tenant FK, legal status transitions, immutable approved rules |
| Application | applications, application_revisions, media_refs, consents, reviews | Owner + contest, one active application where rules require, private |
| Public entry | published_entries | Approved public allowlist only; no applicant contact data |
| Voting | ballots, vote_receipts, integrity_cases, ballot_decisions | Unique round/voter, immutable ballot, audited invalidation |
| Judging | judge_assignments, scorecards, scorecard_items | One submitted revision per assignment, valid range, rubric version |
| Results | result_snapshots, result_rows, publication_events | Freeze and version uniqueness, reproducibility and approval |
| Partnerships | partner_profiles, contest_partners, sponsor_packages, quotes, bookings | Own organization, authorized counterpart only |
| Operations | approval_requests, audit_events, notification_preferences, outbox | Exact revision, idempotency key and append-only audit |
| Advanced | payment_refs, campaign_metrics, searchable_documents | Provider event uniqueness; consented, scoped retrieval |

```mermaid
erDiagram
  ORGANIZATION ||--o{ CONTEST : owns
  ORGANIZATION ||--o{ MEMBERSHIP : grants
  PROFILE ||--o{ MEMBERSHIP : holds
  CONTEST ||--o{ ROUND : contains
  CONTEST ||--o{ APPLICATION : receives
  PROFILE ||--o{ APPLICATION : submits
  APPLICATION ||--o{ MEDIA_REF : attaches
  APPLICATION ||--o{ CONSENT : records
  APPLICATION ||--o| PUBLISHED_ENTRY : projects
  ROUND ||--o{ BALLOT : accepts
  PROFILE ||--o{ BALLOT : casts
  PUBLISHED_ENTRY ||--o{ BALLOT : receives
  ROUND ||--o{ JUDGE_ASSIGNMENT : assigns
  PROFILE ||--o{ JUDGE_ASSIGNMENT : judges
  PUBLISHED_ENTRY ||--o{ JUDGE_ASSIGNMENT : evaluated
  JUDGE_ASSIGNMENT ||--o{ SCORECARD : revises
  ROUND ||--o{ RESULT_SNAPSHOT : freezes
```

Design exact tables and indexes after the rules/actor gate. Use tenant-aware foreign keys where necessary to prevent cross-contest relationships, unique indexes for idempotency, indexed membership predicates and server time. Generate migrations with Supabase CLI; run locally, review generated types and maintain a reversible/forward recovery plan.

## RLS and grants matrix

| Role | Read | Write |
| --- | --- | --- |
| Anonymous | Published contest, entry and result projection | None |
| Authenticated fan | Public data, own receipt | Vote only through constrained transactional operation |
| Contestant | Own applications, private media, schedule and feedback | Own drafts and explicit submission/consent |
| Judge | Assigned entries, published rubric and own scores | Own assigned scorecards until lock |
| Organizer | Authorized organization/contest scope | Policy-governed review, rules, close and publish |
| Partner | Own records and authorized requests/reports | Own proposal or accepted relationship actions |
| Stakeholder | Authorized aggregate reports | No operational writes by default |
| Agent | Minimal actor-scoped projection | Drafts or exact approved action only |

Enable RLS on exposed tables; explicit grants, both USING and WITH CHECK for updates. Prefer SECURITY INVOKER; if a narrowly privileged function is necessary, review search_path, EXECUTE grants, explicit identity, locks and negative tests. Restrict private data through selected public columns/views with verified invoker behavior or a purpose-built projection. Do not expose a raw profile table. Use server-only keys, no broad browser credentials.

## Atomic operations and security

- Submit application: validate owner, current rule version, consent and exact media references; store submitted revision once. Review targets that revision only.
- Cast vote: authenticate, lock round, verify DB time and eligible entry, enforce unique voter/round and idempotency, write receipt in the same transaction. No direct ballot insert from a client outside the approved operation. Freeze uses the same round lock and accepted-ballot predicate.
- Submit score: check assignment and rubric version, enforce range/completeness, lock revision. Compute standings with deterministic rounding and approved ties; never via LLM.
- Publish: validate official snapshot, exact human approval and authorized role; commit result plus audit once. Invalidation/correction creates audited revision, never silently deletes ballots.
- Media: signed upload scoped to application, private access by authorization, signed webhook verification, dedupe and quarantine. Publish only approved transformations with consent; prevent original private URLs from leaking.
- Payments later: signed Stripe webhook, unique event and payment references, reconcile provider truth, no paid voting by default. Edge Functions only for a verified need such as signed webhooks, not duplicate CRUD or vote logic.
- Realtime: authorized scoped subscriptions only for status/public projection; database remains authoritative. pgvector later only for evaluated consented search; RLS and tenant filters before retrieval.

Test pgTAP or focused SQL integration tests against real roles and permissions, cross-org reads/writes, changed claims, anonymous access, simultaneous votes and close, score tampering, replay, media leaks and rollback. Independent security review before launch. Define retention, deletion, appeals and privacy notice with legal/product owner before collecting actual participant data.

Official references: [Auth](https://supabase.com/docs/guides/auth), [RLS](https://supabase.com/docs/guides/database/postgres/row-level-security), [migrations](https://supabase.com/docs/guides/local-development/database-migrations), [functions](https://supabase.com/docs/guides/database/functions), [Edge Functions](https://supabase.com/docs/guides/functions), [vectors](https://supabase.com/docs/guides/ai), [changelog](https://supabase.com/changelog.md).
