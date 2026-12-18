# Organizations and admin workflows in Modern Admin 0.17

Use this reference with the published 0.17 release. Most packages are at
0.17.1 and `@modern-admin/i18n` and `@modern-admin/ui` are at 0.17.0.
Keep the package-specific versions from the release or the scaffolder.

## Verify the organization before entering a resource

Configure `ModernAdminModule.forRoot({ tenancy: { namespace, resolve, list } })`.
`resolve(identity, requestedId)` must consult the host's authoritative membership
store and return `{ tenantId, role, accessVersion }` or `null`. Change
`accessVersion` when membership permissions change. Provide `list(identity)`
for the organization picker. The `x-modern-admin-tenant` header selects
an organization and still requires server-side membership verification.
For API keys, implement `resolveApiKeyTenant` with the stored key binding.

Declare a policy for every resource. Use
`tenancy: { mode: 'tenant', field: 'organizationId' }` for owned rows,
`{ mode: 'sharedReadOnly' }` for shared lookup tables and `{ mode: 'platform' }`
for platform resources such as the role registry. Prisma and Drizzle scope
data access to the verified owner. The server assigns the owner when
creating a row. Leave it out of create and edit inputs. Use tenant-aware
unique keys and foreign keys where the schema requires them.

For tenant audit logs and webhooks, add nullable `tenantId` fields to Prisma
`MaLog` and `MaWebhook` or use `tenantSystemTables()` in the Drizzle schema.
Regular upload-enabled properties are rejected on tenant-owned resources
in this release. Keep them out of tenant resources until tenant-aware storage
is supported. A host without tenancy can keep its existing schema.

Use one namespace per deployment and share it across that deployment's API
and worker replicas. Give different deployments separate namespaces when
sharing Redis, cache, realtime or stores. Before moving a tenancy deployment
to namespaced queues, finish jobs in any older queue. Resubmit unfinished jobs
as needed. Verify REST, GraphQL and realtime with two organizations, including
an author from the correct organization and one from another organization.

## Configure list and record workflows

- Supply a persistent `configStore` with `compareAndSet` for saved-view edits.
  `savedViewShareRoles` defaults to `['admin']`. Shared links still evaluate the
  recipient's current access and field permissions.
- Use `views.kanban.groupBy` for a stored scalar and `columns` for explicit
  lanes. `allowMove: true` invokes the usual edit action. A calendar uses
  `views.calendar.dateProperty` with a stored date or datetime.
- Use `optimisticLock: { field: 'revision' }` and a nullable string column.
  Read `record.version` and send it as a quoted `If-Match` on REST edits.
  On HTTP 409, reload and reconcile the edit. Use `recycleBin: { field: 'deletedAt' }`
  with a nullable datetime. Archive preserves attachments and restore has
  its own access check. Test filters and hooks on the actual ORM.
- With `rolesResourceId`, register the roles resource and create a matrix
  for each assigned role. A missing matrix now fails closed. Check effective
  permissions in the editor before applying broad wildcard changes.

## Configure data transfers

- CSV import uses `dataTransfer.imports[resourceId].matchBy` with a writable,
  filterable, unique stored text or numeric property. Match normalization
  to write hooks with `normalizeKey`. Preview before updating existing rows.
  A stale record version requires another preview. Keep long, exact
  numeric identifiers in text fields.
- For background export, configure Redis with `QueueModule.forRoot` and supply
  `dataTransfer.export.resolveCurrentAdmin`. It must return the user's active
  identity and claims or `null`. CSV and JSON exports read live data in pages.
  Files expire after 24 hours by default.
- `dataTransfer.bulkEdit.resources` is an explicit field allowlist. Use the
  same identity resolver or supply `dataTransfer.bulkEdit.resolveCurrentAdmin`.
  Keep the built-in edit handler. Preview freezes the matching IDs and field
  values. A concurrent change can produce a conflict in the per-row report.
  Selected IDs are intersected with the current filters. All-matching
  previews have a 5,000-row cap.
- For `forRootAsync` specify `backgroundExport: true` and/or `bulkEdit: true`
  to match the factory options. The worker rechecks scope and access.

## Check an existing host

Run the installed `modern-admin doctor` for configuration diagnostics.
Use `modern-admin generate resource|feature|action <name> --dry-run` to
inspect a scaffold and `modern-admin upgrade` to review dependency changes.
Add `--write` to the upgrade command only when applying the plan. Review the
generated migration and dependency diff before updating a live host.

For charts, alerts and revision-aware dashboard saves, use
`modern-admin-dashboard`. For shared upload storage and catalogs, use
`modern-admin-upload-adapters`. For HTML reports and slide decks, read
[AI assistant](ai-assistant.md).
