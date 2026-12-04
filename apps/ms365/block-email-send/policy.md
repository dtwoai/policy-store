---
name: "Block Agent Email Sends"
tags:
  - ms365
  - block-email-send
  - email
  - exfiltration
  - ingress
  - human-in-the-loop
publishedAt: 2026-12-03
description: |
  # ms365 / block-email-send

  **Direction:** ingress (`tool_pre_invoke`)
  **Default:** deny on match, allow otherwise
  **Package:** `ms365.ingress.block_email_send`

  ## What it does

  Stops the agent from sending email from Microsoft 365. Sending, replying, replying all and forwarding are all blocked, from the user's own mailbox and from shared mailboxes, and so is sending a draft. Creating drafts still works, so the agent can write the email and the user reviews and sends it in Outlook.

  Everything else passes through unchanged.

  This is stricter than [`guard-external-send`](../guard-external-send/policy.md), which only blocks mail to outside recipients. Use this one when every email should go out with a person's review; use that one when the agent may email colleagues on its own.

  There is no group exemption. A person can always send the draft from Outlook.

  ## Tool name matching

  Names are lowercased and underscores are folded to hyphens, then matched by suffix (the leading hyphen anchors each suffix to the gateway's server-name prefix, observed live as `ms365-`). Tool names are from the `softeria/ms-365-mcp-server` inventory:

  - Own mailbox: `-send-mail`, `-send-draft-message`, `-reply-mail-message`, `-reply-all-mail-message`, `-forward-mail-message`
  - Shared mailboxes: `-send-shared-mailbox-mail`, `-send-shared-mailbox-draft`, `-reply-shared-mailbox-mail`, `-reply-all-shared-mailbox-mail`, `-forward-shared-mailbox-mail`

  The draft tools (`-create-draft-email`, `-create-reply-draft`, `-create-reply-all-draft`, `-create-forward-draft` and their shared-mailbox versions) don't end in any of these and pass through.

  Verify the exact names your gateway sends with the dump-input debug technique before relying on this in production.

  ## Argument shape

  None inspected. The tool name alone decides.

  ## Examples

  ### Denied

  ```jsonc
  { "input": { "action": "tool_pre_invoke", "resource": { "name": "ms365-send-mail", "type": "tool" },
    "payload": { "args": { "body": { "message": { "subject": "Q3 numbers" } } } } } }
  ```

  ### Allowed

  ```jsonc
  { "input": { "action": "tool_pre_invoke", "resource": { "name": "ms365-create-draft-email", "type": "tool" },
    "payload": { "args": { "body": { "subject": "Q3 numbers" } } } } }
  ```

  ## Composition

  Pair with [`deny-graph-batch`](../deny-graph-batch/policy.md): the raw Graph batch tool can call the send endpoints directly and would bypass this policy.

  ## Known limitations

  - **Calendar invites still go out.** Creating, updating or forwarding a calendar event emails the attendees. That is calendar scheduling, not mail, and is out of scope here.
  - **Teams messages are not email.** Chat and channel posts are not covered.
  - **New send tools.** A send tool whose name doesn't end in one of the suffixes above passes through. Re-check when the server updates.

  > **Compliance note.** This policy supports alignment with the cited framework controls **on the MCP path only**. No policy or bundle makes an organization compliant with any framework; web-UI, native-API, and in-app access are outside the gateway's reach by design. Validate against your own compliance program before relying on it.
direction: ingress
apps:
  - ms365
industries: []
bundles:
  - productivity-stack-ms365
experimental: true
schemaVersion: 1.0.0
minimumGatewayVersion: 1.0.0b24
---

```rego
package ms365.ingress.block_email_send

default allow := false

# Tool name, normalized: lowercased, whitespace-trimmed, with underscores folded to
# hyphens. The gateway converts the server's snake_case tool names to hyphens, so
# both spellings must match. A missing or non-string name resolves to "".
tool_name := replace(trim_space(lower(raw)), "_", "-") if {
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

send_suffixes := {
	# Own mailbox
	"-send-mail",
	"-send-draft-message",
	"-reply-mail-message",
	"-reply-all-mail-message",
	"-forward-mail-message",
	# Shared mailboxes
	"-send-shared-mailbox-mail",
	"-send-shared-mailbox-draft",
	"-reply-shared-mailbox-mail",
	"-reply-all-shared-mailbox-mail",
	"-forward-shared-mailbox-mail",
}

is_send_tool if {
	some suffix in send_suffixes
	endswith(tool_name, suffix)
}

allow if {
	not is_send_tool
}

reason := "Sending email is not permitted through this gateway. Save it as a draft instead, and the user can review and send it from Outlook." if {
	is_send_tool
}
```
