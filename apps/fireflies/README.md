# Fireflies policies

Reusable DTwo policies for the Fireflies.ai remote MCP server (`https://api.fireflies.ai/mcp`). The server reads meeting transcripts, summaries and analytics, and can also share meetings, change access, rename and move meetings, and create soundbites. Meeting recordings are often the most sensitive record of a call, so the main risk is the agent sharing them outside the company.

## Available policies

| Policy | Direction | Purpose | Framework bundles |
| ------ | --------- | ------- | ----------------- |
| [guard-external-sharing](./guard-external-sharing/policy.md) | ingress | Deny `fireflies_share_meeting` when any recipient is outside the corporate-domain allowlist; internal sharing and revokes pass. | productivity-stack-ms365, productivity-stack-google |

## Tool naming on the DTwo gateway

Fireflies prefixes its own tools with `fireflies_`, and DTwo adds the gateway's server name and turns underscores into hyphens, so `fireflies_share_meeting` arrives as e.g. `fireflies-fireflies-share-meeting`. Policies here fold underscores and hyphens together and match on the end of the name.

## Contributing

To add a policy here, create `apps/<app>/<policy-slug>/` with `policy.md` and `tests.yaml`, add a row to the table above, and run `pnpm manifest` from the repo root. See [CONTRIBUTING.md](../../CONTRIBUTING.md) for the full process.
