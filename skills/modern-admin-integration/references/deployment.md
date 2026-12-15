# Deployment & host-schema reuse

## Deployment model — default to standalone

The recommended layout is a **separate NestJS service** that talks to
the same Postgres as the main backend. Reasons: independent deploys,
smaller attack surface, language-agnostic main backend.

Scaffold with:

```sh
bun create @modern-admin admin-service
```

**No registry token is required.** The scaffolder (`@modern-admin/create`)
and every open-core `@modern-admin/*` package are published publicly on npm
(`registry.npmjs.org`), so `bun create` / `bun install` work with no
`.npmrc`, no auth, no `MODERN_ADMIN_TOKEN`. A missing token is **never** a
blocker for setting up or configuring an admin panel — do not stop to ask
for one.

A token is only needed for **Pro** packages (`@modern-admin-pro/*` —
webhooks, AI-fill, audit logging), which live on a restricted registry and
require a commercial license. Everything in this skill targets open-core and
needs no token. See `actions-and-plugins.md` §8 for Pro plugins — reach for
that only if the task explicitly pulls in a `@modern-admin-pro/*` dependency.

This produces a NestJS 12 app using Bun 1.4+, TypeScript 7, Prisma 7.10+, and
Better Auth 1.7+ with:

- `prisma/schema.prisma` — `ma_*` system tables only (admins, sessions,
  roles, logs, history, config, dashboards, cache).
- `src/main.ts` — `createBetterAuthMiddleware(toNodeHandler(auth), { auth })` mounted at
  `/admin/api/auth` **before** any body parser (see auth-and-infra.md §11d).
- `src/admin.module.ts` — `ModernAdminModule.forRoot({...})` wired with
  Prisma + Better Auth.
- `src/app.module.ts` — imports both `AdminModule` and
  `ModernAdminStaticUiModule.forRoot({ path: '/admin', … })` so the
  prebuilt `@modern-admin/web` SPA is served at `/admin` from the same
  origin as the API. Without this module the API returns 404 for `/admin`
  and any deep refresh — see auth-and-infra.md §11c.
- `src/db.ts` — `PrismaPg` driver adapter + `getDMMF` from
  `@prisma/internals` (Prisma 7 client no longer exposes `Prisma.dmmf`).
- `src/auth.ts` — Better Auth with Prisma delegate names such as `modelName: 'maUser'`.

Mount it under `/admin` of the main domain via reverse proxy. Do not
serve the SPA from a separate origin unless you also configure CORS.

## Detecting an existing Prisma project — REUSE, do NOT duplicate

If the host project **already has** a Prisma schema and generated
client, the agent MUST integrate with it instead of producing parallel
artefacts. Before scaffolding ANY admin code, run this analysis:

1. **Find the existing schema.** Look for `prisma/schema.prisma` in
   the repo root, in `apps/*/prisma`, in `packages/*/prisma`, and in
   directories named in `package.json#prisma.schema`.
2. **Find the existing generator output.** Read the `generator client`
   block — the `output` path is where the client lives.
3. **Decide where the admin-service lives:**
   - **Same workspace as the host** → import the host's existing
     `PrismaClient` directly. Do NOT add a second `generator` to the
     schema. Do NOT generate a parallel client in
     `admin-service/src/generated/prisma`.
   - **Separate repo / separate deployable** → still keep ONE schema.
     Mount the existing schema file into the admin-service container
     (Docker volume or git submodule) and run `prisma generate`
     against it from inside the admin-service to produce its own
     ESM-shaped client, but **never edit the schema fork** — open a
     PR back to the host's schema.

### Merge the system schema

Use `bunx @modern-admin/create generate` in the schema owner. Review the
diff against the installed `@modern-admin/system-prisma/schema`. Existing
models are preserved, so upgrades to their columns or indexes need separate
review. Apply the host's normal migration workflow and regenerate its client.
Use package-specific release ranges from the scaffolder. A single shared
version number can select a nonexistent release.

The current fragment has 16 models. Separate their responsibilities when
diagnosing missing tables.

| Consumer                                           | Models                                                                                                     |
| -------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Better Auth and API keys                           | `MaUser`, `MaSession`, `MaAccount`, `MaVerification`, `MaApiKey`                                           |
| Role matrix                                        | `MaRole`                                                                                                   |
| Required delegates resolved by `setupPrismaSystem` | `MaLog`, `MaWebhook`, `MaWebhookDelivery`, `MaConfig`, `MaHistory`, `MaAiTask`, `MaAiTaskEvent`, `MaCache` |
| Optional persistent dashboard summaries            | `MaAnalyticsState`, `MaAnalyticsRollup`                                                                    |

The Prisma bundle exposes `analyticsRollupStore` when both delegates and
transaction support are present. Verify the tables have actually been migrated.
A missing required delegate can fail startup even when typechecking passes.

For Better Auth 1.7 keep the required `issuer`, `accountId`, compound
`@@unique([issuer, accountId])` and `@@index([userId])` on `MaAccount`.
Use the staged migration in [auth-and-infra.md](auth-and-infra.md) for a
populated 1.6 database.

The reference monorepo has checked-in Prisma migrations. On a new demo DB run
`bun run db:migrate` and `bun run db:generate`. On a previously pushed schema,
compare the migration checkpoint and follow `apps/api-prisma/README.md` before
marking anything applied. Generated hosts have their own `db:migrate` for
development and `db:deploy` for deployment.

### Anti-pattern — duplicated generator (DO NOT DO)

```prisma
// ❌ NEVER add a second generator just to produce an ESM client for
//    admin-service. The two clients drift, every `prisma migrate`
//    needs two `prisma generate` runs, and bun-native imports work
//    fine against the host's CJS client.
generator adminClient {
  provider = "prisma-client"
  output   = "../admin-service/src/generated/prisma"
}
```

If the host client is CJS and admin-service is bun/ESM, you can still
import the CJS client from ESM — bun handles the interop. A separate
generator output is only justified when the two clients target truly
different Prisma versions, and that is a smell, not a feature.
