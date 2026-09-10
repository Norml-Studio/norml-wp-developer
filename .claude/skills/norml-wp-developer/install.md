# Install Norml WordPress Copilot Advanced

**Start locally or connect hosting.** For a Squarespace mirror or HTML mockup, use
[local-only migration](development-guides/squarespace-to-wordpress.md): verify Local,
map editable content and build a separate theme. GitHub and hosting can come later.
Remote work requires full [hosting onboarding](onboarding.md).

Public product name: **Norml WordPress Copilot Advanced**. Installed skill:
`norml-wp-developer`.

Repository: `normlstudio/norml-wordpress-copilot-advanced`. The installed slug
remains `norml-wp-developer` for compatibility with existing installations and
project state.

## CLI only

Install this skill in Claude Code, Codex, or Gemini CLI. It requires local
filesystem access and Git. GitHub, SSH and remote WP-CLI are required for remote work. Do not upload it to Claude
Desktop / Cowork; use Norml WordPress Copilot (`norml-wp-manager`) there.

## Install

Run the command from the target project folder, normally the WordPress theme root.
This is a project-local install. Start your terminal agent from the same project.

### Claude Code

```bash
npx skills@latest add normlstudio/norml-wordpress-copilot-advanced --skill=norml-wp-developer -a claude-code
```

### Codex

```bash
npx skills@latest add normlstudio/norml-wordpress-copilot-advanced --skill=norml-wp-developer -a codex
```

### Gemini CLI

```bash
npx skills@latest add normlstudio/norml-wordpress-copilot-advanced --skill=norml-wp-developer -a gemini-cli
```

Restart the runtime if it does not discover the skill immediately.

## Prepare the project

1. Start the local WordPress environment.
2. Open a terminal in the theme root—the folder containing `style.css`.
3. Confirm Git is installed. For a local-only build, hosting and GitHub can wait.

## Start locally without hosting

For a Squarespace capture or HTML mockup, say:

> Use WordPress Copilot Advanced in local-only mode. Inspect my Local site and this
> mirror, propose the editable WordPress structure, then rebuild the agreed pages.

Follow the [migration recipe](development-guides/squarespace-to-wordpress.md).
The agent verifies Local and its WordPress/theme paths, creates a local Git repository
if needed, and records `stage: local-only`. Remote operations remain disabled.
The hosting setup and architecture scanner scripts are not used in this mode.

Keep the mirror unchanged and build in a separate theme. Verify that intended text,
images, menus and repeated content can be changed in WP Admin and on the frontend.

## Connect hosting when ready

Before remote work, confirm the theme can connect to an authorized GitHub repository,
you can add an SSH public key to the hosting account, and the exact remote WordPress
root can run WP-CLI. Then complete hosting onboarding.

## Run hosting onboarding

Say:

> Set up this project for Norml WordPress Copilot Advanced.

The skill follows [`onboarding.md`](onboarding.md). Hosting onboarding does not
finish until it has:

- connected and read-verified the GitHub origin;
- connected production SSH;
- verified remote WP-CLI in the exact WordPress root;
- created the theme-local `.claude/` project layer;
- generated `.claude/capabilities.md`, `.claude/architecture.md`, and the detailed
  architecture snapshot.

## Verify

After either onboarding route, ask:

> Explain this project and show me the boundaries in capabilities.md.

Check local Git state with `git status --short`. After hosting onboarding,
use `git remote -v` to check the connected GitHub origin.

The generated `.claude/` files should be reviewed and committed with the theme.
Connection metadata and secrets remain outside the repository.

## Launch the whole site

Initial migration needs the WordPress content/database, uploads and required plugins
as well as the theme. Follow the migration recipe's host-specific transfer and QA
steps. Preview on the host before approving the domain switch; preserve email DNS
records and keep Squarespace available until launch verification passes.

## Credential rules

- GitHub authentication uses GitHub CLI or SSH/OS-managed credentials.
- Hosting authentication uses an SSH key and ssh-agent.
- Never put tokens, passphrases, private keys, database credentials, or hosting
  passwords in chat, project config, `.claude/`, commits, or workflow files.
- GitHub Actions secrets are configured in GitHub, not written into the repo.

## Updating

Re-run the same install command from the same project folder to obtain a newer
package through the Skills CLI.
Skill updates do not overwrite a project's theme-local `.claude/` layer. Run the
architecture scanner when the new version changes the generated documentation
contract.

## Install from the website ZIP

Download the skill ZIP from its Norml Studio page and extract the single `norml-wp-developer` folder. For a project-local install, place it under `.claude/skills/` for Claude Code, `.agents/skills/` for Codex, or `.gemini/skills/` for Gemini CLI, inside the target project. Open your terminal agent from that project and restart it if needed. This remains a terminal workflow; do not upload the ZIP into Desktop/Cowork.
