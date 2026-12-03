---
name: "Block Asana Project Access and Membership Changes"
tags:
  - asana
  - guard-access-changes
  - access-control
  - sharing
  - ingress
publishedAt: 2026-12-03
description: |
  # asana / guard-access-changes

  **Direction:** ingress (`tool_pre_invoke`)
  **Default:** deny on match, allow otherwise
  **Package:** `asana.ingress.guard_access_changes`

  ## What it does

  Stops the agent from changing who can see or edit an Asana project. On the project tools (`update_project`, `create_project`, `create_project_from_template`) a call is denied when it:

  - makes the project public (a privacy setting containing `public`, or `public: true`),
  - changes default or minimum access levels,
  - adds or changes members, followers or role assignments.

  Adding a member is also how outside people become Asana guests, so this covers guest invitations on projects too.

  Everything else passes: renaming a project, changing dates or status, creating a project with no access settings, and all task work.

  Callers in the placeholder `asana-admins` IdP group are exempt. Missing identity fails closed.

  ## Tool name matching

  Names are lowercased and hyphens are folded to underscores, then matched by suffix, so the official V2 `update_project` matches as `asana-update-project` or `asana-update_project`. The interactive `*_preview` tools only show a preview and are not matched.

  ## Argument shape

  **Asana does not publish the V2 tools' argument names** — its reference page defers to `tools/list`. So instead of fixed paths, the policy walks every key in the arguments, at any depth, and normalizes each key (lowercase, `_` and `-` removed) before comparing:

  - Access keys (denied when present and non-empty): `members`, `add_members`, `followers`, `roles`, `requested_roles`, `default_access_level`, `default_access`, `minimum_access_level_for_customization`, `minimum_access_level_for_sharing`, `permissions`
  - `privacy_setting` (or `privacy`) whose value contains `public` — Asana's values are `public_to_workspace` and `private_to_team` / `private`
  - `public` set to `true`

  These are the names Asana's REST API uses for the same fields. A private privacy setting passes.

  ## Examples

  ### Denied

  ```jsonc
  { "input": { "action": "tool_pre_invoke", "resource": { "name": "asana-update-project", "type": "tool" },
    "payload": { "args": { "project": "1209", "privacy_setting": "public_to_workspace" } } } }
  ```

  ### Allowed

  ```jsonc
  { "input": { "action": "tool_pre_invoke", "resource": { "name": "asana-update-project", "type": "tool" },
    "payload": { "args": { "project": "1209", "due_on": "2026-12-31" } } } }
  ```

  ## Composition

  Pairs with [`freeze-destructive-ops`](../freeze-destructive-ops/policy.md) and [`cap-batch-mutation`](../cap-batch-mutation/policy.md). Asana's own server also asks for confirmation before adding members or making a project public; this policy makes that a hard stop instead of a prompt the agent can answer.

  ## Known limitations

  - **Argument names are inferred, not verified.** If the V2 server uses a key name not in the list above, the change passes. Check one call with the dump-input debug technique and extend `access_keys` if needed.
  - **Task followers are not covered.** Adding a follower to a task (`update_tasks`, `create_tasks`) can also invite a guest. Task followers are routine for internal collaboration, so they are out of scope here.
  - **Teams and workspaces** are not managed through the V2 MCP server and are not covered.
  - **Group name is a placeholder** — replace `asana-admins` with your IdP's group name at import time.

  > **Compliance note.** This policy supports alignment with the cited framework controls **on the MCP path only**. No policy or bundle makes an organization compliant with any framework; web-UI, native-API, and in-app access are outside the gateway's reach by design. Validate against your own compliance program before relying on it.
direction: ingress
apps:
  - asana
industries: []
bundles:
  - productivity-stack-ms365
  - productivity-stack-google
experimental: true
schemaVersion: 1.0.0
minimumGatewayVersion: 1.0.0b24
---

```rego
package asana.ingress.guard_access_changes

default allow := false

admin_group := "asana-admins"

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

project_tool_suffixes := {"update_project", "create_project", "create_project_from_template"}

is_project_tool if {
	some suffix in project_tool_suffixes
	endswith(tool_name, suffix)
}

# Argument keys are normalized: lowercased with "_" and "-" removed, so
# default_access_level, defaultAccessLevel and default-access-level all match.
norm_key(k) := replace(replace(lower(k), "_", ""), "-", "")

access_keys := {
	"members",
	"addmembers",
	"followers",
	"roles",
	"requestedroles",
	"defaultaccesslevel",
	"defaultaccess",
	"minimumaccesslevelforcustomization",
	"minimumaccesslevelforsharing",
	"permissions",
}

# Every (key, value) pair in the arguments, at any depth.
arg_pairs contains [norm_key(k), v] if {
	walk(args, [path, v])
	count(path) > 0
	k := path[count(path) - 1]
	is_string(k)
}

non_empty(v) if {
	v != null
	v != ""
	v != []
	v != {}
	v != false
}

changes_access if {
	some pair in arg_pairs
	access_keys[pair[0]]
	non_empty(pair[1])
}

changes_access if {
	some pair in arg_pairs
	pair[0] in {"privacysetting", "privacy"}
	is_string(pair[1])
	contains(lower(pair[1]), "public")
}

changes_access if {
	some pair in arg_pairs
	pair[0] == "public"
	pair[1] == true
}

blocked if {
	is_project_tool
	changes_access
}

allow if {
	not blocked
}

allow if {
	blocked
	caller_in_group(admin_group)
}

reason := "Changing who can see or edit an Asana project is not permitted through this gateway — that includes making it public, changing access levels, and adding members or guests. Make the other changes without the access settings, or ask the user to change access in Asana." if {
	blocked
	not caller_in_group(admin_group)
}
```
