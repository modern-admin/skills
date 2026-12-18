# Modern Admin Skills

AI agent skills for the [Modern Admin](https://github.com/modern-admin/modern-admin)
framework, in the [Agent Skills](https://agentskills.io/) format. They give
AI coding assistants (Claude Code, Cursor, Copilot, Windsurf, Aider,
opencode, Kiro, …) the framework's non-obvious integration rules so you don't
have to re-discover them by reading the source.

Each skill loads lazily based on its `description` frontmatter — there's no
context cost unless a task actually touches Modern Admin.

## Install

In any project where you use an AI coding agent:

```sh
npx skills add modern-admin/skills
```

The CLI clones this repo, lists the skills under `skills/`, and walks you
through:

1. **Pick skills** to install (space to toggle).
2. **Pick agents** — Claude Code, Cursor, GitHub Copilot, Windsurf, Aider,
   opencode, Kiro, …
3. **Pick scope** — project (`./.claude/skills/`, …) or global
   (`~/.claude/skills/`, …).

`npx skills` writes a `skills-lock.json` at your project root with the
resolved source and a content hash for every installed skill, so teammates
and CI restore the same files later:

```sh
npx skills experimental_install   # like `npm ci` — restore from lock
```

Non-interactive, single-skill, or pinned-to-version install:

```sh
npx skills add modern-admin/skills --skill modern-admin-integration --yes
npx skills add modern-admin/skills --skill modern-admin-upload-adapters --yes
npx skills add modern-admin/skills --skill modern-admin-dashboard --yes
```

Claude Code users can also install via the plugin mechanism:

```
/plugin install modern-admin/skills
```

## Skills in this repo

| Skill | What it covers |
|-------|----------------|
| [`modern-admin-integration`](./skills/modern-admin-integration/SKILL.md) | NestJS hosts, resources and relation filters, OIDC, scoped API keys, system stores, record refresh, i18n, custom UI, permissions, [organization and record workflows](./skills/modern-admin-integration/references/organizations-and-workflows.md), and [AI chat with downloadable reports](./skills/modern-admin-integration/references/ai-assistant.md). |
| [`modern-admin-dashboard`](./skills/modern-admin-dashboard/SKILL.md) | Chart builder and monitoring recipes, shared layouts, revision checks, analytics alerts, assistant previews, confirmation and undo, time-series queries, rollup storage and invalidation. |
| [`modern-admin-upload-adapters`](./skills/modern-admin-upload-adapters/SKILL.md) | Connecting Local, S3-compatible, or custom `IUploadProvider` storage; mounting REST/GraphQL upload transports; configuring single/multi-file and JSON-by-key fields; and configuring shared cleanup, media catalogs, limits, and deployment. |

## Contributing

See [`AGENTS.md`](./AGENTS.md) for the repo layout, skill file format,
validation, and release process.

## License

MIT. See [`LICENSE`](./LICENSE).
