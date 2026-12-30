# Existing public source and intended boundaries

Original public source is retained without byte changes. It is not a full runnable eight-app workspace. No relocation or duplicate runtime is introduced by this update.

| Existing public source | Intended architecture |
|---|---|
| src/components/runtime, src/components/shell, src/components/ui | packages/spatial-ui |
| src/features/router, src/features/shared | shared shell and app registry |
| src/shared/constants, src/shared/contracts | packages/contracts |
| src/shared/globals.css | shared spatial UI design system |
| src/server/runtime, src/server/internal | backend/tae boundary |

Future migrations should update imports and build entry points, validate behavior, and retain one authoritative implementation. The public repository's source is not the private commercial runtime.
