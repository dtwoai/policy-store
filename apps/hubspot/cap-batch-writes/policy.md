---
name: HubSpot Cap Batch Writes
tags:
  - hubspot
  - batch-mutation
  - crm
  - governance
  - ingress
publishedAt: 2026-12-01
description: |
  # hubspot / cap-batch-writes

  **Direction:** ingress (`tool_pre_invoke`)
  **Default:** allow; deny on match
  **Package:** `hubspot.ingress.cap_batch_writes`

  ## What it does

  Limits how many CRM records one `manage-crm-objects` call can create or
  update. A call is denied when `createRequest.objects` and
  `updateRequest.objects` together hold more than `max_objects` records
  (default 10). The reason tells the agent to split the batch; nothing is
  trimmed silently. A `createRequest` or `updateRequest` that's present but
  isn't an object with an `objects` list (for example a JSON string) can't be
  counted, so the call is denied.

  ## Why ingress

  Creates and updates land as soon as HubSpot receives them and can start
  workflows. The number of records is in the request.

  ## How it matches

  The tool name is lowercased, `-` is normalized to `_`, and the policy matches
  the `manage_crm_objects` suffix.

  ## Known limitations

  - **Same as HubSpot's own limit today.** The remote HubSpot MCP server
    documents a maximum of 10 objects per request, so with the default of 10
    this policy only matters if HubSpot raises that limit or you lower
    `max_objects`.
  - **Per call, not per session.** An agent can make many calls of 10.
  - **Experimental.** Built against the remote HubSpot MCP server's schema on a
    Dtwo gateway; not yet run end to end against a live portal.

  ## Changelog

  - **2026-12-01** — A request whose records can't be read is now denied
    instead of counted as zero.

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
package hubspot.ingress.cap_batch_writes

default allow := true

max_objects := 10

_tool := replace(lower(object.get(object.get(input, "resource", {}), "name", "")), "-", "_")

_args := object.get(object.get(input, "payload", {}), "args", {})

_is_manage if endswith(_tool, "manage_crm_objects")

_requests := ["createRequest", "updateRequest"]

_objects(req) := objs if {
    r := object.get(_args, req, null)
    is_object(r)
    objs := object.get(r, "objects", null)
    is_array(objs)
}

_count(req) := count(_objects(req)) if _objects(req)

_count(req) := 0 if object.get(_args, req, null) == null

# A request that's present but not an object with an `objects` list can't be
# counted, so it's denied.
_unreadable contains req if {
    _is_manage
    some req in _requests
    object.get(_args, req, null) != null
    not _objects(req)
}

_total := sum([n | some req in _requests; n := _count(req)]) if _is_manage

reasons contains sprintf("Blocked: create or update at most %d HubSpot records per call (this call has %d). Split them into batches of %d.", [max_objects, _total, max_objects]) if {
    _total > max_objects
}

reasons contains sprintf("Blocked: couldn't read the records in %s, so this call can't be checked against the %d-record limit.", [concat(" and ", sort([r | some r in _unreadable])), max_objects]) if {
    count(_unreadable) > 0
}

allow := false if count(reasons) > 0

reason := concat("; ", sort([r | some r in reasons])) if count(reasons) > 0
```
