# claude-skill-icims-jobs-api

A [Claude and agent skill](https://agentskills.io/specification) for iCIMS job data, powered by the [iCIMS Careers API](https://apify.com/johnvc/icims-careers-api?fpr=9n7kx3&fp_sid=skillrepo) on Apify. Installs in Claude Code, Cursor, and other skills-compatible agents.

## What it does

Pull live job postings from any iCIMS career site. A career-site URL or a plain company name in, structured jobs out, covering both public iCIMS surfaces.

## Install

```bash
npx skills add johnisanerd/claude-skill-icims-jobs-api
```

The skill lives in the `apify-icims-jobs-api/` folder. You can also copy that folder straight into your agent's skills directory.

## Powered by

- Actor: [iCIMS Careers API](https://apify.com/johnvc/icims-careers-api?fpr=9n7kx3&fp_sid=skillrepo) (pay per event, MCP-ready)
- Companion skill: [claude-skill-icims-job-monitor](https://github.com/johnisanerd/claude-skill-icims-job-monitor)

## License

MIT
