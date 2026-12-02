# Marketing Stack bundle

For marketing teams who want an AI assistant across their marketing tools: Apollo and Clay for prospecting and enrichment, HubSpot and Salesforce for the CRM, and Klaviyo for email and SMS. The agent can research accounts, build lists and segments, draft sequences, campaigns, landing pages and forms, and report on results. A person still sends email, enrolls contacts and turns sequences and flows on, publishes pages and forms, changes consent, and deletes records or changes them in bulk.

Each policy covers one MCP server, so you can attach only the ones for the tools you use. These policies act on agent traffic that flows through the gateway. Web-UI logins, native integrations, and in-app permissions are outside their reach by design.

## What this bundle covers

| Policy | App | Direction | Purpose |
|---|---|---|---|
| [guard-outreach](../../apps/apollo/guard-outreach/policy.md) | apollo | ingress | The agent can research in Apollo, create and update contacts, accounts, deals, tasks and labels, draft emails, log calls, and edit sequences while they're off. Every other write is blocked, including sending email, enrolling contacts, turning sequences on, deleting, bulk creates and purchases, and any new Apollo write tool. |
| [cap-search](../../apps/apollo/cap-search/policy.md) | apollo | ingress | Trims every Apollo search to 50 results per page. Transform-only. |
| [cap-enrichment](../../apps/clay/cap-enrichment/policy.md) | clay | ingress | Caps each Clay enrichment call at 50 records and 5 data points, so one prompt can't burn the team's credits. |
| [subroutine-allowlist](../../apps/clay/subroutine-allowlist/policy.md) | clay | ingress | Only Clay's built-in enrichment functions can run. Custom functions, which can push data into the CRM behind the CRM policies' back, are blocked. |
| [cap-bulk-export](../../apps/hubspot/cap-bulk-export/policy.md) | hubspot | ingress | Caps HubSpot reads at 200 records per call (50 for free-text search). Transform-only. |
| [protect-lifecycle-stage](../../apps/hubspot/protect-lifecycle-stage/policy.md) | hubspot | ingress | The agent can't set or change a contact's lifecycle stage, which drives lead routing and automation. |
| [cap-batch-writes](../../apps/hubspot/cap-batch-writes/policy.md) | hubspot | ingress | At most 10 HubSpot records created or updated per call. |
| [landing-pages-draft-only](../../apps/hubspot/landing-pages-draft-only/policy.md) | hubspot | ingress | The agent builds landing page drafts; publishing and other changes to the live site are blocked. |
| [cap-bulk-export](../../apps/salesforce/cap-bulk-export/policy.md) | salesforce | ingress | Requires a `LIMIT` of 200 or less on SOQL and 50 or less on SOSL search. |
| [protect-lead-fields](../../apps/salesforce/protect-lead-fields/policy.md) | salesforce | ingress | Lead owner, status, source, email and email opt-out can't be changed. |
| [protect-contact-fields](../../apps/salesforce/protect-contact-fields/policy.md) | salesforce | ingress | Contact ownership, PII, name and consent flags can't be changed. |
| [freeze-record-deletes](../../apps/salesforce/freeze-record-deletes/policy.md) | salesforce | ingress | Salesforce deletes are reserved for an `sf-admins` IdP group. |
| [require-human-send](../../apps/klaviyo/require-human-send/policy.md) | klaviyo | ingress | Sending or scheduling a campaign, or turning a flow live, is blocked. Test sends go only to company addresses. |
| [protect-consent](../../apps/klaviyo/protect-consent/policy.md) | klaviyo | ingress | Suppressions, unsubscribes and marketing consent can only be changed by a person. |
| [cap-audience-changes](../../apps/klaviyo/cap-audience-changes/policy.md) | klaviyo | ingress | At most 100 profiles per list change or import. |
| [freeze-destructive-ops](../../apps/klaviyo/freeze-destructive-ops/policy.md) | klaviyo | ingress | No deletes, profile merges, profile deletion requests, or cancelling a send in progress. |
| [forms-draft-only](../../apps/klaviyo/forms-draft-only/policy.md) | klaviyo | ingress | The agent builds forms; publishing them is blocked. |
| [lock-sending-infrastructure](../../apps/klaviyo/lock-sending-infrastructure/policy.md) | klaviyo | ingress | Sending domains, SMS senders, the default sender and customer-agent secrets are off limits. |
| [cap-profile-export](../../apps/klaviyo/cap-profile-export/policy.md) | klaviyo | ingress | Profile reads are paged, and bulk export downloads are blocked. |

Policy bodies live under [`apps/`](../../apps/); this page only links to them.

## How bundle membership works

Bundle membership is declared in each policy's `policy.md` frontmatter (the policy lists `marketing-stack` among its `bundles`). This page is a human-readable landing page; the generated `manifest.json` is the machine-readable source of truth.

## Before you attach it

- **Set your company domains** in `klaviyo/require-human-send` (`company_domains`, placeholder `example.com`), or every Klaviyo test send is denied.
- **Fill in the Clay allowlist** in `clay/subroutine-allowlist` with the function IDs your team uses.
- **Replace `sf-admins`** in `salesforce/freeze-record-deletes` with your IdP group, or leave it so nobody can delete through the agent.
- **Server name prefixes** (`apollo`, `clay`, `hubspot`, `salesforce`, `klaviyo`) are defaults. Change them if your gateway registers a server under another name.

## What's intentionally not in the bundle

- **`apollo/read-only`.** It blocks the drafting `apollo/guard-outreach` allows. Use one or the other.
- **PII redaction** (`hubspot/redact-pii`, `salesforce/redact-pii`). Prospecting needs emails and phone numbers. Add them if your team doesn't.
- **Per-session limits.** Every policy checks each call on its own. Many small calls can still add up; Clay and Apollo credit budgets and the gateway audit log cover that.

---

> **Compliance note.** This policy supports alignment with the cited framework controls **on the MCP path only**. No policy or bundle makes an organization compliant with any framework; web-UI, native-API, and in-app access are outside the gateway's reach by design. Validate against your own compliance program before relying on it.
