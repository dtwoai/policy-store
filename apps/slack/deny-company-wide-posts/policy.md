---
name: "Slack: Block Agent Posts to Company-Wide Channels"
tags:
  - slack
  - deny-company-wide-posts
  - announcements
  - team-chat
  - ingress
publishedAt: 2026-12-03
description: |
  # slack / deny-company-wide-posts

  **Direction:** ingress (`tool_pre_invoke`)
  **Default:** deny on match, allow otherwise
  **Package:** `slack.ingress.deny_company_wide_posts`

  ## What it does

  Stops the agent from posting in company-wide channels — `#general`, `#announcements`, all-hands channels, and any other channel you list. A post there reaches everyone at once, and an agent that's been prompt-injected or misread a request can embarrass the user in front of the whole company in one call.

  Posting, scheduling a post and replying in a thread are all blocked for the listed channels. Drafts (`slack_send_message_draft`) still work, so the agent can write the post and the user sends it. Every other channel and DM is unaffected.

  Callers whose IdP `groups` claim contains the placeholder `slack-announcements` group are exempt. Missing identity fails closed: no subject, no claims, or no group means no exemption.

  ## Tool name matching

  Names are lowercased and hyphens are folded to underscores, then matched by suffix, so the official server's `slack_send_message` matches whether it arrives as `slack-slack-send-message` or `slack-slack_send_message`. The suffixes cover the three Slack MCP servers in real use:

  - `_send_message`, `_schedule_message` — official Slack MCP server
  - `_post_message`, `_reply_to_thread` — archived reference server
  - `_add_message` — korotovsky community server

  `slack_send_message_draft` ends in `_draft` and is not matched.

  ## Argument shape

  The destination is read from `args.channel_id`, with `args.channel` as a fallback. Non-string values are skipped and surrounding whitespace is trimmed before the exact match against `company_wide_channel_ids`.

  ## Examples

  ### Denied

  ```jsonc
  { "input": { "action": "tool_pre_invoke", "resource": { "name": "slack-slack-send-message", "type": "tool" },
    "payload": { "args": { "channel_id": "C0ALLHANDS1", "message": "Big news!" } } } }
  ```

  ### Allowed

  ```jsonc
  { "input": { "action": "tool_pre_invoke", "resource": { "name": "slack-slack-send-message", "type": "tool" },
    "payload": { "args": { "channel_id": "C0TEAM00001", "message": "Notes from today" } } } }
  ```

  ## Composition

  Built on the same pattern as [`guard-external-send`](../guard-external-send/policy.md), which covers Slack Connect channels. Slack's official server already refuses to post in Slack Connect channels; it does not stop posts to company-wide channels, which is what this policy is for.

  ## Known limitations

  - **The channel list must be filled in.** The gateway can't tell which channels are company-wide; the request only carries a channel ID. Replace the placeholder IDs in `company_wide_channel_ids` with your real ones at import time. A company-wide channel missing from the list is not blocked.
  - **korotovsky `#name` aliases** reach a channel without its ID appearing in the request. List the alias form (`#general`) alongside the ID, as the placeholder set does.
  - **Missing `channel_id` fails open.** A send with no `channel_id`/`channel` argument is not matched.
  - **Group name is a placeholder** — replace `slack-announcements` with your IdP's group name at import time.

  > **Compliance note.** This policy supports alignment with the cited framework controls **on the MCP path only**. No policy or bundle makes an organization compliant with any framework; web-UI, native-API, and in-app access are outside the gateway's reach by design. Validate against your own compliance program before relying on it.
direction: ingress
apps:
  - slack
industries: []
bundles:
  - productivity-stack-ms365
  - productivity-stack-google
experimental: true
schemaVersion: 1.0.0
minimumGatewayVersion: 1.0.0b24
---

```rego
package slack.ingress.deny_company_wide_posts

default allow := false

# -----------------------------------------------------------------------------
# Company-wide channels — CURATE THIS LIST at import time. Exact string match,
# so korotovsky #name aliases can be listed alongside C-prefixed channel IDs.
# The entries below are placeholders.
# -----------------------------------------------------------------------------
company_wide_channel_ids := {
	"C0ALLHANDS1",    # placeholder — e.g. #all-hands
	"C0ANNOUNCE1",    # placeholder — e.g. #announcements
	"#general",       # placeholder — korotovsky #name alias
	"#announcements", # placeholder — korotovsky #name alias
}

# Placeholder IdP group whose members may post to these channels.
announcements_group := "slack-announcements"

# Tool name, normalized: lowercased, whitespace-trimmed, with hyphens folded to
# underscores. The gateway converts the server's snake_case tool names to hyphens, so
# both spellings must match. A missing or non-string name resolves to "".
tool_name := replace(trim_space(lower(raw)), "-", "_") if {
	raw := object.get(object.get(input, "resource", {}), "name", "")
	is_string(raw)
}

tool_name := "" if {
	raw := object.get(object.get(input, "resource", {}), "name", "")
	not is_string(raw)
}

args := a if {
	a := object.get(object.get(input, "payload", {}), "args", {})
	is_object(a)
}

args := {} if {
	a := object.get(object.get(input, "payload", {}), "args", {})
	not is_object(a)
}

caller_in_group(group) if {
	claims := object.get(object.get(input, "subject", {}), "claims", {})
	groups := object.get(claims, "groups", [])
	is_array(groups)
	some g in groups
	g == group
}

send_tool_suffixes := {
	"_send_message",     # official: slack_send_message
	"_schedule_message", # official: slack_schedule_message
	"_post_message",     # archived reference server
	"_reply_to_thread",  # archived reference server
	"_add_message",      # korotovsky: conversations_add_message
}

is_send_tool if {
	some suffix in send_tool_suffixes
	endswith(tool_name, suffix)
}

destinations contains v if {
	some key in {"channel_id", "channel"}
	raw := object.get(args, key, "")
	is_string(raw)
	v := trim_space(raw)
	v != ""
}

targets_company_wide_channel if {
	is_send_tool
	some v in destinations
	company_wide_channel_ids[v]
}

allow if {
	not targets_company_wide_channel
}

allow if {
	targets_company_wide_channel
	caller_in_group(announcements_group)
}

reason := "This is a company-wide channel, so posts here reach everyone at once. Save the message as a draft instead and the user can post it from Slack. If your role requires agent posts here, ask your InfoSec team for the slack-announcements group." if {
	targets_company_wide_channel
	not caller_in_group(announcements_group)
}
```
