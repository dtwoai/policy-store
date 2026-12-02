---
name: Klaviyo Freeze Destructive Ops
tags:
  - klaviyo
  - freeze-destructive-ops
  - integrity
  - governance
  - ingress
publishedAt: 2026-12-01
description: |
  # klaviyo / freeze-destructive-ops

  **Direction:** ingress (`tool_pre_invoke`)
  **Default:** allow; deny on match
  **Package:** `klaviyo.ingress.freeze_destructive_ops`

  ## What it does

  Blocks every Klaviyo action that destroys data or can't be undone:

  - any tool with a `delete` token in its name: `delete_flow`, `delete_list`,
    `delete_segment`, `delete_campaign`, `delete_email_template`,
    `bulk_delete_catalog_items`, `delete_webhook`, and the rest. Four read
    tools that report on a bulk delete job are exempt when the tool name ends
    in their full name: `get_bulk_delete_catalog_items_job(s)` and
    `get_bulk_delete_variants_job(s)`.
  - any tool with a `merge` token in its name, such as `merge_profiles`,
    which folds one profile into another
  - `request_profile_deletion`, which permanently erases a profile
  - `cancel_campaign_send`, which stops a send midway and leaves part of the
    audience without the email

  There are no exemptions. Everything else passes.

  ## How it matches

  The tool name is lowercased, `-` is normalized to `_`, and a tool is in scope
  when its name starts with `klaviyo` (so a server registered as `klaviyo2`
  also matches). Tools are matched by suffix, covering both the gateway's
  kebab-case names (`klaviyo-send-campaign`) and Klaviyo's snake_case names
  (`send_campaign`).

  ## Known limitations

  - **Data subject deletion requests** have to go through Klaviyo's UI or your
    privacy tooling, not the agent.

  - **Experimental.** Tool names and argument shapes come from Klaviyo's remote
    MCP server as surfaced on a Dtwo gateway; the policy hasn't been run end
    to end against a live Klaviyo account yet.

  ## Changelog

  - **2026-12-01** — Merges are matched by the word `merge` instead of the
    exact name `merge_profiles`. The bulk-delete job reads are exempted by
    their full names at the end of the tool name, instead of by the word
    after the server name, so a server registered as `klaviyo-list` no longer
    turns delete tools into reads.

  > **Compliance note.** This policy supports alignment with the cited framework controls **on the MCP path only**. No policy or bundle makes an organization compliant with any framework; web-UI, native-API, and in-app access are outside the gateway's reach by design. Validate against your own compliance program before relying on it.
direction: ingress
apps:
  - klaviyo
industries: []
bundles:
  - marketing-stack
experimental: true
schemaVersion: 1.0.0
minimumGatewayVersion: 1.0.0b24
---

```rego
package klaviyo.ingress.freeze_destructive_ops

default allow := true

_tool := replace(lower(object.get(object.get(input, "resource", {}), "name", "")), "-", "_")

_args := object.get(object.get(input, "payload", {}), "args", {})

_is_klaviyo if startswith(_tool, "klaviyo")

_named := ["request_profile_deletion", "cancel_campaign_send"]

_tokens := split(_tool, "_")

# Read tools that report on a bulk delete job. A tool is exempt only when its
# name ends in `_` plus one of these full names, so the match works whatever
# server name the gateway puts in front, and no other tool with `delete` in
# its name is exempt.
_delete_job_reads := {
    "get_bulk_delete_catalog_items_job",
    "get_bulk_delete_catalog_items_jobs",
    "get_bulk_delete_variants_job",
    "get_bulk_delete_variants_jobs",
}

_is_read if {
    some name in _delete_job_reads
    endswith(_tool, concat("", ["_", name]))
}

_denied if {
    _is_klaviyo
    not _is_read
    some token in _tokens
    token == "delete"
}

_denied if {
    _is_klaviyo
    some token in _tokens
    token == "merge"
}

_denied if {
    _is_klaviyo
    some suffix in _named
    endswith(_tool, suffix)
}

allow := false if _denied

reason := sprintf("Blocked: '%s' deletes or merges data in Klaviyo, or cancels a send in progress, and can't be undone. A person has to do this in Klaviyo.", [_tool]) if _denied
```
