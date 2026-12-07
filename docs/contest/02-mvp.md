# MVP — run a complete fair competition

**Goal:** one real competition runs from published registration through an independently verified winner announcement. Build deterministic rules first; then add AI conveniences that use exactly the same APIs.

## Features and acceptance criteria

| Feature | Real-world example | Required evidence |
| --- | --- | --- |
| Public contest landing page | Fans see rules, dates, sponsors and approved entries | Anonymous access to allowlisted public data only |
| Public gallery and entry detail | Share a contestant profile | No private phone, ID documents or unpublished photo |
| Voting | Signed-in fan chooses one eligible entry in Round 1 | Concurrent duplicate attempts yield one accepted ballot and stable receipt |
| Abuse review | Staff investigate unusually rapid account activity | Signals have reason and source; no automatic disqualification |
| Rounds | Preliminary, semifinal, final | Enforced server-time windows and state transitions |
| Judge assignment and rubric | Five judges score interview, talent, presentation | Each judge sees assigned entries and own draft only; rubric version fixed |
| Results preview and freeze | Officials review top five | Deterministic weighted result, reproducible ballot predicate, tie-break rule |
| Published winners | Public sees approved official result | Locked snapshot, explicit approval, audit and timestamp |
| Contestant updates | Maria sees her application status and schedule | Consent-respecting inbox; no duplicate message |
| Sponsor basics | Display official sponsor logos and prize commitments | Organizer approval and public projection |
| AI contest builder | Chat creates editable draft, not a live contest | Approve exact revision; no write on reject |
| AI read-only support | Ask when voting opens or how many eligible entries exist | Verified authorized queries and source/as-of time |
| Organizer insights | Show missing reviews and judge scores | Real counts and links, no invented figures |

Professional judging is in MVP by proposal (the earlier model-search roadmap deferred it); product owner must approve rules and weight choices. Keep professional award and People's Choice separate by default. Only a pre-published rule may combine results.

## Voting and close/freeze

```mermaid
sequenceDiagram
  participant F as Fan portal
  participant S as Contest API
  participant D as Supabase
  participant O as Organizer
  F->>S: Cast free vote with idempotency key
  S->>D: Verify identity, lock round, validate eligibility
  alt Valid and no previous ballot
    D-->>S: Commit ballot and receipt
    S-->>F: Confirm receipt
  else Duplicate or closed
    D-->>S: Existing receipt or explicit refusal
    S-->>F: Safe result
  end
  O->>S: Close round and review integrity
  S->>D: Lock round and freeze verified snapshot
  O->>S: Approve exact official result
  S->>D: Publish approved snapshot once
```

Database time and lock ordering decide whether a concurrent vote arrives before close. Use immutable ballots, a unique (round, voter) constraint, and a separately audited invalidation decision if rules allow. Retrying the same request returns the same receipt; a different entry on the same key is rejected. No AI tool may write ballots or scores.

## Professional judging

```mermaid
flowchart LR
  A[Published rubric] --> B[Assign judges]
  B --> C[Private scorecard draft]
  C --> D[Validate complete rubric and ranges]
  D --> E[Human submits scorecard]
  E --> G[Freeze eligible scores]
  G --> H[Calculate rankings deterministically]
  H --> I[Review ties and exceptions]
  I --> J[Approve official snapshot]
```

Example proposed rubric: interview 40%, talent 30%, presentation 30%. Establish ranges, rounding, missing judges, ties, conflicts of interest and withdrawal rules before opening. Editing after submission requires authorized reopening, a new revision and an audit event. No automated appearance scoring.

## Release slices

- M1: approved public gallery plus voting receipt, integrity and close transaction. Depends on Core C6.
- M2: judge assignment, scorecards, deterministic calculations, freeze and publication. Depends on approved rules and M1 round contract; judge UI can proceed in parallel with vote UI.
- M3: factual chat, native UI cards, editable draft/approval, organizer queue suggestions. Depends on manual API contracts and AI identity proof.
- M4: independent security review and real end-to-end rehearsal; exercise retry, concurrency, withdrawal, privacy, accessibility and recovery before public launch.

Done when a rehearsal using synthetic data and separate real test accounts passes the criteria above, followed by an approved live release with a reproducible result, healthy services and no unresolved critical findings. Paid voting, autonomous outreach and automated score decisions are excluded.
