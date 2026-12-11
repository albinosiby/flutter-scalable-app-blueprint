# Design and library selection

## Visual direction

Describe purpose, visual character, density, palette, typography, and motion intensity. Preserve brand tokens. Operations screens may need compact density; executive overviews may need whitespace. Do not impose a promotional landing-page aesthetic on every dashboard.

Use semantic CSS variables for surfaces, foreground, muted text, borders, accent, destructive states, radius, and charts. Keep spacing and typography coherent. Align numerical columns and use tabular numerals where useful. Charts need labels, units, legends, accessible summaries, and distinctions beyond color.

Plan desktop/mobile navigation, content width, overflow, keyboard access, visible focus, touch targets, and meaningful empty/error states. Identify mock data explicitly when there is no backend. Decorative motion must not compete with task-critical controls.

## Resource catalog

| Source | Selection role |
| --- | --- |
| https://ui.shadcn.com/ | Default controls, forms, dialogs, tables, navigation |
| https://github.com/Leonxlnx/taste-skill | Optional design-taste-frontend companion skill |
| https://motion.dev/ | React gestures, enter/exit transitions, motion values |
| https://gsap.com/ | Complex timelines and ScrollTrigger orchestration |
| https://animejs.com/ | Specialized SVG, sequences, scroll observation |
| https://transitions.dev/skill.html | Product transition and polish guidance |
| https://kokonutui.com/ | Selected interface/dashboard components |
| https://reactbits.dev/ | Selected animated accents |
| https://ui.aceternity.com/ | Selected interactive/decorative components |
| https://magicui.design/ | Selected animated components and accents |
| https://animate-ui.com/ | Animated interface components |
| https://21st.dev/ | Component discovery and design references |
| https://uiverse.io/ | Small UI elements and inspiration |
| https://bklit.com/ | Charts and data visualization |

Compare candidates by task fit, accessibility, token compatibility, SSR/hydration behavior, dependency cost, maintenance, and license/access terms. Verify the individual source and terms; site-wide branding does not establish every component's license. Do not assume every resource has a connected MCP or free access.

Import only needed components. Review copied code, adapt tokens, remove unnecessary effects, preserve accessible primitive behavior, and retain required attribution. Avoid duplicate dialog/menu systems or competing icon sets without a concrete need.

## Motion selection

CSS handles small transitions. Motion is the default for React enter/exit and coordinated interaction. Choose GSAP for timeline/scroll requirements that benefit from it, or Anime.js for specialized sequences. Inspect an existing engine before adding another. Engines may coexist in isolated components when justified; never let them write the same animated property on the same element.

Start with modest durations, small movements, and limited stagger; tune to context. Essential interactions must not wait for entrance or exit sequences. Respect reduced motion and user settings.
