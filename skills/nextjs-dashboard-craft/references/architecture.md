# Architecture and project planning

## Default stack and structure

For a new dashboard, start with Next.js App Router, TypeScript, Tailwind CSS, and shadcn/ui. Keep existing compatible choices. Inspect versions before choosing APIs, caching behavior, or installation commands.

Use feature-based organization when it improves ownership. Add directories only for real code:

```text
src/
  app/
    (auth)/
    (dashboard)/
      layout.tsx
      page.tsx
    api/                     # Only for needed HTTP interfaces
  features/
    analytics/
      components/
      server/
      hooks/
      schemas/
      types.ts
  components/
    ui/                      # shadcn primitives
    layout/
    charts/
    motion/                  # Only genuinely shared motion patterns
  lib/
    server/
    client/
    shared/
  styles/
  tests/
```

Keep route composition thin. Shared UI must not depend on feature implementations. Avoid circular feature imports; extract shared domain contracts only when needed. Colocate tests if the repository does so. Do not create empty layers or generic repositories for every operation.

## Rendering and data flow

Prefer server data access -> validated domain result -> server-rendered view -> interactive client islands. Pass minimal serializable data across the boundary. Browser code must not import secrets/database modules; use supported server-only guards.

Choose explicit caching policies appropriate to installed Next.js behavior and data sensitivity. Never share private data through an unscoped cache. Invalidate affected data after mutations. Provide route loading/error boundaries and reserve streamed-content space to reduce layout shifts.

## State ownership

| State | Preferred ownership |
| --- | --- |
| Shareable search, filters, sorting, pagination | URL search parameters |
| Open panels, temporary selection | Local component state |
| Initial server data | Server rendering/framework data flow |
| Repeated client fetching, optimistic updates | Existing query cache; TanStack Query when justified |
| Form values and validation | Existing conventions; form/schema libraries when justified |
| Cross-feature client state | Small scoped store only when needed |
| Scroll progress | Motion value/animation engine, not per-frame React state |

## Database and API design

Derive entities from actual workflows. Document ownership, relationships, tenant keys where applicable, constraints, validation, retention, and migrations. Choose indexes from query patterns. Bound list queries with pagination and validate sort/filter inputs. Avoid a database for a static prototype.

For each needed endpoint or Server Action, specify input/output examples, authentication, authorization, validation, failures, and mutation/cache behavior. Do not build both REST and Server Actions for one feature without a reason. Describe stable error shapes and pagination; distinguish unauthenticated, forbidden, invalid, missing, and conflicting operations.

Authentication flow: establish session -> verify it on the server -> resolve membership -> authorize resource/action -> return permitted data. Client-side hiding is not authorization. Recheck access inside mutations and data access paths.

## Scalability and delivery

Identify concurrency, dataset size, update rate, and hosting limits before proposing queues or distributed services. First fix unbounded queries, N+1 fetches, unnecessary bundles, and excessive DOM size.

Prioritize approved requirements/design -> shell and tokens -> primary feature vertical slice -> remaining workflows -> motion polish -> verification -> deployment. Estimate milestones from scope rather than fixed sprint durations.

Document environment setup, secrets, migrations, CI build/type/lint/test checks, monitoring, rollback, and backup/restore where persistence exists. Follow verified hosting requirements.

Official reference: https://nextjs.org/docs/app/getting-started/project-structure
