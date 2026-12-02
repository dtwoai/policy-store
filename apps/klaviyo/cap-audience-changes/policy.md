---
name: Klaviyo Cap Audience Changes
tags:
  - klaviyo
  - batch-mutation
  - contacts
  - governance
  - ingress
publishedAt: 2026-12-01
description: |
  # klaviyo / cap-audience-changes

  **Direction:** ingress (`tool_pre_invoke`)
  **Default:** allow; deny on match
  **Package:** `klaviyo.ingress.cap_audience_changes`

  ## What it does

  Limits how many profiles one call can import or move in or out of a Klaviyo
  list. Klaviyo accepts up to 1,000 profiles per list call and 10,000 per
  import, which lets one prompt load a scraped list into a mailing audience.

  - `add_profiles_to_list` and `remove_profiles_from_list`: at most 100
    profiles in `body.data`.
  - `bulk_import_profiles`: at most 100 profiles in
    `body.data.attributes.profiles.data`.

  Calls over the limit are denied with a reason telling the agent to split
  them. Nothing is trimmed silently. `body` is read whether it arrives as an
  object or as a JSON string; if the list of profiles still can't be found,
  or isn't a list, the call is denied.

  ## How it matches

  The tool name is lowercased, `-` is normalized to `_`, and a tool is in scope
  when its name starts with `klaviyo` (so a server registered as `klaviyo2`
  also matches). Tools are matched by suffix, covering both the gateway's
  kebab-case names (`klaviyo-send-campaign`) and Klaviyo's snake_case names
  (`send_campaign`).

  ## Known limitations

  - **Per call, not per session.** An agent can make many calls of 100.
  - **Change `max_profiles`** at the top of the policy to fit your team.

  - **Experimental.** Tool names and argument shapes come from Klaviyo's remote
    MCP server as surfaced on a Dtwo gateway; the policy hasn't been run end
    to end against a live Klaviyo account yet.

  ## Changelog

  - **2026-12-01** — A call whose list of profiles can't be read, including a
    `body` sent as an unparseable string, is now denied instead of passed.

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
package klaviyo.ingress.cap_audience_changes

default allow := true

max_profiles := 100

_tool := replace(lower(object.get(object.get(input, "resource", {}), "name", "")), "-", "_")

_args := object.get(object.get(input, "payload", {}), "args", {})

_is_klaviyo if startswith(_tool, "klaviyo")

# The request body: an object (the documented shape) or a JSON string.
_body := b if {
    b := object.get(_args, "body", null)
    is_object(b)
}

_body := json.unmarshal(b) if {
    b := object.get(_args, "body", null)
    is_string(b)
    json.is_valid(b)
}

_is_list_tool if {
    _is_klaviyo
    some suffix in ["add_profiles_to_list", "remove_profiles_from_list"]
    endswith(_tool, suffix)
}

_is_import if {
    _is_klaviyo
    endswith(_tool, "bulk_import_profiles")
}

_in_scope if _is_list_tool

_in_scope if _is_import

_profiles := p if {
    _is_list_tool
    p := object.get(_body, "data", null)
    is_array(p)
}

_profiles := p if {
    _is_import
    p := object.get(_body, ["data", "attributes", "profiles", "data"], null)
    is_array(p)
}

reasons contains sprintf("Blocked: change at most %d Klaviyo profiles per call (this call has %d). Split the list into batches of %d.", [max_profiles, count(_profiles), max_profiles]) if {
    count(_profiles) > max_profiles
}

reasons contains sprintf("Blocked: couldn't read the list of profiles in this call, so it can't be checked against the %d-profile limit.", [max_profiles]) if {
    _in_scope
    not _profiles
}

allow := false if count(reasons) > 0

reason := concat("; ", sort([r | some r in reasons])) if count(reasons) > 0
```
