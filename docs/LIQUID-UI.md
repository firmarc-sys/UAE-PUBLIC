# Intelligent Liquid UI: one engine, eight apps, one backend

## Core rule
One shared spatial UI engine (packages/spatial-ui), eight independently launchable product surfaces (apps/*), one logical UAE backend (backend/tae). Each app composes the same shell, Mercury orb, quartz viewport, design tokens, accessible controls and transition system. Domain features provide their content, commands and permissions contract, not a new shell.

## Rendering and state
- Keep one persistent camera/scene and one active viewport per running app session; when navigating within the shell, update the content projection rather than recreating the world. Direct app entry mounts the same shared engine. WebGL resources are client-local; independent tabs cannot literally share one canvas.
- The visual layer reflects explicit, typed application state: idle, listening, clarifying, loading, working, approval-required, completed, blocked or cancelled. These are presentation states, not authorization. No unbounded animation or fake success. Reversible transitions and interruption preserve actual task state.
- Use real DOM controls for keyboard, focus, screen readers, form inputs, contrast and reduced motion. Use 2D/2.5D for routine interaction and Three.js/R3F where true spatial rendering adds value. Never flatten source screenshots into hotspots.
- Lazy-load the selected domain implementation; defer nonessential assets. Reuse geometries and materials; instance repeated objects; release unused textures and scene resources; use adaptive resolution and reduced effects; render on demand when idle. Keep high-cost reflections and particles optional. Preserve essential functionality if WebGL is unavailable.
- Use one versioned shared theme/material system. App-specific accents and viewport layouts are data/configuration rather than eight forks. Keep the black void and suspended quartz/mercury interaction consistent.
- One shared GID session; backend is source of truth. Do not store permissions or cross-GID project data in global local storage. Use tenant-scoped durable TAE state and typed API contracts. Preview/render state may be local and ephemeral.

## Acceptance
Each app must support its direct entry, same-GID handoff, usable controls, navigation/return, save/reopen/export and accessible low-motion fallback. Measure actual Android and desktop frame times, interaction latency, GPU memory and load time, not assumptions from embedded widget memory figures. Fail closed on missing capabilities, cross-tenant access and unapproved actions. No claims of exact visual match without reference comparisons.

Technical references: [React lazy loading](https://react.dev/reference/react/lazy), [React Three Fiber performance](https://r3f.docs.pmnd.rs/advanced/scaling-performance).
