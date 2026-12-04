---
name: "Block Fireflies Meeting Sharing Outside the Company"
tags:
  - fireflies
  - guard-external-sharing
  - external-sharing
  - sharing
  - call-notes
  - ingress
publishedAt: 2026-12-03
description: |
  # fireflies / guard-external-sharing

  **Direction:** ingress (`tool_pre_invoke`)
  **Default:** deny on match, allow otherwise
  **Package:** `fireflies.ingress.guard_external_sharing`

  ## What it does

  Stops the agent from sharing a Fireflies meeting with anyone outside the company. A shared meeting gives the recipient the recording, transcript and summary — often the most sensitive record of a call.

  `fireflies_share_meeting` is denied when any address in `emails` is outside the corporate-domain allowlist. Sharing with colleagues still works. Revoking access (`fireflies_revoke_meeting_access`) narrows access and is not affected.

  Callers in the placeholder `fireflies-external-share` IdP group may share externally. Missing identity fails closed.

  ## Tool name matching

  Names are lowercased and hyphens are folded to underscores, then matched by suffix `share_meeting`. Fireflies prefixes its own tools with `fireflies_`, so on a gateway the tool arrives as e.g. `fireflies-fireflies-share-meeting`.

  ## Argument shape

  From the Fireflies MCP tools reference: `meetingId` (string), `emails` (array of addresses, up to 100), `expiryDays` (optional: 7, 14 or 30).

  Each address is lowercased and trimmed and must have exactly one `@` and an allowlisted domain. The call is also denied when `emails` is missing, isn't an array, or contains a non-string entry, because the domain check can't run.

  ## Examples

  ### Denied

  ```jsonc
  { "input": { "action": "tool_pre_invoke", "resource": { "name": "fireflies-fireflies-share-meeting", "type": "tool" },
    "payload": { "args": { "meetingId": "01JK", "emails": ["amy@example.com", "bob@outsider.com"] } } } }
  ```

  ### Allowed

  ```jsonc
  { "input": { "action": "tool_pre_invoke", "resource": { "name": "fireflies-fireflies-share-meeting", "type": "tool" },
    "payload": { "args": { "meetingId": "01JK", "emails": ["amy@example.com"] } } } }
  ```

  ## Known limitations

  - **Placeholders — replace at import time.** `allowed_domains` ships as `{"example.com"}` and the exemption group as `fireflies-external-share`.
  - **Subdomains are not implied.** `eu.example.com` must be listed separately.
  - **Other sharing paths.** Fireflies channels and public share links made in the Fireflies app are outside the MCP path.

  > **Compliance note.** This policy supports alignment with the cited framework controls **on the MCP path only**. No policy or bundle makes an organization compliant with any framework; web-UI, native-API, and in-app access are outside the gateway's reach by design. Validate against your own compliance program before relying on it.
direction: ingress
apps:
  - fireflies
industries: []
bundles:
  - productivity-stack-ms365
  - productivity-stack-google
experimental: true
schemaVersion: 1.0.0
minimumGatewayVersion: 1.0.0b24
---

```rego
package fireflies.ingress.guard_external_sharing

default allow := false

# Corporate email domains meetings may be shared with. Placeholder — replace.
allowed_domains := {"example.com"}

external_share_group := "fireflies-external-share"

# Tool name, normalized: lowercased, whitespace-trimmed, with hyphens folded to
# underscores. The gateway converts the server's snake_case tool names to hyphens, so
# both spellings must match. A missing or non-string name resolves to "".
tool_name := replace(trim_space(lower(raw)), "-", "_") if {
	raw := object.get(object.get(input, "resource", {}), "name", "")
	is_string(raw)
}

tool_name := "" if {
	raw := object.get(object.get(input, "resource", {}), "name", "")
	not is_string(raw)
}

args := a if {
	a := object.get(object.get(input, "payload", {}), "args", {})
	is_object(a)
}

args := {} if {
	a := object.get(object.get(input, "payload", {}), "args", {})
	not is_object(a)
}

caller_in_group(group) if {
	claims := object.get(object.get(input, "subject", {}), "claims", {})
	groups := object.get(claims, "groups", [])
	is_array(groups)
	some g in groups
	g == group
}

is_share_tool if {
	endswith(tool_name, "share_meeting")
}

raw_emails := object.get(args, "emails", null)

# Fail closed when the recipient list can't be checked.
unverifiable if {
	is_share_tool
	not is_array(raw_emails)
}

unverifiable if {
	is_share_tool
	some e in raw_emails
	not is_string(e)
}

internal(email) if {
	parts := split(lower(trim_space(email)), "@")
	count(parts) == 2
	parts[0] != ""
	allowed_domains[parts[1]]
}

external_recipients contains lower(trim_space(e)) if {
	is_share_tool
	is_array(raw_emails)
	some e in raw_emails
	is_string(e)
	not internal(e)
}

blocked if {
	count(external_recipients) > 0
}

blocked if unverifiable

allow if {
	not blocked
}

allow if {
	blocked
	caller_in_group(external_share_group)
}

reasons contains msg if {
	count(external_recipients) > 0
	not caller_in_group(external_share_group)
	msg := sprintf("Sharing this meeting with people outside the company is not permitted through this gateway: %s. Share it with colleagues only, or ask the user to share it from Fireflies.", [concat(", ", sort([e | some e in external_recipients]))])
}

reasons contains "The recipient list for this share couldn't be checked (emails must be a list of email addresses). Re-send it as a list of addresses." if {
	unverifiable
	not caller_in_group(external_share_group)
}

reason := joined if {
	count(reasons) > 0
	reason_list := sort([r | some r in reasons])
	joined := concat("; ", reason_list)
}
```
