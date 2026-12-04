# Productivity Stack MS365 bundle

For companies on Microsoft 365 who want an AI assistant across the tools everyone uses: Outlook, OneDrive, SharePoint, Teams, Slack, Asana, monday and Fireflies. The agent can read and summarize mail, draft replies, find files, check calendars and set up meetings, search Slack and Teams and post in team channels, manage tasks, and pull up meeting notes. A person still sends email, shares files outside the company, posts in company-wide channels, deletes things, and changes who has access.

Each policy covers one MCP server, so you can attach only the ones for the tools you use. These policies act on agent traffic that flows through the gateway. Web-UI logins, native integrations, and in-app permissions are outside their reach by design.

For Google Workspace, use [`productivity-stack-google`](../productivity-stack-google/README.md) instead. The Slack, Asana, monday and Fireflies policies are the same in both.

## What this bundle covers

| Policy | App | Direction | Purpose |
|---|---|---|---|
| [block-email-send](../../apps/ms365/block-email-send/policy.md) | ms365 | ingress | No sending, replying or forwarding email. The agent saves drafts and the user sends them. |
| [freeze-destructive-ops](../../apps/ms365/freeze-destructive-ops/policy.md) | ms365 | ingress | No deleting mail, files, events or other Microsoft 365 items. |
| [guard-share-links](../../apps/ms365/guard-share-links/policy.md) | ms365 | ingress | No sharing files outside the company. Anonymous view links become company-only links. |
| [guard-mailbox-persistence](../../apps/ms365/guard-mailbox-persistence/policy.md) | ms365 | ingress | No mail rules, mailbox settings changes, webhooks, or calendar sharing and delegates. |
| [freeze-identity-plane](../../apps/ms365/freeze-identity-plane/policy.md) | ms365 | ingress | No adding or removing group or team members or owners, and no creating or changing groups. |
| [deny-company-wide-channel-posts](../../apps/ms365/deny-company-wide-channel-posts/policy.md) | ms365 | ingress | No posts in company-wide Teams teams or channels. |
| [deny-channel-creation](../../apps/ms365/deny-channel-creation/policy.md) | ms365 | ingress | The agent can't create Teams channels. |
| [deny-graph-batch](../../apps/ms365/deny-graph-batch/policy.md) | ms365 | ingress | Blocks the raw Graph batch tool, which could get around the other Microsoft 365 policies. |
| [redact-pii-egress](../../apps/ms365/redact-pii-egress/policy.md) | ms365 | egress | SSNs, card numbers, IBANs and phone numbers are redacted in mail, Teams, OneNote, Excel and search results. Transform-only. |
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

Bundle membership is declared in each policy's `policy.md` frontmatter (the policy lists `productivity-stack-ms365` among its `bundles`). This page is a human-readable landing page; the generated `manifest.json` is the machine-readable source of truth.

## Before you attach it

- **Set your company domains** in `ms365/guard-share-links` (`allowed_recipient_domains`, placeholder `example.com`), or every sharing invitation is denied.
- **List your company-wide Teams teams and channels** in `ms365/deny-company-wide-channel-posts` (`company_wide_team_ids`, `company_wide_channel_ids`), or nothing is blocked.
- **List your company-wide Slack channels** in `slack/deny-company-wide-posts` (`company_wide_channel_ids`), or nothing is blocked.
- **Set your company domains** in `fireflies/guard-external-sharing` (`allowed_domains`, placeholder `example.com`), or every share is denied.
- **Replace the placeholder IdP groups** (`iam-admins`, `m365-admin`, `collab-admins`, `teams-announcements`, `slack-announcements`, `asana-admins`, `monday-admins`, `fireflies-external-share`) with yours, or leave them so nobody is exempt.
- **Check one Asana batch update** through the gateway before relying on `asana/cap-batch-mutation`. Asana doesn't document the batch argument name; the policy expects `tasks`, and if it's different every batch update is blocked.
- **Server name prefixes** don't matter: every policy matches on the end of the tool name.

## What's intentionally not in the bundle

- **`ms365/guard-external-send`.** It allows email to colleagues; `block-email-send` blocks all sending. Use one or the other.
- **File downloads.** `download-bytes` returns encoded file content that redaction can't read. Block it separately if that matters to you.
- **Slack Connect and other people's DMs.** Slack's own server already refuses to post in Slack Connect channels, and it only returns conversations the user is in.
- **Granola.** Its MCP server is read-only, so there's nothing for a policy to block.
- **Per-session limits.** Every policy checks each call on its own; the gateway audit log covers patterns across calls.

---

> **Compliance note.** This policy supports alignment with the cited framework controls **on the MCP path only**. No policy or bundle makes an organization compliant with any framework; web-UI, native-API, and in-app access are outside the gateway's reach by design. Validate against your own compliance program before relying on it.
