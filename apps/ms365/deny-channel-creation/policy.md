---
name: "Microsoft 365: Deny Teams Channel Creation"
tags:
  - ms365
  - deny-channel-creation
  - teams
  - team-chat
  - ingress
publishedAt: 2026-12-03
description: |
  # ms365 / deny-channel-creation

  **Direction:** ingress (`tool_pre_invoke`)
  **Default:** deny on match, allow otherwise
  **Package:** `ms365.ingress.deny_channel_creation`

  ## What it does

  Stops the agent from creating Microsoft Teams channels. Channel sprawl is hard to clean up, a new channel can be shared or made private with members the agent picked, and creating spaces is a decision a person should make. Everything else passes through unchanged, including posting in existing channels and creating 1:1 or group chats.

  There is no group exemption. A person can create the channel in Teams.

  This is the Teams counterpart of [`slack/deny-channel-creation`](../../slack/deny-channel-creation/policy.md).

  ## Tool name matching

  Names are lowercased and underscores are folded to hyphens, then matched by suffix `-create-team-channel` (observed live as `ms365-create-team-channel`).

  ## Examples

  ### Denied

  ```jsonc
  { "input": { "action": "tool_pre_invoke", "resource": { "name": "ms365-create-team-channel", "type": "tool" },
    "payload": { "args": { "teamId": "00000000-0000-0000-0000-0000000team1", "body": { "displayName": "Q4 launch" } } } } }
  ```

  ### Allowed

  ```jsonc
  { "input": { "action": "tool_pre_invoke", "resource": { "name": "ms365-list-team-channels", "type": "tool" },
    "payload": { "args": { "teamId": "00000000-0000-0000-0000-0000000team1" } } } }
  ```

  ## Composition

  Pair with [`freeze-identity-plane`](../freeze-identity-plane/policy.md), which blocks creating groups (and so new teams) and changing team membership, and with [`deny-graph-batch`](../deny-graph-batch/policy.md).

  ## Known limitations

  - **Updating a channel** (`update-team-channel`) is not blocked.
  - **New tools.** A channel-creation tool whose name doesn't end in `-create-team-channel` passes through.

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
package ms365.ingress.deny_channel_creation

default allow := false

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

is_channel_creation if {
	endswith(tool_name, "-create-team-channel")
}

allow if {
	not is_channel_creation
}

reason := "Creating Teams channels is not permitted through this gateway. Ask the user to create the channel in Teams." if {
	is_channel_creation
}
```
