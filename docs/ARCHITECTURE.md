# Commercial monorepo architecture

## Nine layers

| Layer | Boundary |
|---|---|
| 1. Intelligence | packages/intelligence; models |
| 2. App building | apps/forje-codex; apps/nova-life |
| 3. Code editing | apps/forje-codex/editor; builder; terminal |
| 4. Agent execution | packages/agent-skills; packages/workflows; backend/tae/src/orchestration, gateway and capabilities |
| 5. Design & UI | packages/spatial-ui; eight standalone app surfaces |
| 6. Backend, data & identity | backend/tae; GID, Ma’at, continuity, artifacts, migrations; packages/contracts |
| 7. Payments | backend/tae/src/billing |
| 8. Deployment & hosting | infrastructure |
| 9. Testing, monitoring & security | tests; evidence; backend/tae/src/observability; .github/workflows |

One member identity and policy authority, one backend, one shared interface engine. Each standalone app is independently addressable without recreating the shell, the data store or the agent runtime. Each app owns its domain commands and content. Routing changes the active content, not the member identity. All consequential actions require server-side authorization.

The tree's new directories are architectural namespaces. Existing public source remains under src until validated code migration can preserve imports and behavior. No production or operational claim is made.
