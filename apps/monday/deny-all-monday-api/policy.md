---
name: "Block the monday all_monday_api Tool"
tags:
  - monday
  - deny-escape-hatches
  - ingress
publishedAt: 2026-12-03
description: |
  # monday / deny-all-monday-api

  **Direction:** ingress (`tool_pre_invoke`)
  **Default:** deny on match, allow otherwise
  **Package:** `monday.ingress.deny_all_monday_api`

  ## What it does

  Blocks monday.com's `all_monday_api` tool for every caller. Everything else passes through unchanged.

  `all_monday_api` runs any GraphQL query or mutation against the monday API. That makes it a way around every other monday policy: an agent blocked from `delete_item` can send the same deletion as raw GraphQL, and it can also change permissions, add guests or archive boards, none of which have their own tools. The other policies only work if this tool is closed.

  The tool is part of monday's dynamic API tools, which are off by default. On a server where they're off, this policy matches nothing and costs nothing; it starts doing its job the moment someone turns them on.

  The read-only helpers that come with it (`get_graphql_schema`, `get_type_details`) are not blocked.

  There is no group exemption. Work that needs raw API access belongs outside the agent path.

  ## Tool name matching

  Names are lowercased and hyphens are folded to underscores, then matched by suffix `all_monday_api`, so it matches as `monday-all-monday-api` or `monday-all_monday_api`.

  ## Examples

  ### Denied

  ```jsonc
  { "input": { "action": "tool_pre_invoke", "resource": { "name": "monday-all-monday-api", "type": "tool" },
    "payload": { "args": { "query": "mutation { delete_item (item_id: 123) { id } }" } } } }
  ```

  ### Allowed

  ```jsonc
  { "input": { "action": "tool_pre_invoke", "resource": { "name": "monday-get-board-items-by-name", "type": "tool" },
    "payload": { "args": { "boardId": 1, "term": "launch" } } } }
  ```

  ## Composition

  Attach alongside [`freeze-destructive-ops`](../freeze-destructive-ops/policy.md) and any other monday policy; without it they can be bypassed.

  ## Known limitations

  - **Other passthrough tools.** A different server or a renamed tool that runs raw GraphQL is not matched. Re-check the tool list when the server updates.

  > **Compliance note.** This policy supports alignment with the cited framework controls **on the MCP path only**. No policy or bundle makes an organization compliant with any framework; web-UI, native-API, and in-app access are outside the gateway's reach by design. Validate against your own compliance program before relying on it.
direction: ingress
apps:
  - monday
industries: []
bundles:
  - productivity-stack-ms365
  - productivity-stack-google
experimental: true
schemaVersion: 1.0.0
minimumGatewayVersion: 1.0.0b24
---

```rego
package monday.ingress.deny_all_monday_api

default allow := false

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

is_raw_api_tool if {
	endswith(tool_name, "all_monday_api")
}

allow if {
	not is_raw_api_tool
}

reason := "The all_monday_api tool is disabled: it can run any monday API change and would bypass the other monday policies. Use the specific monday tool for the task instead." if {
	is_raw_api_tool
}
```
