# Deployment and easy upgrades

**Goal:** a reproducible Railway deployment that can accept upstream improvements without rewriting contest features or damaging business data.

## Current and proposed deployment

An empty Railway environment was inspected with staged OpenBot service/image/volume but no live service. Use it as a pilot only after environment classification and explicit deployment approval. Keep separate development and production credentials. Stay on Hobby for initial work; reassess costs, backups, limits and load before public events.

```mermaid
flowchart TD
  A[Verified upstream release] --> B[Thin ContestOS distribution]
  B --> C[GitHub checks and human review]
  C --> D[Railway development]
  D --> E[Authenticated rehearsal]
  E --> F[Approved production release]
  F --> G[OpenBot staff workspace]
  G --> H[Private Mastra service]
  G --> I[Authorized business API]
  J[Restricted public and participant portal] --> I
  H --> I
  I --> K[Independent Supabase]
  I --> L[Cloudinary]
  G --> M[OpenBot PostgreSQL]
```

First use official prebuilt container for native proof, then a thin custom image that includes the tenant package and a matching frontend build. Upstream server image does not magically contain our new pages. Verify configuration path and image layout; source and runtime must match or have explicit tested compatibility. Do not mount a newer app onto an older server by assumption.

Observed upstream v1.2.12 published image reference:
```text
ghcr.io/copilotkit/openbot@sha256:9946e965351b880feaf463dcfb60aba363e9be451062335a8d76c2333545a4d9
```
Release commit 91145953e00c36cc91876de6c168b05c11f79d33 is an ancestor of the imported main cf5c3ae2. Digest came from the published manifest; independent signature/provenance verification remains required. Use the release's public key and attestation policy as applicable; reject moving tags or unknown provenance.

## Railway setup checklist

| Service | Configuration / reason |
| --- | --- |
| OpenBot pilot | One replica; port 3001; official minimum 2 GB RAM, 1 vCPU; start with 2 vCPU and measure; 4 GB recommended for concurrent bots |
| Embedded PostgreSQL | EMBEDDED_POSTGRES=on, persistent volume at /var/lib/postgresql (parent, not data subdirectory), initial capacity from workload |
| Health | /health with sufficient startup timeout (proposed 900s); separately check /release and signed-in readiness |
| Authentication | Real OAuth, BETTER_AUTH_URL, BETTER_AUTH_SECRET, INITIAL_ADMIN_EMAILS; public HTTPS; OPENBOT_SINGLE_USER=false |
| Entitlement | INTELLIGENCE_API_URL, INTELLIGENCE_GATEWAY_WS_URL and CPK_INTELLIGENCE_API_KEY or supported licensed configuration; verify exact entitlement |
| Secrets | Unique KEY_ENCRYPTION_KEY, model provider credential and service keys; keep in 1Password/Railway, never commit |
| Mastra | Private network, no public agent endpoint; authenticated service and trusted actor propagation |
| Participant portal | Restricted UI/API, no unrestricted OpenBot browser/computer access |
| Backups | Test PostgreSQL restore with matching encryption keys; separate Supabase backups and media recovery |

A single OpenBot container shares a computer between Bots and is not a tenant security boundary. Do not expose public unrestricted workspace access; require separate isolated agent computers before offering them to mutually untrusted organizations. Embedded PostgreSQL with a Railway volume constrains replica scaling. For scaling, first migrate to a compatible external DB and prove state/recovery; do not assume replicas solve browser session isolation.

## Native upgrades

Existing files: .github/workflows/upstream-upgrade.yml, scripts/integrate-upstream.ts, release-policy.json, renovate.json and tests/upstream-upgrade-checks.test.ts. Follow [upstream upgrades](../upstream-upgrades.md), [release docs](../releasing.md) and [API/migrations](../api-and-migrations.md). Preserve all upstream examples; keep config/contest and contest modules isolated. No unnecessary changes to shared design tokens or core runtime.

```mermaid
flowchart LR
  A[Verify release tag and commit] --> B[Native upgrade workflow]
  B --> C[Isolated candidate and tests]
  C --> D{Checks pass}
  D -->|No| E[Retain conflict and fix deliberately]
  D -->|Yes| F[Review PR]
  F --> G[Dev deployment and regression]
  G --> H[Human release approval]
  H --> I[Verified production rollout]
```

Configure OPENBOT_UPSTREAM_UPGRADES, OPENBOT_UPSTREAM_REPOSITORY, OPENBOT_UPSTREAM_COMMIT, OPENBOT_DISTRIBUTION_ID and release channel after approval; remove bootstrap baseline variable once native integration records its successor. Inspect GitHub App permissions for workflow changes and keep write tokens separate from untrusted candidate execution. Adapt Renovate for the repo's access to upstream preset; group compatible CopilotKit/AI SDK and Mastra/AG-UI changes, including separate harness lockfile coverage. Disable automatic merging initially; keep major changes manual. No deployment on a moving tag.

Before any upgrade: backup and prove recovery, inspect compatibility policy, run focused regression and native CI, check authenticated journeys in development, compare exact artifact identity and runtime /release where available, then approve. Roll back only to a verified compatible database state or restore a matching backup with explicit approval. Never edit migration journals to hide failures. A successful GitHub merge, Railway SUCCESS and verified live app are distinct.

References: [official deployment](../deployment.md), [v1.2.12](https://github.com/CopilotKit/OpenBot/releases/tag/v1.2.12), [manifest](https://github.com/CopilotKit/OpenBot/releases/download/v1.2.12/container-images.json), [Railway healthchecks](https://docs.railway.com/deployments/healthchecks), [volumes](https://docs.railway.com/volumes), [Renovate](https://docs.renovatebot.com/).
