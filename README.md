# Roled

Building reliable web platforms with Drupal, WordPress, APIs and AI, with a focus on performance, maintainability and systems designed to grow.

[roled.co.uk](https://roled.co.uk/)

## Open-source projects

| Project | What it is |
|---|---|
| [drupal-lando-starter](https://github.com/roled-uk/drupal-lando-starter) | A Drupal 11 starter that installs itself from exported configuration on the first `lando start`, with MailHog, a hardened `.htaccess` and Playwright smoke tests |
| [drupal-recipes](https://github.com/roled-uk/drupal-recipes) | Composable Drupal 11 recipes for SEO, a blog, FAQs and production settings, each applied and checked in CI |
| [drupal11-examples](https://github.com/roled-uk/drupal11-examples) | Small, tested examples of modern Drupal 11: attribute hooks, a field formatter, a `#config_target` settings form and a block plugin |
| [drupal-playwright-checks](https://github.com/roled-uk/drupal-playwright-checks) | A Playwright kit that checks any Drupal site for broken pages, exposed admin paths, accessibility, links, SEO and mobile layout |
| [site-health-check](https://github.com/roled-uk/site-health-check) | A dependency-free Node.js CLI that checks certificates, redirects, security headers, robots.txt and sitemaps |
| [website-health-report-action](https://github.com/roled-uk/website-health-report-action) | A GitHub Action that runs those checks on a schedule and writes a report to the job summary |
| [drupal-update-report-action](https://github.com/roled-uk/drupal-update-report-action) | A GitHub Action and CLI that reads `composer.lock` and flags Drupal security updates, unsupported modules and outdated releases |
| [drupal-config-review-action](https://github.com/roled-uk/drupal-config-review-action) | A GitHub Action that summarises Drupal configuration changes in pull requests in plain English and flags risky ones |
| [redirect-map-check](https://github.com/roled-uk/redirect-map-check) | A CLI that checks a site migration's redirect map: wrong destinations, loops, temporary redirects and long chains |
| [sitemap-to-llms-txt](https://github.com/roled-uk/sitemap-to-llms-txt) | Builds an `llms.txt` file for any website from its sitemap, so AI tools can find its key pages |
| [image-alt-audit](https://github.com/roled-uk/image-alt-audit) | Audits a website's images for missing and unhelpful alt text, page by page |
| [drupal-patch-audit](https://github.com/roled-uk/drupal-patch-audit) | Checks each Composer patch's Drupal.org issue and flags patches that are fixed upstream or closed, so they can be removed |
| [cookie-consent-scan](https://github.com/roled-uk/cookie-consent-scan) | Opens a site in a real browser and lists the cookies and trackers it sets before the visitor gives consent |
| [domain-expiry-check](https://github.com/roled-uk/domain-expiry-check) | A GitHub Action and CLI that checks domain expiry dates through RDAP and warns before they lapse |
| [security-txt-check](https://github.com/roled-uk/security-txt-check) | Validates a site's `security.txt` against RFC 9116: contacts, expiry, location and format |
| [sensible-security-headers](https://github.com/roled-uk/sensible-security-headers) | A WordPress plugin that sends sensible HTTP security headers, with a settings page and Site Health check |
| [lando-drupal-tips](https://github.com/roled-uk/lando-drupal-tips) | A field guide to the Lando and Drupal gotchas that cost hours, each with its fix |
| [agent-workflow](https://github.com/roled-uk/agent-workflow) | A working method for AI coding agents: instructions, delegation briefs and project templates |

## How I work

- **Tested:** Unit, Kernel and Functional tests for Drupal code, and Playwright for user journeys.
- **Automated:** every repository runs its checks in GitHub Actions on each push, with weekly dependency updates.
- **Secure by default:** Drupal's permissions and access checks, hardened server configuration and private vulnerability reporting.
- **Documented:** clear READMEs, changelogs and contribution guides.

## Toolbox

Drupal 10 and 11 · PHP 8.3+ · Symfony · WordPress · Node.js · Playwright · Lando and Docker · MariaDB and PostgreSQL · GitHub Actions · AI coding agents
