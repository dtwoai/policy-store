---
name: "Microsoft 365: Block Agent Posts to Company-Wide Teams Channels"
tags:
  - ms365
  - deny-company-wide-posts
  - announcements
  - team-chat
  - teams
  - ingress
publishedAt: 2026-12-03
description: |
  # ms365 / deny-company-wide-channel-posts

  **Direction:** ingress (`tool_pre_invoke`)
  **Default:** deny on match, allow otherwise
  **Package:** `ms365.ingress.deny_company_wide_channel_posts`

  ## What it does

  Stops the agent from posting in company-wide Microsoft Teams channels — an all-company team, an announcements channel, or any other team or channel you list. A post there reaches everyone at once, and an agent that's been prompt-injected or misread a request can embarrass the user in front of the whole company in one call.

  New posts (`send-channel-message`) and replies (`reply-to-channel-message`) are both blocked in the listed places. Every other team and channel, and all 1:1 and group chats, are unaffected.

  You can list two kinds of target:

  - **Whole teams** (`company_wide_team_ids`) — every channel in the team is blocked. Use this for an org-wide team like "All Company".
  - **Single channels** (`company_wide_channel_ids`) — only that channel is blocked. Use this for, say, the General channel of a large team while leaving its other channels open.

  Callers whose IdP `groups` claim contains the placeholder `teams-announcements` group are exempt. Missing identity fails closed.

  This is the Teams counterpart of [`slack/deny-company-wide-posts`](../../slack/deny-company-wide-posts/policy.md).

  ## Tool name matching

  Names are lowercased and underscores are folded to hyphens, then matched by suffix (`-send-channel-message`, `-reply-to-channel-message`). Tool names are from the `softeria/ms-365-mcp-server` inventory, observed live behind a gateway as `ms365-send-channel-message`.

  ## Argument shape

  Both tools take `teamId` and `channelId` as top-level path parameters. Values are trimmed and compared exactly. Teams channel IDs look like `19:abc123@thread.tacv2`; team IDs are GUIDs. Find them in Teams with **Get link to channel** / **Get link to team**, or with the `list-joined-teams` and `list-team-channels` tools.

  ## Examples

  ### Denied

  ```jsonc
  { "input": { "action": "tool_pre_invoke", "resource": { "name": "ms365-send-channel-message", "type": "tool" },
    "payload": { "args": { "teamId": "00000000-0000-0000-0000-00000000a11c", "channelId": "19:general@thread.tacv2",
      "body": { "body": { "contentType": "html", "content": "Big news!" } } } } } }
  ```

  ### Allowed

  ```jsonc
  { "input": { "action": "tool_pre_invoke", "resource": { "name": "ms365-send-channel-message", "type": "tool" },
    "payload": { "args": { "teamId": "00000000-0000-0000-0000-0000000team1", "channelId": "19:design@thread.tacv2",
      "body": { "body": { "contentType": "html", "content": "Notes from today" } } } } } }
  ```

  ## Composition

  Pair with [`deny-graph-batch`](../deny-graph-batch/policy.md): the raw Graph batch tool can post to a channel directly and would bypass this policy.

  ## Known limitations

  - **The lists must be filled in.** The gateway can't tell which teams or channels are company-wide. Replace the placeholder IDs at import time; a channel missing from both lists is not blocked.
  - **Missing IDs fail open.** A post with no `teamId`/`channelId` argument is not matched (Graph rejects it anyway).
  - **Editing an existing post** (`update-channel-message`) is not blocked.
  - **Group name is a placeholder** — replace `teams-announcements` with your IdP's group name at import time.

  > **Compliance note.** This policy supports alignment with the cited framework controls **on the MCP path only**. No policy or bundle makes an organization compliant with any framework; web-UI, native-API, and in-app access are outside the gateway's reach by design. Validate against your own compliance program before relying on it.
direction: ingress
apps:
  - ms365
industries: []
bundles:
  - productivity-stack-ms365
experimental: true
schemaVersion: 1.0.0
minimumGatewayVersion: 1.0.0b24
---

```rego
package ms365.ingress.deny_company_wide_channel_posts

default allow := false

# -----------------------------------------------------------------------------
# Company-wide targets — CURATE THESE LISTS at import time. Exact match after
# trimming. The entries below are placeholders.
# -----------------------------------------------------------------------------

# Every channel in these teams is blocked (e.g. an "All Company" team).
company_wide_team_ids := {
	"00000000-0000-0000-0000-00000000a11c", # placeholder — All Company team
}

# Only these channels are blocked (e.g. the General channel of a large team).
company_wide_channel_ids := {
	"19:announcements@thread.tacv2", # placeholder — #announcements
}

# Placeholder IdP group whose members may post to these channels.
announcements_group := "teams-announcements"

# Tool name, normalized: lowercased, whitespace-trimmed, with underscores folded to
# hyphens. The gateway converts the server's snake_case tool names to hyphens, so
# both spellings must match. A missing or non-string name resolves to "".
tool_name := replace(trim_space(lower(raw)), "_", "-") if {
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

post_tool_suffixes := {"-send-channel-message", "-reply-to-channel-message"}

is_post_tool if {
	some suffix in post_tool_suffixes
	endswith(tool_name, suffix)
}

arg_value(key) := v if {
	raw := object.get(args, key, "")
	is_string(raw)
	v := trim_space(raw)
	v != ""
}

targets_company_wide if {
	is_post_tool
	company_wide_team_ids[arg_value("teamId")]
}

targets_company_wide if {
	is_post_tool
	company_wide_channel_ids[arg_value("channelId")]
}

allow if {
	not targets_company_wide
}

allow if {
	targets_company_wide
	caller_in_group(announcements_group)
}

reason := "This is a company-wide Teams channel, so posts here reach everyone at once. Write the message out for the user and they can post it from Teams. If your role requires agent posts here, ask your InfoSec team for the teams-announcements group." if {
	targets_company_wide
	not caller_in_group(announcements_group)
}
```
