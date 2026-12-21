# Design and motion

Use this when creating a visual direction, building a new screen, or changing shared UI. Follow the product's established design system and any user-supplied reference. Do not impose a single aesthetic on every product.

## Optional complementary skills

When a reviewed skill is already installed and relevant, use its instructions for the work at hand:

| Skill | Suitable work |
| --- | --- |
| `ui-ux-pro-max` | Product-specific design-system suggestions and targeted UX, typography, color, chart, or motion research. Detect the project stack before stack-specific searches. |
| `frontend-design` | Develop a cohesive visual direction and implement a polished frontend suited to the brief and surface. |
| `html-css-best-practices` | Review semantic markup, responsive CSS and performance; adapt its project-specific rules to the actual Next.js architecture and browser requirements. |
| `impeccable` | Shape, critique, refine or animate a specific interface; preserve an existing identity for scoped refinements and inspect the rendered result. |
| `design-hillclimb` | An independent design council or iterative hillclimb only when the user explicitly requests one; follow its requirements for agreed coverage, judges and permission to share evidence. |

Choose only the skills that help the current task; they need not all run together. Treat suggestions as candidates, not requirements: check them against the user's brief, existing design system, Arabic and English content, accessibility, performance and the actual rendered result. A familiar font or restrained interface is acceptable when appropriate to the project.

For a new visual direction, `ui-ux-pro-max` can explore design-system options; for a focused change, use only the relevant searches. Read existing design decisions before generating or persisting new ones, and do not overwrite them. If a skill or its tools are unavailable, continue with this reference; do not install or fetch anything automatically.

## Establish the direction

- Identify the audience, main tasks, brand constraints and the device contexts that matter. A data-dense staff screen may prioritize scanning and speed; a public page may need more space for content and identity.
- Record the source and confidence of brand decisions: distinguish client-approved assets and rules from observations or provisional choices. Identify missing approvals and replace provisional assets when authoritative material arrives; do not present an inferred font, color or logo as confirmed.
- For a new visual direction, agree on a reference or a representative screen before applying it across the product. Prototype one meaningful flow with realistic content and validate it at phone and desktop widths in both supported directions. Record consequential deviations from an existing reference.
- Define a small set of reusable tokens for colors, typography, spacing, radii, borders and elevation, using the existing system where available. Check contrast in every supported theme and provide Arabic-capable fonts and suitable line height.
- Reuse consistent buttons, forms, tables, cards, dialogs and navigation. Make hierarchy, labels and primary actions clear; accommodate long translations, mixed-direction text and variable data without truncating essential information.
- Design loading, empty, error and success states alongside the normal state. Keep repeated workflows efficient and make the next action clear.

## Motion

- Give motion a purpose: explain a change of state, show a relationship, or provide feedback. Avoid decorative motion that delays repeated tasks, distracts, or obscures content and controls.
- Use consistent duration and easing tokens appropriate to the interaction; short feedback should not block input. Prefer CSS for simple transitions and add a motion library only when the behavior justifies it and the project accepts the dependency.
- Respect `prefers-reduced-motion`: remove or substantially reduce nonessential movement while preserving feedback and the ability to complete the task. Never rely on motion alone to communicate meaning.
- Choose direction from the interaction's meaning in RTL and LTR; do not mirror every effect automatically. Test keyboard and touch use, focus, interruption and rapid repeated actions. Check that motion does not cause unwanted layout shifts or make controls inaccessible on slower devices.

## Visual review

For each affected representative flow, compare the result with the agreed direction and inspect real rendered screens rather than relying only on code. Check visual hierarchy, alignment, spacing, contrast, states, responsive behavior, both locales and directions, keyboard focus, and reduced motion. Note deviations and any checks that could not be performed. For existing screens, limit the review to affected surfaces and shared components.
