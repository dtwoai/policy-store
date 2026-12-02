---
name: HubSpot Landing Pages Draft-Only
tags:
  - hubspot
  - publication
  - deny-public-exposure
  - human-in-the-loop
  - governance
  - ingress
publishedAt: 2026-12-01
description: |
  # hubspot / landing-pages-draft-only

  **Direction:** ingress (`tool_pre_invoke`)
  **Default:** allow; deny on match
  **Package:** `hubspot.ingress.landing_pages_draft_only`

  ## What it does

  Lets the agent build and edit HubSpot landing pages as drafts, and keeps
  anything that changes the live website with a person. On
  `manage-landing-page`, only actions on the `draft_actions` list pass: the
  reads (`MODULES`, `TEMPLATES`, `FORMS`, `BRAND_KIT`, …), creating and
  cloning pages, templates and modules, and draft edits (`SET_MODULE_FIELDS`,
  `INSERT`, `MOVE`, `SET_METADATA`, …). Everything else is denied, including:

  - `PUBLISH` — puts the draft live.
  - `RESTORE_REVISION` — rolls the page back to an older version.
  - `UPDATE_CUSTOM_TEMPLATE` — the live page reflects the change immediately,
    with no publish step.
  - `UPDATE_MODULE` — every page that uses the custom module re-renders
    immediately.
  - any action HubSpot adds later, such as a scheduled publish, until it's
    reviewed and added to the list.

  A `BATCH` passes only when every operation in it is a draft action.
  `operationsJson` is read whether it arrives as a JSON string (the documented
  shape) or as an array. A missing or unreadable action, or a `BATCH` whose
  operations can't be read, is denied.

  ## Why ingress

  Once HubSpot publishes, visitors see the page. The action is in the request.

  ## How it matches

  The tool name is lowercased, `-` is normalized to `_`, and the policy matches
  the `manage_landing_page` suffix. The `action` argument is compared
  case-insensitively.

  ## Known limitations

  - **Template edits on unpublished pages are also blocked.** The policy can't
    tell whether a custom template is already in use on a live page, so
    `UPDATE_CUSTOM_TEMPLATE` is always denied. Creating a new template with
    `CREATE_CUSTOM_TEMPLATE` is allowed.
  - **Website pages and blog posts** use other tools and aren't covered.
  - **Experimental.** Built against the remote HubSpot MCP server's schema on a
    Dtwo gateway; not yet run end to end against a live portal.

  ## Changelog

  - **2026-12-01** — Switched from blocking four known live actions to
    allowing only known draft actions, so unknown actions are denied. A
    `BATCH` is now checked whether `operationsJson` is a string or an array,
    and denied when it can't be read.

  > **Compliance note.** This policy supports alignment with the cited framework controls **on the MCP path only**. No policy or bundle makes an organization compliant with any framework; web-UI, native-API, and in-app access are outside the gateway's reach by design. Validate against your own compliance program before relying on it.
direction: ingress
apps:
  - hubspot
industries: []
bundles:
  - marketing-stack
experimental: true
schemaVersion: 1.0.0
minimumGatewayVersion: 1.0.0b24
---

```rego
package hubspot.ingress.landing_pages_draft_only

default allow := true

_tool := replace(lower(object.get(object.get(input, "resource", {}), "name", "")), "-", "_")

_args := object.get(object.get(input, "payload", {}), "args", {})

_is_landing_page if endswith(_tool, "manage_landing_page")

# Actions that only read, or create and edit drafts. Anything else, including
# PUBLISH, RESTORE_REVISION, UPDATE_CUSTOM_TEMPLATE, UPDATE_MODULE and any
# action HubSpot adds later, is denied.
draft_actions := {
    "MODULES", "MODULE_TYPES", "MODULE_DEF", "MODULE_STYLES", "MODULE_GUIDE",
    "REVISIONS", "TEMPLATES", "FORMS", "BRAND_KIT", "LIST_CUSTOM_MODULES",
    "CREATE_FROM_TEMPLATE", "CREATE_CUSTOM_TEMPLATE", "CREATE_MODULE", "CLONE",
    "SET_MODULE_FIELDS", "SET_MODULE_STYLES", "SET_SECTION_STYLES",
    "INSERT", "REMOVE", "REMOVE_SECTION", "MOVE", "SET_METADATA",
}

_action_name(v) := upper(trim_space(v)) if is_string(v)

_top_action := _action_name(object.get(_args, "action", null))

# BATCH operations, sent as a JSON string (the documented shape) or as an array.
_batch_ops := ops if {
    raw := object.get(_args, "operationsJson", null)
    is_string(raw)
    json.is_valid(raw)
    ops := json.unmarshal(raw)
    is_array(ops)
}

_batch_ops := raw if {
    raw := object.get(_args, "operationsJson", null)
    is_array(raw)
}

_op_action(op) := a if {
    is_object(op)
    a := _action_name(object.get(op, "action", null))
}

_problems contains "the action is missing or unreadable" if {
    _is_landing_page
    not _top_action
}

_problems contains sprintf("%s isn't a draft action", [_top_action]) if {
    _is_landing_page
    _top_action != "BATCH"
    not draft_actions[_top_action]
}

_problems contains "the BATCH operations can't be read" if {
    _is_landing_page
    _top_action == "BATCH"
    not _batch_ops
}

_problems contains "a BATCH operation has no readable action" if {
    _is_landing_page
    _top_action == "BATCH"
    some op in _batch_ops
    not _op_action(op)
}

_problems contains sprintf("%s isn't a draft action", [a]) if {
    _is_landing_page
    _top_action == "BATCH"
    some op in _batch_ops
    a := _op_action(op)
    not draft_actions[a]
}

allow := false if count(_problems) > 0

reason := sprintf("Blocked: %s. The agent can read and edit landing page drafts; publishing and other changes to the live site are done by a person in HubSpot.", [concat("; ", sort([m | some m in _problems]))]) if count(_problems) > 0
```
