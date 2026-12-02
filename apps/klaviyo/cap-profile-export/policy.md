---
name: Klaviyo Cap Profile Export
tags:
  - klaviyo
  - cap-bulk-export
  - pii
  - data-minimisation
  - transform
  - ingress
  - gdpr-ccpa
publishedAt: 2026-12-01
description: |
  # klaviyo / cap-profile-export

  **Direction:** ingress (`tool_pre_invoke`)
  **Default:** allow; deny bulk export downloads, clamp page size
  **Package:** `klaviyo.ingress.cap_profile_export`

  ## What it does

  Limits how much profile data the agent can pull out of Klaviyo at once.

  - **Profile reads are paged.** `get_profiles`, `get_profiles_for_list` and
    `get_profiles_for_segment` get `page_size` clamped to `max_page_size`
    (default 100, which is also Klaviyo's own maximum; lower it for a tighter
    cap). A missing, zero, negative or non-numeric `page_size` is set to the
    cap. This is a transform; the read still runs.
  - **Bulk export downloads are denied.**
    `get_download_for_profile_bulk_export_job` and
    `get_download_for_event_bulk_export_job` return a whole export file.

  ## How it matches

  The tool name is lowercased, `-` is normalized to `_`, and a tool is in scope
  when its name starts with `klaviyo` (so a server registered as `klaviyo2`
  also matches). Tools are matched by suffix, covering both the gateway's
  kebab-case names (`klaviyo-send-campaign`) and Klaviyo's snake_case names
  (`send_campaign`).

  ## Known limitations

  - **Per call, not per session.** The agent can still page through a whole
    segment with `page_cursor`, one page per call.
  - **With the default of 100 the clamp only matters for oversized or missing
    values.** Set `max_page_size` lower to make it bite.

  - **Experimental.** Tool names and argument shapes come from Klaviyo's remote
    MCP server as surfaced on a Dtwo gateway; the policy hasn't been run end
    to end against a live Klaviyo account yet.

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
package klaviyo.ingress.cap_profile_export

default allow := true

max_page_size := 100

_tool := replace(lower(object.get(object.get(input, "resource", {}), "name", "")), "-", "_")

_args := object.get(object.get(input, "payload", {}), "args", {})

_is_klaviyo if startswith(_tool, "klaviyo")

_paged_suffixes := ["get_profiles", "get_profiles_for_list", "get_profiles_for_segment"]

_download_suffixes := [
    "get_download_for_profile_bulk_export_job",
    "get_download_for_event_bulk_export_job",
]

_is_paged if {
    _is_klaviyo
    some suffix in _paged_suffixes
    endswith(_tool, suffix)
}

_is_download if {
    _is_klaviyo
    some suffix in _download_suffixes
    endswith(_tool, suffix)
}

_page_size := object.get(_args, "page_size", null)

_needs_clamp if _page_size == null

_needs_clamp if {
    is_number(_page_size)
    _page_size > max_page_size
}

_needs_clamp if {
    is_number(_page_size)
    _page_size < 1
}

_needs_clamp if {
    _page_size != null
    not is_number(_page_size)
}

allow := false if _is_download

reason := "Blocked: bulk exports of Klaviyo profiles or events have to be downloaded by a person in Klaviyo, not pulled into the agent." if _is_download

transform := {"transformed_payload": object.union(_args, {"page_size": max_page_size})} if {
    input.action == "tool_pre_invoke"
    _is_paged
    _needs_clamp
}
```
