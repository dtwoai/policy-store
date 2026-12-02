---
name: Salesforce Protect Lead Fields
tags:
  - salesforce
  - contacts
  - pii
  - consent
  - access-control
  - governance
  - ingress
publishedAt: 2026-12-01
description: |
  # salesforce / protect-lead-fields

  **Direction:** ingress (`tool_pre_invoke`)
  **Default:** allow; deny on match
  **Package:** `salesforce.ingress.protect_lead_fields`

  ## What it does

  The Lead counterpart of
  [`salesforce/protect-contact-fields`](../protect-contact-fields/policy.md).
  It blocks Lead updates that change the fields that drive routing, reporting
  and consent:

  - `OwnerId` — which rep owns the lead
  - `Status` — where the lead is in the funnel
  - `LeadSource` — attribution
  - `Email`
  - `HasOptedOutOfEmail` — email consent

  Any `updateSObjectRecord` call on the `Lead` sobject, or `updateRelatedRecord`
  call whose relationship path leads to a Lead, is denied when its `body`
  includes one of these fields. The reason names the fields. Other Lead fields,
  other objects and every other tool pass.

  ## Why ingress

  A changed owner or status reroutes the lead and can start automation; an
  opt-out flip changes who gets marketing email. The fields being written are
  in the request.

  ## How it matches

  Tool names are lowercased and matched by suffix (`-updatesobjectrecord`,
  `-updaterelatedrecord`). For a related-record update, the last segment of
  `relationship-path` must be `Lead`, `ConvertedLead` or the polymorphic `Who`
  (treated as a Lead so the check fails closed). Field names are compared
  case-insensitively.

  ## Known limitations

  - **Creates aren't checked.** A new Lead needs an owner and a status, so
    `createSObjectRecord` passes. Use a write-posture policy to control Lead
    creation.
  - **Custom lookups to Lead** aren't recognized. Add their relationship names
    to `lead_relationships`.
  - **Experimental.** Tool names come from a Dtwo gateway's `tools/list`; the
    policy hasn't been run end to end against a live org yet.

  > **Compliance note.** This policy supports alignment with the cited framework controls **on the MCP path only**. No policy or bundle makes an organization compliant with any framework; web-UI, native-API, and in-app access are outside the gateway's reach by design. Validate against your own compliance program before relying on it.
direction: ingress
apps:
  - salesforce
industries: []
bundles:
  - marketing-stack
experimental: true
schemaVersion: 1.0.0
minimumGatewayVersion: 1.0.0b24
---

```rego
package salesforce.ingress.protect_lead_fields

default allow := true

# Lead fields that may not be changed through this gateway (lowercase).
protected_fields := {"ownerid", "status", "leadsource", "email", "hasoptedoutofemail"}

# Relationship names that resolve to a Lead parent. `who` is polymorphic
# (Contact or Lead) and is treated as a Lead so the check fails closed.
lead_relationships := {"lead", "convertedlead", "who"}

_tool := lower(object.get(object.get(input, "resource", {}), "name", ""))

_args := object.get(object.get(input, "payload", {}), "args", {})

_relationship_target := t if {
    path := object.get(_args, "relationship-path", "")
    is_string(path)
    segments := split(trim(lower(path), "/"), "/")
    t := segments[count(segments) - 1]
}

_is_lead_update if {
    endswith(_tool, "-updatesobjectrecord")
    s := object.get(_args, "sobject-name", "")
    is_string(s)
    lower(s) == "lead"
}

_is_lead_update if {
    endswith(_tool, "-updaterelatedrecord")
    lead_relationships[_relationship_target]
}

_offending contains lower(k) if {
    _is_lead_update
    body := object.get(_args, "body", {})
    is_object(body)
    some k in object.keys(body)
    protected_fields[lower(k)]
}

allow := false if count(_offending) > 0

reason := sprintf("Updating these protected fields on a Lead is not permitted through this gateway: %s.", [concat(", ", sort([f | some f in _offending]))]) if count(_offending) > 0
```
