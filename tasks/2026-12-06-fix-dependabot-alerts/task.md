---
status: review
created: 2026-12-06
owner: claude
pr:
---

# Fix Dependabot security alerts

"Check GitHub advisories and take care of what needs work, carefully."

Lockfile refreshed within existing ranges; Nuxt demo to 4.7.1; overrides in `pnpm-workspace.yaml` for transitive packages Nuxt still pins (`tar`, `minimatch`, `glob`). Dropped the old esbuild override (no longer needed; it caused a peer warning). Accepted: `glob@7` under ESLint 8 (dev only, moderate) until ESLint 9 migration.

## Done when

- `pnpm audit` shows only the accepted leftovers below, and open Dependabot alerts close after the push.
- Build and checks pass as before, and the deployed pages look the same as the baseline.
