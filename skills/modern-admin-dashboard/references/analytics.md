# Time-series queries and rollups

## Check the live query first

Use a session with `list` access and access to every requested property
including filters. Dashboard and time-series routes reject API-key principals.
Send `POST /admin/api/timeseries` with `resource`, `dateField`, `step`, `metric`
and inclusive ISO UTC timestamps `from` and `to`. Supply `field` except for
`count`. For sub-day steps keep the elapsed span strictly below 5000 step
durations. Unknown or unsupported resources return `supported: false`.
FK titles need list access on their own resource. SQL display is optional
and restricted by `timeseriesSqlRoles`.

Current Prisma and Drizzle adapters aggregate compatible requests in SQL.
Prisma can use batched reads when a raw query would bypass extensions or
cannot represent the filter. `timeSeriesRowCap` controls fallback batch size,
with a ceiling of 5000 per fetch. On an old build that truncates at 100,000
rows, check the installed adapter before tuning the database. Index the source
date and common scope keys.

## Enable summaries

Pass `configStore: system.configStore` and
`analyticsRollupStore: system.analyticsRollupStore` to the Nest module.
Verify the system store is present after migrating `MaAnalyticsState` and
`MaAnalyticsRollup` and regenerating Prisma, or use Drizzle's PostgreSQL
`maAnalyticsState` and `maAnalyticsRollup`. Without persistence, the bounded
memory store is process-local. Protect the tables because group values can
contain sensitive data.

Set `analytics: { rollups: true }` on the resource for saved chart discovery
and on-demand counts. For known workloads the following option combines
automatic discovery with a fixed plan.

```ts
import type { ResourceOptions } from "@modern-admin/core";

const analytics = {
  rollups: {
    mode: "auto",
    granularity: ["hour", "day"],
    precompute: [
      {
        dateField: "createdAt",
        dimensions: ["status"],
        metrics: [{ metric: "count" }, { metric: "avg", field: "cost" }],
      },
    ],
    refresh: { backfillDays: 90, reprocessLastDays: 3, reconcileDays: 30 },
    retentionDays: 3650,
    maxGroups: 500,
    maxDefinitions: 32,
  },
} satisfies NonNullable<ResourceOptions["analytics"]>;
```

`manual` limits discovery to declared plans. Keep dimensions low-cardinality.
A numeric plan stores count, non-null count, sum, min and max. Average uses
sum divided by non-null count. Sample metrics, sub-hour steps, unsupported
filters and excessive grouping use the direct path. Only complete UTC buckets
are persisted. Choose `["day"]` to leave the current day live, or both grains
to reuse complete hours too. Arbitrary partial edges still read source rows.

For row isolation add a trusted `analytics.scope(currentAdmin)` returning
`{ key: tenantId, filters: { tenantId: { operator: "in", values: [tenantId] } } }`.
Resolve membership server-side and deny missing access. Configure
`analyticsPrincipals(resourceId)` for scoped background work or warm on demand.

Nest warms at startup and dashboard save. CronModule schedules hourly at
minute 5 by default, otherwise a local hourly timer runs. `analyticsCron: false`
disables recurring work. For a custom worker use `admin.analytics.setCharts(charts)`
and `await admin.analytics.refresh({ maintenance: true })`. The resource timezone
controls the maintenance date. Bucket boundaries stay UTC.

## Verify and repair

- Query the same closed period twice. Inspect `rollup.cached`, `computed` and
  `refreshedAt`. Compare with direct SQL and test the previous window and a
  denied property. Pure direct results omit `rollup`.
- Normal CRUD invalidates by old and new dates. Set `invalidates` on custom
  writes. After external commits send `await admin.analytics.notifyChange(id,
[before, after])` for an update. Retry failed change notifications.
- For imports call `await admin.analytics.invalidate(id, range)` or
  `await admin.analytics.rebuild(id, range, principal)`. Dates in
  `{ from: "2026-03-01", to: "2026-03-03" }` include both endpoints.
  A widget refresh alone does not discard closed summaries. Verify a timestamp
  move and a competing fill during invalidation.
