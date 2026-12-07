# Official references and reuse instructions

Checked against Contest main cf5c3ae2 and public documentation on 2026-12-06. The links to main may evolve; for implementation inspect the pinned baseline and actual installed dependency types/lockfile. The source links below identify existing files, not new implementations.

## OpenBot (primary)

| Reference | Reuse | Do not copy / verify |
| --- | --- | --- |
| https://open.bot/ | Workspace capability overview | Marketing is not runtime/security proof |
| https://github.com/amoai-tech/contest/blob/cf5c3ae2dc0dea0a1158e6c0e9e2df1d7447e648/docs/configuration.md | Tenant package, auth, model and Intelligence config | Unique credentials and tenant ID; verify boot |
| https://github.com/amoai-tech/contest/tree/cf5c3ae2dc0dea0a1158e6c0e9e2df1d7447e648/examples/fintech | COPY + CLEAN tenant structure | No fintech bots, examples or secrets as contest truth |
| https://github.com/amoai-tech/contest/blob/cf5c3ae2dc0dea0a1158e6c0e9e2df1d7447e648/docs/coworkers.md | Configure roles and tool grants | Standing role grants no authorization |
| https://github.com/amoai-tech/contest/blob/cf5c3ae2dc0dea0a1158e6c0e9e2df1d7447e648/docs/approvals.md | Native approval UX and audit | Verify exact business revision separately |
| https://github.com/amoai-tech/contest/blob/cf5c3ae2dc0dea0a1158e6c0e9e2df1d7447e648/docs/routines.md | Native staff reminders/check-ins | Not a vote deadline or business scheduler source of truth |
| https://github.com/amoai-tech/contest/blob/cf5c3ae2dc0dea0a1158e6c0e9e2df1d7447e648/docs/architecture.md | Reference ownership and service boundaries | Review current code and deployment isolation |
| https://github.com/amoai-tech/contest/blob/cf5c3ae2dc0dea0a1158e6c0e9e2df1d7447e648/docs/agent-frameworks.md | External agent contracts | Prefer native Mastra API path; do not duplicate transport |
| https://github.com/amoai-tech/contest/blob/cf5c3ae2dc0dea0a1158e6c0e9e2df1d7447e648/agent-mastra/src/mastra/index.ts | ADAPT native harness and middleware | Shared service token is not actor identity; verify provider support |
| https://github.com/amoai-tech/contest/tree/cf5c3ae2dc0dea0a1158e6c0e9e2df1d7447e648/app/src/components/gallery | REUSE card/table/chart/form/decision components | Render validated scoped business data only |
| https://github.com/amoai-tech/contest/blob/cf5c3ae2dc0dea0a1158e6c0e9e2df1d7447e648/docs/app-guidelines.md | Native layout and colors | No arbitrary palette changes |
| https://github.com/amoai-tech/contest/blob/cf5c3ae2dc0dea0a1158e6c0e9e2df1d7447e648/docs/design-system.md | Tokens/primitives, light and dark | Verify both themes and accessibility |
| https://github.com/amoai-tech/contest/blob/cf5c3ae2dc0dea0a1158e6c0e9e2df1d7447e648/docs/api-and-migrations.md | Compatibility and migration rules | Preserve released APIs, no destructive migration |
| https://github.com/amoai-tech/contest/blob/cf5c3ae2dc0dea0a1158e6c0e9e2df1d7447e648/docs/deployment.md | Official prebuilt image and database mount | Verify signature, auth, health and actual storage |
| https://github.com/amoai-tech/contest/blob/cf5c3ae2dc0dea0a1158e6c0e9e2df1d7447e648/docs/upstream-upgrades.md | Native candidate workflow and provenance | Never auto-merge/deploy candidate |

## External official technology references

| Reference | Use and verification |
| --- | --- |
| https://open.bot/guides/mastra-agents-openbot | Native Mastra connection, confirm auth and tool guidance against pinned runtime |
| https://docs.copilotkit.ai/mastra | Chat, frontend tools, Generative UI, shared state and HITL; verify installed hook signatures |
| https://github.com/CopilotKit/CopilotKit | REFERENCE official examples; pin exact compatible example commit before copy |
| https://mastra.ai/docs | Agents, tools, workflows, server auth, memory and evals; use current installed API |
| https://github.com/mastra-ai/mastra | Official implementation patterns; pin exact version |
| https://docs.ag-ui.com/ | AG-UI contracts; keep native transport |
| https://a2ui.org/ | Declarative UI protocol reference; native renderer first |
| https://ai.google.dev/gemini-api/docs | Gemini capabilities and supported models; validate model/tool continuation |
| https://supabase.com/docs/guides/auth | Verified identity and sessions |
| https://supabase.com/docs/guides/database/postgres/row-level-security | RLS and negative role tests |
| https://supabase.com/docs/guides/database/functions | Transactional database operations and grants |
| https://supabase.com/docs/guides/local-development/database-migrations | Local migration workflow and history |
| https://supabase.com/docs/guides/functions | Edge Functions only for justified integrations |
| https://supabase.com/docs/guides/ai | pgvector after retrieval evaluation |
| https://cloudinary.com/documentation | Private media, signed uploads and webhook verification |
| https://docs.stripe.com/webhooks | Advanced signed events and idempotent payment reconciliation |
| https://docs.firecrawl.dev/ | Advanced sourced sponsor/venue research |
| https://developers.google.com/maps/documentation | Advanced venue map; verify pricing, data usage and terms |
| https://docs.railway.com/ | Deployment, network and storage |
| https://docs.renovatebot.com/ | Dependency updates and config validation |
| https://docs.github.com/en/actions | CI permissions and evidence |

Third-party contest projects may be evaluated for registration/gallery/judging UX, but are not approved dependencies. Verify license, maintenance and actual security before copying any code. Proprietary contest platforms are reference-only. Earlier iPix contest planning and MDE voting requirements inform the product rules; the new app must prove them independently.

Implementation readiness: for each task, map the exact pinned source symbol, destination, reuse classification, required modification, what not to copy, test commands and PASS/STOP evidence before coding. External examples listed here are research entry points, not all individually runtime-verified.
