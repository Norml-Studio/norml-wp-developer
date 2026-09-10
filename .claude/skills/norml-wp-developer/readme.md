# Norml WordPress Copilot Advanced

**Start locally or connect hosting.** For a Squarespace mirror or HTML mockup, use
[local-only migration](development-guides/squarespace-to-wordpress.md): verify Local,
map editable content and build a separate theme. GitHub and hosting can come later.
Remote work requires full [hosting onboarding](onboarding.md).

Installed skill: `norml-wp-developer`.

> Rebuild a Squarespace capture or HTML mockup as editable WordPress locally,
> then connect hosting and deploy through a verified project contract.

Advanced also develops existing Sage and inherited themes. It keeps the operating
boundary and architecture documentation beside the code.

## The problem

WordPress development knowledge is often scattered between a developer's laptop,
hosting notes, GitHub, SSH config, and memory. A new session can see the files but
not know which server is canonical, how deployment works, or what changed recently.

That missing context is risky. Theme edits, database commands, and production
deploys are not interchangeable operations, and inherited themes should not be
quietly rebuilt around a new stack.

Advanced creates one project contract. Local-only builds record verified local
capabilities and disable remote work. Hosting onboarding verifies the connections,
captures the remote architecture, and stores that knowledge in the theme repo.

## What it does

- Rebuilds Squarespace captures and HTML mockups as editable WordPress in Local.
- Develops WordPress theme code locally in Sage or inherited-project mode.
- Connects and verifies GitHub, production SSH, optional staging SSH, and remote
  WP-CLI.
- Records verified local capabilities before a local-only build; generates the full
  hosting-connected architecture dossier during remote onboarding.
- Implements ACF blocks, templates, components, styles, and WordPress data models.
- Runs Git branches, commits, CI/CD, staging verification, and production promotion.
- Synchronizes approved database/uploads workflows and records project history.

## When to reach for it

Use Advanced when a request includes code or infrastructure:

- migrate a Squarespace site or turn a mirror/HTML mockup into editable WordPress;
- create or change a theme, template, component, block, CPT, or taxonomy;
- inspect WordPress through WP-CLI;
- connect GitHub or a hosting server;
- pull production data to a local environment;
- configure or run CI/CD;
- deploy to staging or production;
- diagnose architecture that the REST API cannot see.

For routine content/admin work through WordPress's REST API, use Norml WordPress
Copilot (`norml-wp-manager`).

## How it works

1. **Install in the project folder.** Run the install command from the target theme
   project for a project-local skill in Claude Code, Codex or Gemini CLI.
2. **Choose the starting point.** Local-only onboarding verifies Local, the theme
   and local WordPress operations. Remote onboarding verifies GitHub, SSH and WP-CLI.
3. **Record the boundary.** Local-only records say `stage: local-only` and disable
   deployment. The remote scanner produces the full architecture dossier.
4. **Build and verify.** Preserve the reference, map pages and editable fields, then
   build a separate theme. Test frontend appearance and editing in WP Admin.
5. **Connect before launch.** Complete hosting onboarding, then prepare the theme,
   content/database, uploads and plugins. A theme-only deploy cannot move a whole site.
6. **Ship through gates.** Use the documented QA, confirmation and backup checks.
   Verify the hosted preview before an approved domain switch.
7. **Write back.** Keep decisions and completed work in the project layer for the
   next session.

## A local migration run

1. Install [Local](https://localwp.com/), create and start a new WordPress site,
   then open its theme folder in your terminal agent.
2. Capture the source with [Mirror Website][mirror]. Keep the capture unchanged in
   a separate folder/theme or Local site.
3. Ask Advanced to use local-only mode, inspect the reference and propose editable
   pages, collections, blocks and menus before building.
4. Verify every agreed page on desktop/mobile and edit text, images and repeated
   items in WP Admin. Reconnect forms, bookings or commerce explicitly.
5. Once local acceptance passes, complete hosting onboarding and the full-site launch
   checks in the [migration recipe](development-guides/squarespace-to-wordpress.md).

---

## Project documentation

The tree below describes hosting-connected onboarding. A local-only project starts
with `CLAUDE.md`, `capabilities.md`, `architecture.md`, `ci-cd.md` and
`changelog/daily.md`, written from local evidence with remote operations disabled.

```text
{theme-root}/.claude/
├── CLAUDE.md                  # durable project decisions
├── capabilities.md           # generated operating boundary
├── architecture.md           # generated summary and read order
├── ci-cd.md                  # durable deployment contract
├── changelog/                # durable work history
├── docs/                     # generated read-only architecture snapshot
│   ├── 01-infrastructure.md
│   ├── 02-application.md
│   ├── 03-theme-architecture.md
│   ├── 04-content-structure.md
│   └── 05-issues.md
└── skills/                   # project-specific extensions
```

Generated files can be replaced by a rescan. Durable decisions belong in
`CLAUDE.md`; durable history belongs in `changelog/`. Review `.claude/` before committing;
it must contain project knowledge, not secrets or private machine paths.

## Inside the skill

| Path | Role |
|---|---|
| `SKILL.md` | CLI development boundary, project modes, onboarding gates, and delivery workflow. |
| `onboarding.md` | Required GitHub, SSH, WP-CLI and scanner sequence for remote work. |
| `scripts/` | Cross-platform setup, architecture scans, sync, SSH checks and deployment. |
| `development-guides/` | Local-only migration, conventions, Git workflow, QA and safety. |
| `templates/` | Project capabilities, architecture, CI/CD, changelog and workflow contracts. |
| `install.md` | Supported CLI runtimes, prerequisites, first run, and credential rules. |

This is the installed `norml-wp-developer/` source. It stays separate from the
theme-local `.claude/` project record above, which Advanced generates and commits
with the connected theme.

## Say this to the Copilot

| Need | Example request |
|---|---|
| Start a migration | *"Use WordPress Copilot Advanced in local-only mode."* |
| Make editing real | *"Verify I can edit this site's text, images and navigation in WordPress."* |
| Connect hosting | *"My local site is approved. Run hosting-connected onboarding."* |
| First connection | “Set up this project for Norml WordPress Copilot Advanced.” |
| Explain the project | “Explain this architecture and the limits in capabilities.md.” |
| Build within the theme | “Add a testimonial ACF block following the existing component system.” |
| Implement structure | “Build a case-study CPT with its archive and single templates.” |
| Refresh evidence | “Rescan the WordPress and theme architecture.” |
| Stage a release | “Ship this branch to staging and run the documented QA gate.” |
| Promote | “Promote the verified staging release to production.” |

## Requirements

- Claude Code, Codex, or Gemini CLI with terminal and filesystem access.
- Local theme and a running, verified local WordPress environment.
- Local Git for the theme; GitHub is not required during a local-only build.
- For remote work: authenticated GitHub origin, production SSH, remote WP-CLI in
  the exact WordPress root, and a declared CI/CD and backup strategy.

Claude Desktop / Cowork is not supported by Advanced.

## Credential safety

- GitHub authentication stays in GitHub CLI, SSH, or the OS credential store.
- SSH private keys stay under `~/.ssh/`; passphrases stay in ssh-agent and the OS
  secret store.
- Per-machine config contains connection metadata only.
- `.claude/`, Git commits, workflow files, command arguments, and chat never contain
  tokens, passwords, private keys, or database credentials.

## Safety boundary

Read-only inspection runs directly. Local writes and Git state changes require
confirmation. Staging deploys require confirmation and QA. Every production write
requires explicit confirmation plus a verified backup acknowledgement. A direct
production edit is elevated, logged as `[DIRECT-PROD]`, and must be mirrored into
GitHub immediately.

## Where it sits

- **Norml WordPress Copilot** — REST/API content and administration; works in
  Desktop / Cowork and terminal runtimes; stores a local site dossier.
- **Norml WordPress Copilot Advanced** — CLI development and deployment; requires
  verified local WordPress first, then GitHub + SSH + WP-CLI for remote work;
  stores project docs in the theme repo.

## What changed in 1.3.0

- Added Squarespace capture and HTML mockup rebuilding in verified local-only mode.
- Deferred GitHub and hosting requirements until remote onboarding.
- Required editable WordPress acceptance and full-site launch checks for migrations.

## What changed in 1.2.1

- Renamed the public repository to `norml-wordpress-copilot-advanced` while
  retaining the installed `norml-wp-developer` slug for compatibility.
- Renamed the bundled source folder from `references/` to the descriptive
  `development-guides/` path and updated its links.
- Kept runtime behavior, theme-local project records, configuration paths, and
  credential references unchanged.

## What changed in 1.2.0

- Added the public Advanced product title while retaining the installed slug.
- Made the CLI-only boundary and GitHub requirement explicit.
- Added generated `capabilities.md` and `architecture.md` templates.
- Added real macOS/Linux and Windows read-only architecture scanners.
- Made the first GitHub + SSH + WP-CLI verification and architecture scan required
  during onboarding.
- Added exact installed-package path/role documentation, kept separate from the
  generated theme-local project record.

---

[mirror]: https://norml.studio/skills/mirror-website

_Covers SKILL.md v1.3.0 | Last changelog entry: v1.3.0 | Generated: 2026-09-09. If
the skill behaves differently, trust `SKILL.md` and regenerate this guide._
