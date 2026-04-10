# beadedcloud Usage Reports

Monthly usage reports generated from PostHog analytics.

## How to regenerate

### 1. Authenticate PostHog MCP

In a Claude Code session, run the PostHog MCP authenticate flow. PostHog auth tokens persist, so you may only need to do this once.

### 2. Ask Claude to update the data

Open Claude Code in this repo and say:

> "Regenerate the usage report. Query PostHog for the last 30 days of events and update docs/reports/usage-report-template.html with fresh data, then export to PDF."

Claude will:
- Query all custom events (trends, top pages, demographics, retention, API breakdown)
- Update the numbers in the HTML template
- Run `node_modules/.bin/playwright pdf` to export
- Save the PDF to `~/Downloads/`

### 3. Manual PDF generation (if needed)

If you've already updated the HTML:

```bash
node_modules/.bin/playwright pdf \
  "file://$(pwd)/docs/reports/usage-report-template.html" \
  "$(pwd)/docs/reports/beadedcloud-usage-report-$(date +%Y-%m).pdf" \
  --wait-for-timeout 2000
```

## PostHog queries used

All queries target project `322200` (Default project). Key events:

| Event | What it measures |
|---|---|
| `csv_downloaded` | API data exports (resource_type, source, org, email) |
| `$pageview` | Page traffic (URL, country, state, browser, OS, device) |
| `search_performed` | Search usage (query via $current_url) |
| `login` | Auth frequency (user_email) |
| `site_viewed` | Site detail engagement |
| `cable_saved` / `cable_created` | Cable feature usage |
| `report_downloaded` | Report export feature |
| `$rageclick` | UX frustration signal |

## Files

- `usage-report-template.html` - The report HTML (edit data here to update)
- `README.md` - This file
- `beadedcloud-usage-report-YYYY-MM.pdf` - Generated PDFs (not committed, too large)

## Segmentation

The report separates two user populations:
- **beadedstream internal**: `@beadedstream.com` and `@beaded.cloud` emails
- **Customers**: all other authenticated users

## Known gaps to fix before next report

- [ ] `search_performed` event: `query` property is null -- fix event payload to capture search term directly
- [ ] SRK Consulting, BSNC, Arctic Village Gov have active API keys but no org assignment -- require org before key issuance
- [ ] Set up PostHog "test accounts" filter to exclude internal users from customer metrics
