# Cost guardrails and error recovery

## Confirm live pricing before a batch

Never quote a price from memory. Read it:

```bash
apify actors info "johnvc/icims-careers-api" --json \
  --user-agent apify-awesome-skills/apify-icims-jobs-api \
  2>/dev/null
```

## Cap the spend on any run you are unsure about

`maxJobsPerSite` and `maxJobs` both default to 0, which means no limit. On a first run against an unknown employer, set them. A Fortune 500 tenant can carry thousands of live requisitions.

Thresholds worth honouring:

- Under about $5: proceed, mention the estimate.
- $5 to $20: warn the user first.
- Over $20: get explicit confirmation, and say the figure is approximate.

## The proxy is not free

`proxyConfiguration` is off by default and should stay off. iCIMS job pages are served uncompressed, so proxied fetches move onto a higher-priced charge event. Turn it on only after a run has actually returned `ip_gated`, and check whether it helped before scheduling it.

## Error rows are not free either

An `error` row still counts as a dataset item, and the run still pays its start charge. A watchlist full of dead tenants quietly costs money every run. Prune it.

## Error codes and what to do

| `error_code` | Meaning | Action |
|---|---|---|
| `invalid_url` | The input was not a usable career-site address | Fix the URL. Check the run input actually matches the schema field names. |
| `tenant_not_found` | The career site is gone | Employer retired or moved the site. Remove or update the entry. |
| `ip_gated` | The tenant restricts traffic by network | Try `proxyConfiguration`. Often an allowlist, so it may not clear. |
| `not_icims` | Real career site, different vendor | Route it to the right Actor. |
| `no_jobs_endpoint` | iCIMS-shaped domain with no readable jobs list | Try the employer's canonical career URL instead. |
| `http_error` / `network_error` | Transient upstream failure | Retry once before investigating. |
| `parse_error` | The page did not match the expected layout | Worth reporting; the employer may have customized their template. |

## Input-shape trap

The field is `startUrls`, plural, and it takes objects: `[{"url": "..."}]`. A run started through the API with an unknown key such as `startUrl` is not rejected. It runs with no career sites and returns a single `invalid_url` row, having still charged you for the start. Validate run inputs against the Actor's input schema before scheduling anything.

## Dedupe on `url`

`url` is canonical and slug-free, so it survives an employer editing a job title. Titles and slugged URLs do not, and keying on them mints duplicates.
