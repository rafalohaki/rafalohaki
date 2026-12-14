# rafalohaki

GitHub profile README repository: renders a personal metrics SVG (github-metrics.svg) via a scheduled Actions workflow and embeds it in README.md.

## Stack
- GitHub Actions with lowlighter/metrics@latest; no application code

## Notes
- .github/workflows/Metrics.yml runs hourly (cron "0 * * * *"), on push to master/main, and via workflow_dispatch; it commits the SVG using GITHUB_TOKEN (permissions: contents: write)
- The stored METRICS_TOKEN PAT expired (HTTP 401) — the workflow now uses secrets.GITHUB_TOKEN; do not add an `id:` to the metrics step (breaks image resolution)
