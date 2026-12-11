---
name: flutter-scalable-app-blueprint
description: Design and build Flutter apps using flutter_screenutil, Cubit-first state management, GoRouter, repository isolation, Dio caching, and the user's scalable feature-first folder structure. Use for Flutter projects adopting this blueprint or when the user requests these conventions.
---

# Flutter Scalable App Blueprint

Apply the user's Flutter development conventions to new apps and feature work. Preserve existing conventions in other projects unless the user requests migration.

## Analyze and plan before application code

For a new project, first analyze the problem, target users, core and optional features, missing requirements, assumptions, and risks. Present a reviewable design before generating application code. Wait for the user's design approval unless approval is already present in the conversation. Skill maintenance itself does not require an application design approval.

Cover the following in a new project's proposal, with detail proportional to the project:

- Product analysis: problem, users, features, relevant competitors, risks and challenges. Verify current competitor claims when researching them.
- System architecture: technology choices, data flow, authentication flow, and scalability.
- Database design: entities, relationships, indexes, validation, and data ownership.
- API design: endpoints, request/response examples, authentication, and errors.
- Frontend design: screens, user flows, components, responsive layouts, and state ownership.
- Development plan: priorities, milestones, sprints, and timeline estimates with assumptions.
- Security: authentication, authorization, data protection, and relevant threats.
- Testing: unit, integration, widget and end-to-end coverage with meaningful cases.
- DevOps: deployment, CI/CD, monitoring, backups, and recovery.
- Documentation: setup, API contracts, and user guidance.

For focused changes, explain the affected design and risks without inventing unrelated project scope. Mark backend or database sections as not applicable when the app does not need them. Follow Clean Architecture dependency boundaries, SOLID principles, and modular design within the folder structure below.

## Required structure

Read [references/project-structure.md](references/project-structure.md) before scaffolding an app, adding a module, or changing folder organization. Follow its `lib/` layout:

- `design_system/`: barrel export, tokens, components, layouts, feedback, animations.
- `config/`: app configuration and centralized GoRouter routes.
- `constants/`: app constants, API paths, and `asset_path.dart`.
- `core/`: application settings and walkthrough.
- `di/injection.dart`: GetIt dependency registration.
- `modules/<feature>/`: required Cubit, models, repository contracts and implementations, screens, and optional feature-local widgets. Every screen module must include models and repositories; related screens may share these within a feature.
- `utils/`: exceptions, helpers, validation mixins, and infrastructure services.
- `main.dart`: startup initialization and application composition.

Do not create unused placeholder modules or services. Correct the pasted `assest_path.dart` typo to `asset_path.dart` for new scaffolds; when updating an existing filename, update its references together.

## State management and dependencies

- Use `flutter_bloc` with Cubit as the primary state manager for every screen. Each screen must have a clear Cubit owner; closely related screens may share a feature-scoped Cubit when their lifecycle and state belong together. Use BLoC only when the user requests it or approves a justified exception.
- Keep states immutable with value equality, using `equatable` where appropriate.
- Screens bind typed model fields exposed through Cubit state to UI elements and form values, and invoke Cubit methods for user actions. Business orchestration belongs in Cubits. Use listeners for navigation, dialogs, and other side effects; do not read backend maps directly in widgets.
- Cubits depend on abstract repository interfaces. All data access flows through repositories, including remote, database, local storage, caching, and mock data. Screens and Cubits must never call data clients or storage services directly. Shared services provide generic transport and infrastructure primitives used by repositories.
- Register repositories and services in GetIt; register feature BLoCs/Cubits as factories unless their approved lifetime requires otherwise. Scope providers and close state objects according to ownership.
- Represent loading, empty, error, retry, and success states for data-backed screens. Handle repeated requests and asynchronous failures deliberately.

## Models and repository isolation

- Every screen module contains `models/` and `repositories/`, alongside `cubit/` and `screens/`. Define real screen data and repository operations rather than empty placeholder classes. Static modules can use local configuration models and an in-memory repository without adding network requests.
- Keep application-facing models backend-neutral: their fields represent screen/domain data, never provider-specific documents, snapshots, response maps, or SDK types. Cubit states expose these models for UI binding.
- Keep backend DTOs, serialization, field mapping, database queries, collection/table names, backend-specific endpoints, data adapters, and cache policy decisions under the feature's `repositories/` folder. Existing global API constants may supply a stable base prefix; provider-specific paths stay behind repositories.
- Expose a stable repository interface that returns application models and typed application failures. Inject that interface into Cubits and register a stable repository facade in GetIt. Select backend adapters inside the repository folder, so changing an existing feature's database or provider implementation is confined to that folder when its application contract is unchanged.
- Database migration must not require screen, Cubit, or application-model edits when the feature contract stays the same. A genuinely new provider may still require infrastructure provisioning, dependencies, configuration, or security rules; a changed product contract may require model and UI changes. Do not promise repository-only changes for those cases.
- Follow the flow: `Screen → Cubit → IRepository → repository implementation/adapter → infrastructure service → data source`, with typed application models returned through Cubit state to screen elements.

## Page retention and response caching

- Plan state retention for every page to reduce repeated loading on navigation. Retain loaded Cubit data, scroll position, selected filters, and relevant form state for the intended page/session lifetime. Bound retained data and clear it when its owner is disposed or its user/session changes.
- Keep primary tabs alive with GoRouter stateful shell branches and appropriate provider placement. For other pages, use route/session-scoped Cubits, repository caches, and scroll restoration as appropriate. Do not recreate Cubits or refetch data from widget `build` methods. Widget keep-alive alone does not cover every routing lifecycle.
- Use `dio_cache_interceptor` on the shared Dio client for cacheable HTTP reads. Its role is HTTP response caching; retain page/widget state separately. Read the [official package documentation](https://pub.dev/packages/dio_cache_interceptor) for APIs compatible with the project's installed version.
- Define explicit freshness windows, cache keys, storage limits, and invalidation per repository operation. Include query/filter/page parameters and user/tenant identity in cache scope without placing raw secrets in keys. Respect server cache directives, especially `no-store`; avoid caching authentication responses and other unsuitable sensitive data.
- Show valid retained/cached data immediately on revisits. Revalidate when needed, keep existing content visible during background refresh, deduplicate concurrent requests, and offer explicit refresh/retry. Surface refresh errors without discarding usable cached content. Use stale fallback only within the feature's permitted freshness window; never turn authorization failures into stale-data success.
- Invalidate or update affected detail/list caches after successful mutations, and purge user-scoped caches and retained page state on logout/account switching. Sensitive and transaction-critical data must use an appropriate freshness policy rather than unconditional caching.
- Choose a bounded in-memory cache for navigation within a session; add a platform-compatible persistent store only when cache survival across restarts is required. Verify platform support before choosing a store.
- Dio caching applies to requests made through Dio. Firebase SDK reads require their own repository-managed cache/offline behavior; do not route Firebase SDK traffic through Dio just to add this interceptor.

## ScreenUtil and adaptive UI

- Use `flutter_screenutil` and initialize `ScreenUtilInit` at application composition before consuming scaled dimensions. Choose `designSize` from the approved design; document an assumption if no reference dimensions exist.
- Use `.w`, `.h`, `.r`, and `.sp` for appropriate design dimensions, radii, and typography. Centralize reusable spacing and sizes in design tokens.
- ScreenUtil scaling complements adaptive composition. Use `LayoutBuilder` and `ResponsiveBuilder` to change layout at mobile `<600`, tablet `600–1199`, and desktop `>=1200` logical pixels. Use the 900px breakpoint only when an intermediate layout needs it.
- Always use an elevated bottom navigation bar for primary tab navigation across mobile, tablet, and desktop. Keep it in `AdaptiveScaffold`; adapt its width and spacing to the viewport. Do not substitute NavigationRail or NavigationDrawer unless the user explicitly changes this preference.
- Implement the bar as a shared `AppBottomNavBar` in `design_system/components/app_bottom_nav_bar.dart` and export it through the design-system barrel. Use a Material surface with visible elevation/shadow, theme-aware colors, clear selected states, and accessible labels and touch targets. Centralize its elevation and spacing in design tokens.
- Respect bottom safe-area insets and reserve layout space so the elevated bar does not obscure content. Connect its selected index and taps to GoRouter shell branches; preserve each tab's navigation state.
- Bound content width on large screens and verify small screens, landscape, split-screen, keyboard insets, and accessibility text scaling. Avoid scaling every dimension blindly or disabling user text scaling to hide overflow.
- Import shared UI through the actual application's `design_system/design_system.dart` barrel, using its package name rather than hardcoding `flutter_file_structure`.
- Use Material 3 light/dark themes with semantic color tokens and shared components.

## Navigation

- Use `go_router`; keep path constants in `config/routes/routes.dart` and router configuration in `routes_config.dart`.
- Add persistent tab destinations as stateful shell branches where appropriate. Define deep links, route arguments, error routes, and authentication redirects.
- Connect redirects to authentication state changes; prevent redirect loops and handle startup/session-loading states.
- Enable clean web URLs when web is targeted and configure hosting fallback routes to support direct deep links.

## Backends and security

- Support REST through Dio or Firebase through dedicated service wrappers as required by the approved product. Use `AppConfig` and conditional GetIt registration when backend selection is needed; implement both backends only when requested.
- Keep BLoCs/Cubits backend-agnostic and map infrastructure failures to shared typed application errors.
- For REST, use secure token storage, authentication interceptors, bounded timeouts, and a deliberate session expiration/refresh strategy. Redact authorization headers, tokens, and personal data from logs.
- For Firebase, rely on Firebase Auth session handling and enforce access in server-side rules. Initialize required Firebase services before use.
- Use `flutter_secure_storage` for credentials/tokens and `shared_preferences` for non-sensitive preferences. Do not embed private keys or server secrets. Validate user input for usability and enforce authorization and authoritative validation on the backend.

## Implementation and verification after approval

1. Define feature models and repository contracts.
2. Implement the required backend operations and typed error mapping.
3. Implement each screen’s Cubit methods/states using typed models, including retained data, refresh, failure, and retry behavior.
4. Register dependencies and configure route constants, routes, and guards.
5. Build responsive screens from shared components and ScreenUtil-backed tokens.
6. Verify meaningful Cubit transitions, model-to-UI binding, repository mapping/error behavior, cached page revisits, freshness/refresh behavior, mutation invalidation, account cache isolation, navigation guards, responsive layouts, and critical user journeys. Run formatting, `flutter analyze`, and relevant tests when the toolchain is available; report checks that could not run.
7. Document setup, environment configuration, backend provisioning, deployment, and feature usage as applicable. Keep dependency versions compatible with the project; consult current official documentation when needed instead of assuming package APIs.
