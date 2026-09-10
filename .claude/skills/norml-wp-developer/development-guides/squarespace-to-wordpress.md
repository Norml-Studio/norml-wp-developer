# Squarespace to editable WordPress

Use this recipe when the user asks to migrate from Squarespace, rebuild a website
mirror, or turn an HTML mockup into WordPress. Public name: WordPress Copilot Advanced;
installed name: `norml-wp-developer`. Basic WordPress Copilot is for REST content/admin
work and does not replace this theme-development workflow.

## 1. Create a local site

Download [Local](https://localwp.com/), install and open it. Choose Create a new site,
name the site, select the environment and create a WordPress administrator account.
Keep the password in the local app or a password manager, never in chat. Start the
site and use WP Admin to confirm WordPress opens. Local is a WordPress development
app; it does not import a Squarespace URL as an editable site.

Use Open Site Folder, then `app/public/wp-content/themes/`. Open the terminal-capable
AI in the destination theme folder. If there is no destination theme yet, scaffold
one there after choosing a theme mode; preserve the existing WordPress themes.
Use Local's Site Shell for WP-CLI so its PHP and database environment are configured.

## 2. Choose local-only onboarding

For a site with no hosting connection yet, explicitly choose **local-only**. Do not
run setup-macos.sh, setup-windows.ps1, or scrape-architecture scripts in this phase;
those scripts implement hosting-connected onboarding and require remote targets.

Verify the site URL resolves to the user's local environment, the WordPress root,
and destination theme directory. From Local's Site Shell inspect `wp core version`,
`wp option get home`, `wp theme list`, `wp plugin list`, and available post types.
Record observed results, not guessed capabilities. Initialize a local Git repository
in the theme if absent. No GitHub or hosting connection is required yet.

Create the theme's `.claude/CLAUDE.md`, `capabilities.md`, `architecture.md`,
`ci-cd.md`, and `changelog/daily.md`. Record `stage: local-only`, local URL, theme mode,
verified local operations, source capture location, page/data model and known gaps.
Set remote GitHub/SSH/WP-CLI/staging/production to **not configured** and deployment
to **disabled**. The local architecture can be written from local evidence; it must
not claim the hosting-connected scanner passed. Keep private paths in per-machine
notes where appropriate; never commit credentials or the WordPress database.

At each later local-only session verify these files and local targets again. If a
request involves any remote target, stop local-only execution and run the standard
`onboarding.md` hosting-connected sequence first. A local capability record never
satisfies production readiness, backup or SSH gates.

## 3. Preserve the source

Use [Mirror Website](https://norml.studio/skills/mirror-website) to capture the source.
Keep that reference unchanged in a separate folder/theme or a separate Local site.
Read its route list, content, asset map, screenshots and unresolved behavior report.
For a redesigned concept, the approved HTML mockup can also be the reference.
Do not copy a static wrapper and call it an editable migration.

## 4. Map and build

Before code, map every URL to a page, post, collection archive or single template.
Choose editable blocks and fields for sections, menus and repeated content. Keep
existing URLs where possible; record a redirect destination for every changed URL.
Match the approved reference before introducing design changes. Choose Sage or an
inherited theme deliberately; explain any paid plugin/license dependency before use.

Build a separate theme. Register repeatable collections and taxonomies where
appropriate, import authorized content, attach media to the WordPress library and
make the intended fields editable. Never place site-specific collection behavior
solely in a theme if it must survive a theme switch. Inspect user edits in WP Admin
and confirm text, images, menus and repeated items update on the frontend.

Forms, bookings, store checkout, memberships, search, gated pages and email delivery
need their own WordPress implementation or an explicitly approved service connection.
A public mirror cannot transfer private accounts, orders, subscriber lists or payment
records. Use supported exports/APIs with authorization, and retain a transfer checklist.

## 5. Verify locally

Compare every agreed page and key interaction on desktop and mobile. Check navigation,
forms in a safe test mode, galleries, media, search and editable fields. Inspect broken
assets and console errors. Audit titles, descriptions, headings, canonical URLs, internal
links, redirects and sitemap coverage. Keep local/staging search indexing disabled.
Document unresolved checks; do not call a partial transfer complete.

## 6. Connect hosting and launch

When local acceptance passes, run standard hosting-connected onboarding: GitHub,
SSH, exact remote WordPress root, remote WP-CLI, delivery strategy and backup evidence.
Recreate capabilities/architecture through the normal scanner. Hosts without the
required SSH/WP-CLI need a supported provider migration route; do not invent access
or claim Advanced's SSH deployment is available there.

Initial migration includes theme code, required plugins, uploads and the WordPress
content/database. A theme-only deployment omits the pages and content. Use the host's
supported full-site migration process or a separately reviewed file/database transfer.
Local Connect supports WP Engine and Flywheel; for other hosts follow the provider's
supported import/migration route. Never assume every host accepts a Local ZIP.

Preview on the host before switching DNS. Take and acknowledge a recoverable backup,
verify restoration, use a serialization-aware URL replacement with a dry run first,
and test HTTPS, media, permalinks, forms and email delivery. Get explicit approval for
the exact production change and domain switch. Preserve existing MX/email DNS records.
Only enable production indexing after the public domain serves the verified site.
Submit the final sitemap and verify redirects. Keep the old Squarespace site and domain
registration available until launch checks pass; domain transfer is a separate choice.

## Prompts

- "Use WordPress Copilot Advanced in local-only mode. Inspect my Local site and this
  mirror, propose the editable WordPress structure, then rebuild the agreed pages."
- "Verify I can edit this site's text, images, navigation and repeated content in WordPress."
- "My local site is approved. Run hosting-connected onboarding and prepare a full-site
  launch plan including content, uploads, plugins, redirects and backup verification."

## Sources

- [Local download](https://localwp.com/)
- [Local Connect](https://localwp.com/help-docs/local-features/local-connect/)
- [WordPress migration](https://developer.wordpress.org/advanced-administration/upgrade/migrating/)
- [WP-CLI serialization-aware search and replace](https://developer.wordpress.org/cli/commands/search-replace/)
