# Productivity Stack Google Workspace bundle

For companies on Google Workspace who want an AI assistant across the tools everyone uses: Gmail, Google Drive, Docs, Sheets, Calendar, Slack, Asana, monday and Fireflies. The agent can read and summarize mail, draft replies, find and read files, check calendars and set up meetings, search Slack and post in team channels, manage tasks, and pull up meeting notes. A person still clears out mail, shares files outside the company, makes events public, posts in company-wide channels, deletes things, and changes who has access.

Each policy covers one MCP server, so you can attach only the ones for the tools you use. These policies act on agent traffic that flows through the gateway. Web-UI logins, native integrations, and in-app permissions are outside their reach by design.

For Microsoft 365, use [`productivity-stack-ms365`](../productivity-stack-ms365/README.md) instead. The Slack, Asana, monday and Fireflies policies are the same in both.

## What this bundle covers

| Policy | App | Direction | Purpose |
|---|---|---|---|
| [block-trash](../../apps/gmail/block-trash/policy.md) | gmail | ingress | No moving mail to the Trash, which Gmail empties after 30 days. Archiving still works. |
| [redact-pii-egress](../../apps/gmail/redact-pii-egress/policy.md) | gmail | egress | SSNs, card numbers, IBANs and phone numbers are redacted in email the agent reads. Transform-only. |
| [redact-pii-egress](../../apps/google-drive/redact-pii-egress/policy.md) | google-drive | egress | Emails, SSNs, national IDs and phone numbers are redacted in file content read through Drive. Transform-only. |
| [redact-pii-egress](../../apps/google-docs/redact-pii-egress/policy.md) | google-docs | egress | The same redaction for documents read through the Docs server. Transform-only. |
| [redact-pii-egress](../../apps/google-sheets/redact-pii-egress/policy.md) | google-sheets | egress | The same redaction for spreadsheets read through the Sheets server. Transform-only. |
| [freeze-destructive-events](../../apps/google-calendar/freeze-destructive-events/policy.md) | google-calendar | ingress | No deleting events or changing a whole recurring series at once. |
| [guard-public-exposure](../../apps/google-calendar/guard-public-exposure/policy.md) | google-calendar | ingress | No public events, and no giving guests rights to edit or invite others. |
| [redact-attendee-pii](../../apps/google-calendar/redact-attendee-pii/policy.md) | google-calendar | egress | Attendee details and meeting join links are redacted in calendar reads. Transform-only. |
| [deny-company-wide-posts](../../apps/slack/deny-company-wide-posts/policy.md) | slack | ingress | No posts in company-wide channels like `#general` or `#announcements`. Drafts still work. |
| [redact-sensitive-info](../../apps/slack/redact-sensitive-info/policy.md) | slack | ingress | Secrets and personal data in outgoing messages are replaced with `[REDACTED]` before they're posted. Transform-only. |
| [deny-channel-creation](../../apps/slack/deny-channel-creation/policy.md) | slack | ingress | The agent can't create Slack channels. |
| [freeze-destructive-ops](../../apps/asana/freeze-destructive-ops/policy.md) | asana | ingress | No deleting Asana tasks or records. |
| [cap-batch-mutation](../../apps/asana/cap-batch-mutation/policy.md) | asana | ingress | At most 10 Asana tasks created or updated per call. |
| [guard-access-changes](../../apps/asana/guard-access-changes/policy.md) | asana | ingress | No making projects public, changing access levels, or adding members or guests. |
| [freeze-destructive-ops](../../apps/monday/freeze-destructive-ops/policy.md) | monday | ingress | No deleting monday items or columns. |
| [deny-all-monday-api](../../apps/monday/deny-all-monday-api/policy.md) | monday | ingress | Blocks `all_monday_api`, which could get around every other monday policy. |
| [guard-external-sharing](../../apps/fireflies/guard-external-sharing/policy.md) | fireflies | ingress | Fireflies meetings can only be shared with company addresses. |

Policy bodies live under [`apps/`](../../apps/); this page only links to them.

## How bundle membership works

Bundle membership is declared in each policy's `policy.md` frontmatter (the policy lists `productivity-stack-google` among its `bundles`). This page is a human-readable landing page; the generated `manifest.json` is the machine-readable source of truth.

## Before you attach it

- **List your company-wide Slack channels** in `slack/deny-company-wide-posts` (`company_wide_channel_ids`), or nothing is blocked.
- **Set your company domains** in `fireflies/guard-external-sharing` (`allowed_domains`, placeholder `example.com`), or every share is denied.
- **Replace the placeholder IdP groups** (`slack-announcements`, `asana-admins`, `monday-admins`, `fireflies-external-share`) with yours, or leave them so nobody is exempt.
- **Check one Asana batch update** through the gateway before relying on `asana/cap-batch-mutation`. Asana doesn't document the batch argument name; the policy expects `tasks`, and if it's different every batch update is blocked.
- **Server name prefixes** don't matter: every policy matches on the end of the tool name.

## What's intentionally not in the bundle

- **Email sending and filters.** Google's Gmail MCP server can only draft, and has no filter tools, so there's nothing to block.
- **Drive deletes and sharing.** Google's Drive MCP server has no delete or sharing tools.
- **`gmail/mask-pan-egress`.** `gmail/redact-pii-egress` already redacts card numbers. Use one or the other.
- **Slack Connect and other people's DMs.** Slack's own server already refuses to post in Slack Connect channels, and it only returns conversations the user is in.
- **Granola.** Its MCP server is read-only, so there's nothing for a policy to block.
- **Per-session limits.** Every policy checks each call on its own; the gateway audit log covers patterns across calls.

---

> **Compliance note.** This policy supports alignment with the cited framework controls **on the MCP path only**. No policy or bundle makes an organization compliant with any framework; web-UI, native-API, and in-app access are outside the gateway's reach by design. Validate against your own compliance program before relying on it.
