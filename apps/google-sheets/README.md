# Google Sheets policies

Reusable DTwo policies for Google Sheets MCP servers: Google's official Sheets MCP server (`get_values`, `get_spreadsheet`, `update_values` and others) and the taylorwilsdon Workspace server. Spreadsheets hold contact lists, payroll and customer records, so the main risk is the agent reading personal data in bulk.

## Available policies

| Policy | Direction | Purpose | Framework bundles |
| ------ | --------- | ------- | ----------------- |
| [redact-pii-egress](./redact-pii-egress/policy.md) | egress | Redact emails, SSNs, national IDs and phone numbers from cell values the agent reads (transform-only). | productivity-stack-google |

## Tool naming on the DTwo gateway

DTwo prefixes tool names with the MCP server name configured on the gateway and turns the server's snake_case names into hyphens, so Google's `get_values` arrives as e.g. `sheets-get-values`. Policies here fold underscores and hyphens together and match on the end of the name.

## Contributing

To add a policy here, create `apps/<app>/<policy-slug>/` with `policy.md` and `tests.yaml`, add a row to the table above, and run `pnpm manifest` from the repo root. See [CONTRIBUTING.md](../../CONTRIBUTING.md) for the full process.
