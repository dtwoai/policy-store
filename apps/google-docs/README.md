# Google Docs policies

Reusable DTwo policies for Google Docs MCP servers: Google's official Docs MCP server (`read_doc`, `update_doc`) and the taylorwilsdon Workspace server. Documents are where meeting notes, HR write-ups and customer details end up, so the main risk is the agent reading personal data and passing it on.

## Available policies

| Policy | Direction | Purpose | Framework bundles |
| ------ | --------- | ------- | ----------------- |
| [redact-pii-egress](./redact-pii-egress/policy.md) | egress | Redact emails, SSNs, national IDs and phone numbers from document content the agent reads (transform-only). | productivity-stack-google |

## Tool naming on the DTwo gateway

DTwo prefixes tool names with the MCP server name configured on the gateway and turns the server's snake_case names into hyphens, so Google's `read_doc` arrives as e.g. `google-docs-read-doc`. Policies here fold underscores and hyphens together and match on the end of the name.

## Contributing

To add a policy here, create `apps/<app>/<policy-slug>/` with `policy.md` and `tests.yaml`, add a row to the table above, and run `pnpm manifest` from the repo root. See [CONTRIBUTING.md](../../CONTRIBUTING.md) for the full process.
