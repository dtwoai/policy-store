# Klaviyo policies

Reusable Dtwo policies for Klaviyo's remote MCP server. Klaviyo runs email and SMS marketing for a brand, and its MCP server exposes over 300 tools: campaigns, flows, lists and segments, profiles and consent, templates, forms, coupons, catalogs, sending domains and reporting. Its risk profile is dominated by *sends that reach customers* (a campaign send or a live flow emails everyone in the audience and can't be recalled), *consent* (suppressions and unsubscribes are legal records), *audience changes at scale* (one call can import 10,000 profiles), and *destructive operations* (deleting a flow, list or segment, or merging profiles, can't be undone).

## Available policies

| Policy | Direction | Purpose | Framework bundles |
| ------ | --------- | ------- | ----------------- |
| [require-human-send](./require-human-send/policy.md) | ingress | Deny sending or scheduling campaigns and turning flows live; test sends only to company domains. | marketing-stack |
| [protect-consent](./protect-consent/policy.md) | ingress | Deny bulk suppress/unsuppress, subscribe/unsubscribe tools, and profile writes that carry `subscriptions`. | marketing-stack |
| [cap-audience-changes](./cap-audience-changes/policy.md) | ingress | Deny list adds/removes and profile imports over 100 profiles per call. | marketing-stack |
| [freeze-destructive-ops](./freeze-destructive-ops/policy.md) | ingress | Deny every delete tool, `merge_profiles`, `request_profile_deletion` and `cancel_campaign_send`. | marketing-stack |
| [forms-draft-only](./forms-draft-only/policy.md) | ingress | Deny `publish_form`; building and editing forms passes. | marketing-stack |
| [lock-sending-infrastructure](./lock-sending-infrastructure/policy.md) | ingress | Deny changes to sending domains, SMS senders and the default sender, and reads of customer-agent secrets. | marketing-stack |
| [cap-profile-export](./cap-profile-export/policy.md) | ingress | Clamp profile-read `page_size` (transform) and deny bulk export downloads. | marketing-stack |

## Tool naming on the Dtwo gateway

Dtwo prefixes tool names with the MCP server name configured on the gateway, and Klaviyo's tools surface in kebab-case: a server registered as `klaviyo` exposes `klaviyo-send-campaign`, `klaviyo-bulk-import-profiles` and so on. Klaviyo's own docs use snake_case (`send_campaign`). These policies lowercase the name, normalize `-` to `_`, scope to names starting with `klaviyo` (so a server registered as `klaviyo2` also matches), and match tools by suffix. Always confirm the exact tool names your gateway sends before deploying.

## Contributing

To add a Klaviyo policy:

1. Create `apps/klaviyo/<policy-slug>/` with `policy.md` and a `tests.yaml` test file.
2. Add a row to the table above.
3. Declare `apps: ["klaviyo"]` in the policy frontmatter, plus any industry / bundle slugs that apply.
4. If the policy fits an industry or bundle, link to it from the matching landing page.
5. Run `pnpm manifest` from the repo root.

See [CONTRIBUTING.md](../../CONTRIBUTING.md) for the full process.
