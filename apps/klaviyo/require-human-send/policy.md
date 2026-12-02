---
name: Klaviyo Require Human Send
tags:
  - klaviyo
  - email
  - outreach
  - human-in-the-loop
  - guard-external-send
  - ingress
publishedAt: 2026-12-01
description: |
  # klaviyo / require-human-send

  **Direction:** ingress (`tool_pre_invoke`)
  **Default:** allow; deny on match
  **Package:** `klaviyo.ingress.require_human_send`

  ## What it does

  The agent can build campaigns, templates and flows in Klaviyo. A person
  decides when they go out.

  - **Campaign sends:** `send_campaign` and `schedule_campaign_message` are
    denied. Cancelling or reverting a schedule
    (`update_campaign_message_schedule`) is allowed, since it stops a send.
  - **Flows:** `update_flow` is denied when it sets the status to `live`. A
    live flow starts emailing everyone who triggers it. `draft` and `manual`
    pass.
  - **Test sends:** `create_template_preview_send_job` is allowed only when
    every recipient is on one of your company's domains (`company_domains`,
    placeholder `example.com`). Missing or unreadable recipients are denied.

  ## How it matches

  The tool name is lowercased, `-` is normalized to `_`, and a tool is in scope
  when its name starts with `klaviyo` (so a server registered as `klaviyo2`
  also matches). Tools are matched by suffix, covering both the gateway's
  kebab-case names (`klaviyo-send-campaign`) and Klaviyo's snake_case names
  (`send_campaign`).

  ## Why ingress

  Klaviyo starts delivering as soon as the send job is created. The tool and
  the flow status are in the request.

  ## Known limitations

  - **Set `company_domains`** to your own email domains at import time, or every
    test send is denied.
  - **New flows** are created as drafts by Klaviyo, so `create_flow` isn't
    checked. Turning one on goes through `update_flow`, which is.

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
package klaviyo.ingress.require_human_send

default allow := true

_tool := replace(lower(object.get(object.get(input, "resource", {}), "name", "")), "-", "_")

_args := object.get(object.get(input, "payload", {}), "args", {})

_is_klaviyo if startswith(_tool, "klaviyo")

# Your company's email domains. Test sends may only go to these.
company_domains := {"example.com"}

_send_suffixes := ["send_campaign", "schedule_campaign_message"]

_is_send if {
    _is_klaviyo
    some suffix in _send_suffixes
    endswith(_tool, suffix)
}

_goes_live if {
    _is_klaviyo
    endswith(_tool, "update_flow")
    status := object.get(_args, ["body", "data", "attributes", "status"], "")
    is_string(status)
    lower(trim_space(status)) == "live"
}

_is_preview if {
    _is_klaviyo
    endswith(_tool, "create_template_preview_send_job")
}

_recipients := r if {
    r := object.get(_args, ["body", "data", "attributes", "recipients"], [])
    is_array(r)
} else := []

_external_recipients contains addr if {
    _is_preview
    some addr in _recipients
    not _is_company_address(addr)
}

_is_company_address(addr) if {
    is_string(addr)
    parts := split(lower(trim_space(addr)), "@")
    count(parts) == 2
    company_domains[parts[1]]
}

reasons contains "Blocked: this would email real people from Klaviyo (sending or scheduling a campaign, or turning a flow live). The agent can build and test it; a person sends it in Klaviyo." if _is_send

reasons contains "Blocked: this would email real people from Klaviyo (sending or scheduling a campaign, or turning a flow live). The agent can build and test it; a person sends it in Klaviyo." if _goes_live

reasons contains sprintf("Blocked: test sends can only go to your company's own addresses: %s.", [concat(", ", sort(company_domains))]) if {
    _is_preview
    count(_external_recipients) > 0
}

reasons contains sprintf("Blocked: test sends can only go to your company's own addresses: %s.", [concat(", ", sort(company_domains))]) if {
    _is_preview
    count(_recipients) == 0
}

allow := false if count(reasons) > 0

reason := concat("; ", sort([r | some r in reasons])) if count(reasons) > 0
```
