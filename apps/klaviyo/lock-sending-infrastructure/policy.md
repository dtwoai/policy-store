---
name: Klaviyo Lock Sending Infrastructure
tags:
  - klaviyo
  - secrets
  - block-secrets
  - email
  - governance
  - ingress
publishedAt: 2026-12-01
description: |
  # klaviyo / lock-sending-infrastructure

  **Direction:** ingress (`tool_pre_invoke`)
  **Default:** allow; deny on match
  **Package:** `klaviyo.ingress.lock_sending_infrastructure`

  ## What it does

  Keeps the agent away from the setup that decides who your email and SMS come
  from, and from secrets stored in Klaviyo.

  The policy matches words in the tool name rather than a fixed list, so
  tools Klaviyo adds later are covered:

  - **Anything about secrets:** any tool with `secret` or `secrets` in its
    name, read or write.
  - **Changes to sending setup:** any tool whose name mentions
    `sending_domain`, `text_messaging` or `brand_email_default` and contains a
    write word (`create`, `update`, `upsert`, `delete`, `set`, `add`,
    `remove`, `assign`, `activate`, `verify`, `register`).

  Today that covers:

  - **Sending domains:** `create_sending_domain`,
    `create_sending_domain_activation_job`,
    `create_sending_domain_verification_job`, `delete_sending_domain`.
  - **SMS senders:** `create_text_messaging_configuration`,
    `create_text_messaging_sender`, `create_text_messaging_sender_registration`.
  - **Default sender identity:** `update_brand_email_default` (from name,
    from address, reply-to).
  - **Secrets for Klaviyo's customer agent:** `get_agent_secret`,
    `get_agent_secrets`, `get_secrets_for_agent_tool`, `delete_agent_secret`.
    These can return credentials for systems the customer agent calls.

  Reading sending domains and SMS senders is allowed. Reading a secret is not.

  ## How it matches

  The tool name is lowercased, `-` is normalized to `_`, and a tool is in scope
  when its name starts with `klaviyo` (so a server registered as `klaviyo2`
  also matches). Tools are matched by suffix, covering both the gateway's
  kebab-case names (`klaviyo-send-campaign`) and Klaviyo's snake_case names
  (`send_campaign`).

  ## Known limitations

  - **Webhooks.** `delete_webhook` is covered by
    `klaviyo/freeze-destructive-ops`; Klaviyo's MCP server has no create-webhook
    tool today.

  - **Experimental.** Tool names and argument shapes come from Klaviyo's remote
    MCP server as surfaced on a Dtwo gateway; the policy hasn't been run end
    to end against a live Klaviyo account yet.

  ## Changelog

  - **2026-12-01** — Switched from a fixed list of tool names to words in the
    name, so a future `update_sending_domain` or any new tool that reads
    secrets is denied.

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
package klaviyo.ingress.lock_sending_infrastructure

default allow := true

_tool := replace(lower(object.get(object.get(input, "resource", {}), "name", "")), "-", "_")

_args := object.get(object.get(input, "payload", {}), "args", {})

_is_klaviyo if startswith(_tool, "klaviyo")

_tokens := split(_tool, "_")

# Words that mark a tool as changing something.
_write_words := {
    "create", "update", "upsert", "delete", "set", "add", "remove", "assign",
    "activate", "verify", "register",
}

# Parts of a tool name that identify sending setup.
_sending_setup := ["sending_domain", "text_messaging", "brand_email_default"]

_denied if {
    _is_klaviyo
    some token in _tokens
    token in {"secret", "secrets"}
}

_denied if {
    _is_klaviyo
    some part in _sending_setup
    contains(_tool, part)
    some token in _tokens
    _write_words[token]
}

allow := false if _denied

reason := sprintf("Blocked: '%s' changes Klaviyo's sending setup or touches stored secrets. An admin has to do this in Klaviyo.", [_tool]) if _denied
```
