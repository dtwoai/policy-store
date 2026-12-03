---
name: Block Moving Gmail Messages to Trash
tags:
  - gmail
  - block-trash
  - record-integrity
  - ingress
publishedAt: 2026-12-03
description: |
  # gmail / block-trash

  **Direction:** ingress (`tool_pre_invoke`)
  **Default:** deny on match, allow otherwise
  **Package:** `gmail.ingress.block_trash`

  ## What it does

  Stops an agent from moving mail to the Gmail Trash. All other tool calls pass through unchanged.

  Google's official Gmail MCP server has no permanent-delete tools, so [`freeze-destructive-ops`](../freeze-destructive-ops/policy.md) matches nothing there. What it does have is trash: `trash_message` and `trash_thread`, which Google's own tool descriptions make the **default** answer whenever a user asks to "delete", "remove" or "get rid of" an email. Trash is recoverable for about 30 days, but after that Gmail empties it automatically, and nobody is told. A prompt-injected or over-eager agent that trashes a batch of threads leaves the user to notice within that window or lose the mail.

  The policy blocks two ways of getting a message into Trash:

  1. **The trash tools** — any tool whose name ends in `trash_message` or `trash_thread`.
  2. **Adding the `TRASH` system label** — a label tool (`label_message`, `label_thread`, `update_message_labels`, and community `modify_*` tools) whose label-add argument contains `TRASH`. Google's label tools tell the model to use the trash tools instead, but the Gmail API itself accepts `TRASH` as a label to add, so this closes the side door.

  The deny reason points the agent to archiving (remove the `INBOX` label) as the reversible alternative.

  There is no identity exemption. Clearing out a mailbox is something a person does in Gmail, not something an agent needs to do on their behalf.

  ## Tool name matching

  The gateway converts the server's snake_case tool names to hyphens, so Google's `trash_message` arrives as `<server>-trash-message` (for example `mail-trash-message` or `gmail-trash-message`). The policy lowercases the name and folds every hyphen to an underscore before matching, so both spellings are handled:

  - Trash tools: suffix `trash_message`, `trash_thread`.
  - Label tools: the name ends in `label_message`, `label_thread` or `update_message_labels`, or contains `modify` (GongRzhe's `modify_email` / `batch_modify_emails`, taylorwilsdon's `modify_gmail_message_labels` / `batch_modify_gmail_message_labels`).

  Untrash tools (`untrash_message`, `untrash_thread`) end in the same text but restore mail, so they are explicitly excluded.

  Verify the exact names your gateway sends with the dump-input debug technique before relying on this in production.

  ## Argument shape

  Trash tools are denied on the name alone; their arguments are a message or thread ID.

  For label tools, the policy reads these argument keys and denies when any of them is an array containing `TRASH` (compared case-insensitively, surrounding whitespace ignored):

  - `labelIds` — Google `label_message` / `label_thread`
  - `addLabelIds` — Google `update_message_labels`, GongRzhe `modify_email`
  - `add_label_ids` — taylorwilsdon `*_modify_gmail_message_labels`

  A label call that only adds other labels, or only removes labels (including removing `INBOX` to archive), passes through.

  ## Examples

  ### Denied — trashing a thread

  ```jsonc
  {
    "input": {
      "action": "tool_pre_invoke",
      "resource": { "name": "mail-trash-thread", "type": "tool" },
      "payload": { "args": { "threadId": "18f2a9c4" } }
    }
  }
  ```

  `allow = false`, with a reason telling the agent to archive instead.

  ### Denied — adding the TRASH label

  ```jsonc
  {
    "input": {
      "action": "tool_pre_invoke",
      "resource": { "name": "mail-update-message-labels", "type": "tool" },
      "payload": { "args": { "messageId": "18f2a9c4", "addLabelIds": ["TRASH"] } }
    }
  }
  ```

  ### Allowed — archiving

  ```jsonc
  {
    "input": {
      "action": "tool_pre_invoke",
      "resource": { "name": "mail-update-message-labels", "type": "tool" },
      "payload": { "args": { "messageId": "18f2a9c4", "removeLabelIds": ["INBOX"] } }
    }
  }
  ```

  ## Composition

  Single-purpose. Pairs with:

  - [`freeze-destructive-ops`](../freeze-destructive-ops/policy.md) — permanent delete on community Gmail servers. Together they cover both trash and hard delete.
  - [`guard-mailbox-persistence`](../guard-mailbox-persistence/policy.md) — blocks filters that could trash or forward mail automatically.

  ## Known limitations

  - **Spam is not covered.** `mark_message_spam` / `mark_thread_spam` also take mail out of the inbox, and Gmail empties Spam on the same 30-day schedule. This policy stays single-purpose; add a companion policy if spam moves matter for you.
  - **Label tools on other servers.** Only the label-tool names and argument keys listed above are inspected. A server that adds labels under a different tool name or argument key is not covered; extend `label_tool_suffixes` or `label_add_keys`.
  - **Label IDs only.** Gmail identifies the Trash label by the ID `TRASH`. A server that accepted label *names* and resolved them itself could be given `Trash` instead; the comparison is case-insensitive, so that spelling is also caught.

  > **Compliance note.** This policy supports record-integrity controls **on the MCP path only**. No policy or bundle makes an organization compliant with any framework; web-UI, native-API, and in-app access are outside the gateway's reach by design. Validate against your own compliance program before relying on it.
direction: ingress
apps:
  - gmail
industries: []
bundles:
  - productivity-stack-google
experimental: true
schemaVersion: 1.0.0
minimumGatewayVersion: 1.0.0b24
---

```rego
package gmail.ingress.block_trash

default allow := false

# -----------------------------------------------------------------------------
# Tool name, normalized: lowercased, whitespace-trimmed, hyphens folded to
# underscores. The gateway converts the server's snake_case tool names to
# hyphens (Google's `trash_message` arrives as `mail-trash-message`), so an
# underscore-only suffix would miss every real call. A missing or non-string
# name resolves to "" (matches nothing) rather than leaving rules undefined.
# -----------------------------------------------------------------------------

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

# -----------------------------------------------------------------------------
# 1. Trash tools — Google official trash_message / trash_thread.
#    untrash_* ends with the same text but restores mail, so exclude it.
# -----------------------------------------------------------------------------

trash_tool_suffixes := {"trash_message", "trash_thread"}

is_trash_tool if {
	some suffix in trash_tool_suffixes
	endswith(tool_name, suffix)
	not endswith(tool_name, concat("", ["un", suffix]))
}

# -----------------------------------------------------------------------------
# 2. Adding the TRASH system label through a label tool.
# -----------------------------------------------------------------------------

label_tool_suffixes := {
	"label_message",         # Google official
	"label_thread",          # Google official
	"update_message_labels", # Google official
}

is_label_tool if {
	some suffix in label_tool_suffixes
	endswith(tool_name, suffix)
	not endswith(tool_name, concat("", ["un", suffix]))
}

# Community servers: GongRzhe modify_email / batch_modify_emails,
# taylorwilsdon modify_gmail_message_labels / batch_modify_gmail_message_labels.
is_label_tool if {
	contains(tool_name, "modify")
}

label_add_keys := {"labelIds", "addLabelIds", "add_label_ids"}

adds_trash_label if {
	is_label_tool
	some key in label_add_keys
	labels := object.get(args, key, [])
	is_array(labels)
	some label in labels
	is_string(label)
	lower(trim_space(label)) == "trash"
}

# -----------------------------------------------------------------------------
# Decision
# -----------------------------------------------------------------------------

moves_to_trash if is_trash_tool

moves_to_trash if adds_trash_label

allow if {
	not moves_to_trash
}

reason := "Moving mail to the Trash is not permitted through this gateway: Gmail empties the Trash automatically after about 30 days, so a mistaken or injected cleanup can lose mail for good. Archive the message instead by removing the INBOX label, or ask the user to delete it themselves in Gmail." if {
	moves_to_trash
}
```
