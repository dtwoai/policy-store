---
name: Klaviyo Forms Draft-Only
tags:
  - klaviyo
  - publication
  - deny-public-exposure
  - human-in-the-loop
  - ingress
publishedAt: 2026-12-01
description: |
  # klaviyo / forms-draft-only

  **Direction:** ingress (`tool_pre_invoke`)
  **Default:** allow; deny on match
  **Package:** `klaviyo.ingress.forms_draft_only`

  ## What it does

  Lets the agent create and edit Klaviyo signup forms, and keeps publishing
  with a person. `publish_form` is denied. Everything else passes, including
  `unpublish_form`, which takes a form down.

  ## How it matches

  The tool name is lowercased, `-` is normalized to `_`, and a tool is in scope
  when its name starts with `klaviyo` (so a server registered as `klaviyo2`
  also matches). Tools are matched by suffix, covering both the gateway's
  kebab-case names (`klaviyo-send-campaign`) and Klaviyo's snake_case names
  (`send_campaign`).

  ## Known limitations

  - **Live forms edited in place.** If Klaviyo applies `create_or_update_form`
    changes to an already-live form without a separate publish, those edits go
    live. Check this against your account before relying on the policy.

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
package klaviyo.ingress.forms_draft_only

default allow := true

_tool := replace(lower(object.get(object.get(input, "resource", {}), "name", "")), "-", "_")

_args := object.get(object.get(input, "payload", {}), "args", {})

_is_klaviyo if startswith(_tool, "klaviyo")

_denied if {
    _is_klaviyo
    endswith(_tool, "publish_form")
    not endswith(_tool, "unpublish_form")
}

allow := false if _denied

reason := "Blocked: publishing a Klaviyo form puts it live on your website. The agent can build and edit forms; a person publishes them in Klaviyo." if _denied
```
