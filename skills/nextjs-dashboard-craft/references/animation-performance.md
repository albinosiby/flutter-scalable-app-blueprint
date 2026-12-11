# Animation and scroll performance

## Find the cause

Reproduce with realistic data, viewport, browser, and hardware. Profile a production build when possible. Inspect scripting, layout, paint, long tasks, image decoding, chart rendering, DOM volume, and animation work. Compare the same scenario before/after. Smooth-scroll libraries do not fix main-thread overload.

## Scroll implementation

- Preserve native scrolling by default. Add scroll smoothing/hijacking only for an explicit requirement; verify keyboard, touch, anchors, restoration, and nested scrolling.
- Identify the actual scrolling container. Configure observer roots, Motion targets/containers, or ScrollTrigger scrollers for the dashboard panel when it scrolls independently.
- For entrance reveals, prefer IntersectionObserver or an engine's viewport API. Reveal once where appropriate and stop observing completed elements.
- For continuous effects, use motion values or supported engine/native timeline APIs. Do not update React state every scroll tick.
- Check browser support for CSS scroll-driven animations and provide a usable static fallback. Do not assume all library options are compositor accelerated.
- Keep custom handlers small and coalesce work with requestAnimationFrame. Use passive wheel/touch listeners when cancellation is unnecessary. Batch DOM reads before writes; avoid forced repeated measurements.
- Keep essential content visible if JavaScript fails. Do not server-render all content at zero opacity merely to create reveals; verify progressive visibility and hydration.
- Account for resize, font/image loading, content changes, and navigation. Refresh measurements when needed, not every frame.

## Rendering and bundle cost

Prefer transform/opacity for ordinary motion, but verify actual cost. Large layers can still consume memory and paint resources. Avoid routine animation of dimensions, top/left, large shadows, blur, and backdrop filters.

Use will-change temporarily and only when profiling justifies it. Do not promote every card to a persistent layer. Limit simultaneous animations; avoid animating hundreds of table rows. Pause decorative loops offscreen and in hidden documents.

Lazy-load heavy charts/effects behind small client boundaries. Disable SSR only for truly browser-dependent components. Reserve stable dimensions and bound data fetching. Paginate first; virtualize long lists when DOM size is a demonstrated problem, checking keyboard focus and anchoring.

Use selective imports and documented reduced-bundle APIs. Confirm actual production output with bundle analysis. Do not claim savings from marketing numbers alone.

## Lifecycle and accessibility

Clean up listeners, observers, frames, timelines, and subscriptions on unmount. Use current GSAP React/context scoping and revert owned work; use the installed Anime.js version's cleanup/scope APIs. Avoid global cancellation that breaks other components. Verify Strict Mode does not duplicate work.

Handle prefers-reduced-motion at initialization and changes when supported. Suppress unnecessary reveals, parallax, large movement, and continuous loops while preserving understandable feedback. Do not hide content indefinitely or replace movement with flashing. Preserve focus, scroll position, and navigation restoration.

## Evidence

Agree on representative pages, datasets, devices, and scenarios. Measure frame behavior and animation-related long tasks before/after. A 60 Hz display has approximately 16.7 ms per frame; higher refresh rates have tighter budgets. This is a frame budget, not a guaranteed FPS claim.

Measure relevant Core Web Vitals and distinguish field data from lab results. Verify current authoritative thresholds when setting targets. LCP, INP, and CLS alone do not prove smooth scrolling. Report trace observations, remaining bottlenecks, and untested conditions.

Official references, to check against installed versions:
- https://motion.dev/docs/react
- https://motion.dev/docs/react-scroll-animations
- https://gsap.com/docs/v3/Plugins/ScrollTrigger/
- https://gsap.com/resources/React/
- https://animejs.com/documentation/
