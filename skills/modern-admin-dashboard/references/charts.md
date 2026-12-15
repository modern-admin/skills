# Build and verify a chart

In **Add chart**, set the visualisation, resource and date property under
**Data**. Use **Filters** for structured criteria and select which controls
appear on the widget. Use **Display** for transforms, formatting and thresholds.
The builder supports existing resources with time-series support. Probes and
other event producers run in the host application.

| Goal                             | `visualisation`                  | Query                                                         |
| -------------------------------- | -------------------------------- | ------------------------------------------------------------- |
| Total generation count           | `kpi`                            | `count` over `all`, automatic previous period                 |
| Trend or volume                  | `line`, `area`, `bar`            | Bucket by time, optionally group or compare                   |
| Current uptime and trend         | `stat`                           | `last` on a seconds field with a time step, format `duration` |
| Availability                     | `gauge`                          | `avg` of a boolean over `all`, bounds 0–1, percent            |
| Battery levels by device         | `barGauge`                       | `last` over `all` by device, 0–100 with a % suffix            |
| Sampled state or contiguous runs | `statusHistory`, `stateTimeline` | `min` of a boolean by service, `gap` for missed probes        |
| Latency by service               | `heatmap`                        | `p95` of milliseconds by service, `5m` step and ms suffix     |

Use `step: "all"` only for KPI and the two gauges. Keep KPI, stat and gauge
ungrouped. Compare only ungrouped line, area or bar charts. The prior period
is adjacent and equal in length. The API returns raw aggregates.

`count` counts rows. Other metrics require a numeric or boolean `field`.
`sum`, `avg`, `min` and `max` ignore null values. A boolean average measures
the fraction of recorded successes. Use regular sampling or compute a
time-weighted quantity upstream. Log failed probes explicitly.

`first` and `last` order by timestamp then primary key. `delta` is last minus
first per bucket. `rate` divides that change by elapsed seconds. Both need
two readings and rate requires distinct times. Multiply by 3600 for hourly
units. `p95` and `p99` interpolate between ranks. These six metrics omit the
Other group. For simple aggregates, rank groups across the whole window and
merge the tail. `topN` is 1–50, default 10.

## Example for the reference app

```ts
import { chartDefZ, uuidv7 } from "@modern-admin/core";

const now = new Date().toISOString();
const chart = chartDefZ.parse({
  id: uuidv7(),
  createdAt: now,
  updatedAt: now,
  title: "P95 latency",
  resource: "demoProbes",
  dateField: "observedAt",
  visualisation: "heatmap",
  metric: "p95",
  field: "latencyMs",
  groupBy: "service",
  step: "15m",
  timeRange: { preset: "7d" },
  missingValues: "gap",
  format: { suffix: " ms" },
  thresholds: { base: "#16803c", steps: [{ from: 500, color: "#b91c1c" }] },
  quickFilters: ["service"],
});
```

The reference seed uses a fixed historical range. Use its saved custom dates
if recent ranges are empty. In the migration-enabled reference app,
`bun run db:migrate` and `bun run db:generate` prepare the demo database.
`bun run dev:start` enables the one-time Analytics and Monitoring examples.
Use `SEED_DEMO_DASHBOARD=0` to opt out.

- Rolling presets `1m`, `15m`, `1h`, `6h`, `24h` move at fetch time.
  `refreshSeconds` accepts 0 (off), 5, 15, 30 or 60. Calendar presets
  `7d`, `30d`, `90d`, `1y`, `all` cover 7, 30, 90, 365 or 3650 UTC days.
  Use `{ preset: "custom", from: "2026-03-01", to: "2026-03-31" }`
  for inclusive calendar dates.
- Steps are `second`, `minute`, `5m`, `15m`, `hour`, `day`, `week`, `month`,
  `year` and `all`. The rendered step can grow on wide windows. Inspect the
  effective step before comparing values. For gaps choose `gap`, `zero` or
  `previous`. Avoid carrying an old state through an outage unless requested.
- Group by a scalar FK such as `authorId` and use `groupByLabelResource` for
  readable titles. Store colors under raw series keys such as `__total__`,
  `__null__`, `__other__` or the FK value. Use structured criteria such as
  `filters: { status: { operator: "in", values: ["ok", "retry"] } }`.
- Apply `transform` operations (`multiply`, `divide`, `add`, `subtract`) in
  order. Use transformed units for `scale` and increasing threshold bounds
  before display formatting. A percent threshold for 99.9% is 0.999. Test
  equality at the boundary, nulls and an empty bucket.
