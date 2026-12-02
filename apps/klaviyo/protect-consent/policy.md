---
name: Klaviyo Protect Consent
tags:
  - klaviyo
  - consent
  - privacy
  - contacts
  - governance
  - ingress
  - gdpr-ccpa
publishedAt: 2026-12-01
description: |
  # klaviyo / protect-consent

  **Direction:** ingress (`tool_pre_invoke`)
  **Default:** allow; deny on match
  **Package:** `klaviyo.ingress.protect_consent`

  ## What it does

  Keeps marketing consent and suppressions in Klaviyo with a person.

  - **Suppressions:** `bulk_suppress_profiles` and `bulk_unsuppress_profiles`
    are denied. Unsuppressing re-mails people who bounced, complained or
    unsubscribed; suppressing in bulk can cut off customers.
  - **Subscriptions:** `subscribe_profiles`, `subscribe_profile_to_marketing`,
    `unsubscribe_profiles` and `unsubscribe_profile_from_marketing` are denied.
    These aren't on Klaviyo's remote MCP server today; the rule is a forward
    guard.
  - **Consent written on a profile:** a profile create, update or import
    (`create_profile`, `update_profile`, `create_or_update_profile`,
    `bulk_import_profiles`) is denied if its body carries a `subscriptions`
    object anywhere. `body` is read whether it arrives as an object or as a
    JSON string; a profile write whose body is missing or can't be read is
    denied, since it can't be checked.

  Plain profile edits (name, title, location, custom properties) pass.

  ## How it matches

  The tool name is lowercased, `-` is normalized to `_`, and a tool is in scope
  when its name starts with `klaviyo` (so a server registered as `klaviyo2`
  also matches). Tools are matched by suffix, covering both the gateway's
  kebab-case names (`klaviyo-send-campaign`) and Klaviyo's snake_case names
  (`send_campaign`).

  ## Compliance alignment

  - **GDPR Art. 7(3)** and **CAN-SPAM / CASL** — an unsubscribe or a
    suppression can't be reversed by the agent.

  ## Known limitations

  - **List membership isn't consent.** Adding a profile to a list doesn't
    subscribe it, so `add_profiles_to_list` isn't blocked here. Volume is
    capped by `klaviyo/cap-audience-changes`.

  - **Experimental.** Tool names and argument shapes come from Klaviyo's remote
    MCP server as surfaced on a Dtwo gateway; the policy hasn't been run end
    to end against a live Klaviyo account yet.

  ## Changelog

  - **2026-12-01** — The `subscriptions` check now reads a `body` sent as a
    JSON string, and a profile write whose body can't be read is denied
    instead of passed.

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
package klaviyo.ingress.protect_consent

default allow := true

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

_blocked_suffixes := [
    "bulk_suppress_profiles",
    "bulk_unsuppress_profiles",
    "subscribe_profiles",
    "subscribe_profile_to_marketing",
    "unsubscribe_profile_from_marketing",
]

_profile_write_suffixes := [
    "create_profile",
    "update_profile",
    "create_or_update_profile",
    "bulk_import_profiles",
]

_is_profile_write if {
    _is_klaviyo
    some suffix in _profile_write_suffixes
    endswith(_tool, suffix)
}

_writes_subscriptions if {
    walk(_body, [path, _])
    count(path) > 0
    path[count(path) - 1] == "subscriptions"
}

_denied if {
    _is_klaviyo
    some suffix in _blocked_suffixes
    endswith(_tool, suffix)
}

_denied if {
    _is_profile_write
    _writes_subscriptions
}

# A profile write whose body can't be read can't be checked for consent.
_denied if {
    _is_profile_write
    not _body
}

allow := false if _denied

reason := "Blocked: suppressions, unsubscribes and marketing consent in Klaviyo can only be changed by a person." if _denied
```
