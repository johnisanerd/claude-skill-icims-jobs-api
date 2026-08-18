# Actor routing: which one for which job

| The user wants | Use |
|---|---|
| Every open job at a named employer on iCIMS | `johnvc/icims-careers-api` with `startUrls` or `companies` (this skill) |
| Only what changed since yesterday or last week | `johnvc/icims-careers-api` with `newerThan` (apify-icims-job-monitor skill) |
| Jobs from a Workday employer | `johnvc/workday-careers-api` |
| Jobs aggregated across the whole web | `johnvc/Google-Jobs-Scraper` |
| Firmographics about the hiring company | `johnvc/linkedin-company-api` or `johnvc/crunchbase-company-api` |

## Choosing between the two iCIMS modes

Full pull, then change feed. Run this skill once per employer to seed a store keyed on `url`, then hand the recurring work to the monitor skill. Running a full pull nightly is the expensive mistake this pair exists to prevent.

## Both public surfaces, one row shape

- **Classic portal:** `careers-{tenant}.icims.com`, and some employers on custom domains. Publishes a per-job change timestamp.
- **Modern career site:** hosted on the employer's own domain. Exposes its own jobs list with an update field.

You do not pick. The Actor probes the domain and routes itself, and both surfaces produce identical field names.
