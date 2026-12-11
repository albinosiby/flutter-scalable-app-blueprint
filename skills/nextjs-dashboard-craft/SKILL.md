---
name: nextjs-dashboard-craft
description: Design, build, and improve Next.js dashboards with shadcn/ui, feature-based architecture, available MCP tools, deliberate visual design, and performance-focused animations. Use for admin panels, SaaS dashboards, analytics interfaces, or dashboard scroll-lag fixes; not for unrelated websites or backend-only tasks.
---

# Next.js Dashboard Craft

Build useful, visually coherent dashboards with purposeful motion. Preserve the user's product scope, existing stack, repository conventions, and approvals. This is a reusable workflow, not a fixed application template.

## Inspect and plan

Read applicable repository instructions and inspect routes, package manifests, lockfiles, component registries, styling tokens, authentication, and data access before choosing dependencies. Check official documentation against installed versions; do not hardcode a moving latest release.

For new applications or substantial redesigns, establish users, primary tasks, data volume, screen list, responsive behavior, accessibility, authentication, tenancy, and deployment needs. Separate confirmed requirements from assumptions. Propose a visual direction and architecture before implementation. When repository or user instructions require design approval, present a concrete design and wait; honor approval already given. Routine fixes within approved scope do not need repeated approval.

Cover product analysis, system architecture, database design, API design, frontend design, development plan, security, testing, DevOps, and documentation at a depth appropriate to the project. Mark database/API sections as not applicable for static prototypes rather than inventing infrastructure. Include competitor comparisons only when relevant and supported by research. Estimate milestones from actual scope and uncertainty.

## Read the relevant references

- [Architecture](references/architecture.md): structure, data flow, state boundaries, backend design, and delivery planning.
- [Design and library selection](references/design-and-library-selection.md): visual direction and component selection.
- [Animation performance](references/animation-performance.md): read before adding scroll motion, complex effects, or investigating lag.
- [MCP and companion skills](references/mcp-and-companion-skills.md): tool/registry discovery and Taste/transition guidance.
- [Verification](references/verification.md): read before delivering implemented changes.

## Build and deliver

Prefer Server Components for suitable rendering/data work and small Client Components for interaction. Use shadcn/ui as the default primitive layer for new projects. Keep coherent tokens across imported components. Use CSS for simple transitions and Motion for React choreography; GSAP or Anime.js are justified alternatives for specialized work. Include the requested sources as options, not mandatory runtime dependencies.

Implement complete loading, empty, error, success, and permission states appropriate to the feature. Keep essential controls responsive and content available with motion disabled. Validate authorization on the server and keep secrets out of client bundles.

Review actual browser behavior and production-build performance when available. Report changes, checks, measurements and their conditions, and unverified limits. Do not claim production readiness, smooth scrolling, accessibility compliance, or performance improvements from source inspection alone.
