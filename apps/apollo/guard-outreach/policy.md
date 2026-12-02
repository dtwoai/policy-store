---
name: Apollo Guard Outreach
tags:
  - apollo
  - outreach
  - human-in-the-loop
  - access-control
  - governance
  - ingress
publishedAt: 2026-12-01
description: |
  # apollo / guard-outreach

  **Direction:** ingress (`tool_pre_invoke`)
  **Default:** allow reads; deny writes except a short list of drafting tools
  **Package:** `apollo.ingress.guard_outreach`

  ## What it does

  Lets marketers research prospects in Apollo and draft outreach, and keeps
  everything that reaches real people, spends money, or changes data in bulk
  with a person. It starts from the same rule as
  [`apollo/read-only`](../read-only/policy.md) and allows a short list of
  drafting tools on top.

  - **Reads pass.** Search, enrichment, lookups, analytics, and the Apollo
    AI-agent tools that only research or report.
  - **Writes are denied by default.** Any Apollo tool whose name contains a
    write verb (`create`, `update`, `upsert`, `add`, `remove`, `stop`,
    `delete`, `archive`, `merge`, `send`, `complete`, `skip`, `import`,
    `connect`, `purchase`, `manage`, `assign`, `enroll`, `approve`, `activate`,
    `mark`, `edit`, `install`) is blocked, so new write tools are blocked
    without an edit.
  - **These drafting tools are allowed:**
    - `contacts_create`, `contacts_update`, `accounts_create`,
      `accounts_update`, `deals_create`
    - `tasks_create`, `tasks_update`, `labels_create`
    - `emailer_messages_create` (creates a draft; sending is a separate tool)
    - `phone_calls_create` (logs a call)
    - `sequences_create` and `sequences_update`, only while the sequence is
      off: `active` must be the boolean `false`. On create it may also be left
      out, since a new sequence starts off. Any other value, including the
      string `"true"` or `"false"`, is denied.
  - **AI-agent tools that can change live data are denied:**
    `agent_workflow_automation`, `agent_fix_email_deliverability`,
    `agent_optimize_sequences`, `agent_draft_sequence_copy` and
    `agent_plan_gtm_campaign`. They take a free-text instruction and can apply
    the changes they propose, including turning a sequence on.

  Everything else that writes stays with a person: sending email, enrolling
  contacts, turning sequences on, deleting, merging, bulk creates and imports,
  buying mailboxes or domains, connecting mailboxes, and website-tracking
  changes.

  ## Why ingress

  An email, an enrollment, a delete or a purchase can't be taken back once
  Apollo has it. The tool name and the `active` argument are in the request.

  ## How it matches

  The tool name is lowercased, `-` is normalized to `_`, and a tool is in scope
  when the name starts with `apollo`. Write verbs are matched as whole words.
  The allowed drafting tools, the denied agent tools, and three read tools
  whose names contain a write verb (`apollo_emailer_messages_email_send_status`,
  `apollo_email_account_purchase_index`, `apollo_domain_purchase_index`) are
  matched by full tool name at the end of the name, after a `_`, so the policy
  works whatever server name the gateway puts in front.

  ## Composition

  Use this **instead of** `apollo/read-only`, not with it: read-only blocks the
  drafting tools this policy allows. Pairs with `apollo/cap-search`.

  ## Known limitations

  - **Editing a live sequence is blocked.** Apollo requires `sequences_update`
    to pass the sequence's current `active` value, so an update to a sequence
    that's on carries `active: true` and is denied.
  - **Agent task follow-ups.** Any `apollo_agent_*` tool can continue a task
    another one started, including approving a change it proposed (Apollo asks
    the user to confirm). The allowed read-style agent tools could in
    principle be used that way, and the gateway can't see what a follow-up
    instruction approves.
  - **Name-based detection.** A write tool whose name carries none of the
    verbs above would pass. Check the tool list on your gateway and add a verb
    if Apollo introduces one.
  - **Experimental.** Tool names were taken from the hosted Apollo server's
    `tools/list` on a Dtwo gateway; the policy hasn't been run end to end
    against a live Apollo account yet.

  ## Changelog

  - **2026-12-01** — Rebuilt on `apollo/read-only`'s verb rule with an allow
    list of drafting tools, replacing the earlier block list. Unknown write
    tools are now denied; the agent tools that can apply changes are denied;
    and a sequence write is allowed only when `active` is the boolean `false`.

  > **Compliance note.** This policy supports alignment with the cited framework controls **on the MCP path only**. No policy or bundle makes an organization compliant with any framework; web-UI, native-API, and in-app access are outside the gateway's reach by design. Validate against your own compliance program before relying on it.
direction: ingress
apps:
  - apollo
industries: []
bundles:
  - marketing-stack
experimental: true
schemaVersion: 1.0.0
minimumGatewayVersion: 1.0.0b24
---

```rego
package apollo.ingress.guard_outreach

default allow := true

_tool := replace(lower(object.get(object.get(input, "resource", {}), "name", "")), "-", "_")

_args := object.get(object.get(input, "payload", {}), "args", {})

_is_apollo if startswith(_tool, "apollo")

_write_verbs := {
    "create", "update", "upsert", "add", "remove", "stop", "delete",
    "archive", "merge", "send", "complete", "skip", "import", "connect",
    "purchase", "manage", "assign", "enroll", "approve", "activate", "mark",
    "edit", "install",
}

# Drafting tools a marketer may use. Matched by full name at the end of the
# tool name, after a `_`, so any server name can come before it.
_drafting_tools := {
    "apollo_contacts_create",
    "apollo_contacts_update",
    "apollo_accounts_create",
    "apollo_accounts_update",
    "apollo_deals_create",
    "apollo_tasks_create",
    "apollo_tasks_update",
    "apollo_labels_create",
    "apollo_emailer_messages_create",
    "apollo_phone_calls_create",
}

_sequence_tools := {"apollo_sequences_create", "apollo_sequences_update"}

# AI-agent tools that take an instruction and can apply changes to live data.
_agent_write_tools := {
    "apollo_agent_workflow_automation",
    "apollo_agent_fix_email_deliverability",
    "apollo_agent_optimize_sequences",
    "apollo_agent_draft_sequence_copy",
    "apollo_agent_plan_gtm_campaign",
}

# Read tools whose names contain a write verb.
_read_tools_with_write_verbs := {
    "apollo_emailer_messages_email_send_status",
    "apollo_email_account_purchase_index",
    "apollo_domain_purchase_index",
}

_ends_with_tool(names) if {
    some name in names
    endswith(_tool, concat("", ["_", name]))
}

_has_write_verb if {
    some token in split(_tool, "_")
    _write_verbs[token]
}

_is_sequence_tool if _ends_with_tool(_sequence_tools)

# The sequence stays off: `active` is the boolean false. On create it may be
# omitted. Anything else, including strings, can't be confirmed as off.
_sequence_stays_off if {
    endswith(_tool, "_apollo_sequences_update")
    object.get(_args, "active", null) == false
}

_sequence_stays_off if {
    endswith(_tool, "_apollo_sequences_create")
    object.get(_args, "active", false) == false
}

_is_write if {
    _is_apollo
    _has_write_verb
    not _ends_with_tool(_read_tools_with_write_verbs)
}

_is_write if {
    _is_apollo
    _ends_with_tool(_agent_write_tools)
}

_allowed_write if _ends_with_tool(_drafting_tools)

_allowed_write if {
    _is_sequence_tool
    _sequence_stays_off
}

_denied if {
    _is_write
    not _allowed_write
}

allow := false if _denied

reason := "Blocked: this call could turn an Apollo sequence on. The agent can create and edit sequences only while they're off (active must be false); a person turns them on in Apollo." if {
    _denied
    _is_sequence_tool
}

reason := "Blocked: this Apollo tool sends, enrolls, activates, deletes, imports, buys or otherwise changes something a person has to handle in Apollo. The agent can research, create and update records, and draft emails and sequences." if {
    _denied
    not _is_sequence_tool
}
```
