# GitHub Actions

Cron schedules in GitHub Actions are in **UTC**, not Europe/Berlin local time.
No workflow collects data at present.

| Workflow file | Trigger | What it does |
|---|---|---|
| `ci.yml` | pull request, push to `main` | Python suite, model tests, site and retention checks, browser checks |
| `deploy-pages.yml` | push to `main` touching `site/`, manual | validates and deploys the static site |
| `collect.yml`, `collect-frequent.yml`, `collect-hourly.yml`, `collect-daily.yml`, `collect-static.yml`, `daily-summary.yml` | manual only | stubs of the paused prototype; each prints why it is paused |
| `shadow-observe.yml`, `shadow-seal.yml` | cron in the file, manual | the suspended rehearsal; both are disabled in the repository's Actions settings |

The rehearsal and its suspension are described in
[ADR 0002](decisions/0002-shadow-period.md), section 5. What a workflow may write,
and where, is decided by [RETENTION.md](../RETENTION.md).
