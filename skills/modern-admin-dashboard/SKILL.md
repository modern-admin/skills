---
name: modern-admin-dashboard
description: >
  Build, troubleshoot or migrate Modern Admin dashboards in a host app.
  Use for the chart builder, shared tabs or grid, ChartDef and DashboardBlob,
  monitoring panels, time-series queries, analytics rollups, and assistant
  tools that inspect, preview, confirm or undo shared dashboard changes.
license: MIT
compatibility: Modern Admin (@modern-admin/*) with the matching dashboard and analytics exports
metadata:
  author: modern-admin
  version: "1.0.1"
allowed-tools: Bash Read Write Edit Glob Grep
---

# Modern Admin dashboards

First inspect the installed versions and exports of `@modern-admin/core`,
`@modern-admin/nest`, the ORM adapter, and the SPA. The framework repository
can be ahead of the installed packages. Check `chartDefZ`, `dashboardBlobZ`
and the actual tool registry before using new panel types or controls.
Keep changes in the host project when consuming the framework.

## Choose a workflow

- **Build or debug a chart.** Read [references/charts.md](references/charts.md)
  for compatible panels, metrics, filters, ranges, display units and a validated example.
- **Persist, move or edit panels.** Read [references/shared-dashboard.md](references/shared-dashboard.md)
  for REST, grid conflicts, permissions, React stores and dashboard assistant tools.
- **Answer in chat.** For a one-off trend or report, use `query_series` with
  `present_ui` or `write_markdown` when available. Reserve dashboard drafts for
  requested shared changes. See `modern-admin-integration` for chat setup.
- **Large, incomplete or stale results.** Read [references/analytics.md](references/analytics.md)
  for database aggregation, scoped caching, backfill, external writes and verification.

## Preserve data and access

1. Inspect the resource's actual stored date, value and breakdown paths using
   the panel's metadata. Verify `list` access and property access as the intended
   viewer. A list hook alone cannot enforce row restrictions for analytics.
2. Distinguish a request for instructions or a draft from a request to change a
   live dashboard. The default home page shares its saved settings across users.
   Keep secrets and private identifiers out of titles and saved filter values.
3. Before editing, load the current dashboard, identify charts by ID and preserve
   unrelated tabs and settings. Stop a write if the existing layout cannot be
   read or is newer than the installed schema. Never replace a failed load with
   an empty dashboard. Use `uuidv7()` from core for new persisted IDs.
4. Verify a known bucket against source data using the same scope and time
   bounds. Reload saved changes, check mobile stacking and exercise a viewer
   without edit access. Report any migration or scheduled work still required.
