---
name: "Google Sheets: Redact PII"
tags:
  - google-sheets
  - redact-pii
  - pii
  - dlp
  - redaction
  - egress
publishedAt: 2026-12-03
description: |
  # google-sheets / redact-pii-egress

  **Direction:** egress (`tool_post_invoke`)
  **Default:** allow (transform-only — never denies)
  **Package:** `google_sheets.egress.redact_pii`

  ## What it does

  Rewrites personal data in Google Sheets content the agent reads, before it reaches the agent:

  - Email addresses → `[REDACTED-EMAIL]`
  - US Social Security numbers (`123-45-6789`) → `[REDACTED-SSN]`
  - UK National Insurance numbers → `[REDACTED-NATIONAL-ID]`
  - US phone numbers with separators → `[REDACTED-PHONE]`

  The patterns are the same as [`google-drive/redact-pii-egress`](../../google-drive/redact-pii-egress/policy.md). That policy covers file content read through Drive; this one covers content read directly through the Google Sheets MCP server, which Drive's policy never sees.

  Callers in the placeholder `privacy-reviewers` IdP group (`input.subject.claims.groups`) get unredacted content. Missing or malformed claims fail closed: redaction applies.

  ## Tool name matching

  Applies on the output path (`input.mode == "output"`) to tools matched by suffix on `input.resource.name`, with `input.tool_metadata.name` as a fallback. Names are lowercased and underscores are folded to hyphens before matching, because the gateway converts the server's snake_case tool names to hyphens.

  - **Google official Sheets MCP server:** `-get-values`, `-batch-get-values`, `-get-spreadsheet` (cell data is only returned when `includeGridData` is true; otherwise there is usually nothing to redact)
  - **taylorwilsdon/google_workspace_mcp:** `-read-sheet-values`

  Verify the exact names your gateway sends with the dump-input debug technique before relying on this in production.

  ## Response shape

  Each string in `input.payload.text` is redacted in place, and the transform returns the payload with the redacted `text` array via `transformed_payload`. Non-string blocks pass through unchanged. No transform is emitted when nothing matched.

  ## Examples

  ### Redacted

  ```jsonc
  {
    "input": {
      "action": "tool_post_invoke",
      "mode": "output",
      "resource": { "name": "sheets-get-values", "type": "tool" },
      "payload": { "text": ["Jane Doe, 123-45-6789, jane.doe@example.com"] }
    }
  }
  ```

  `transform.transformed_payload.text` = `["Jane Doe, [REDACTED-SSN], [REDACTED-EMAIL]"]`

  ## Composition

  Transform-only, so it composes with any deny policy. Attach it alongside `google-drive/redact-pii-egress` so content is redacted whichever server the agent reads it through.

  ## Known limitations

  - **Pattern-based detection is best-effort.** Obfuscated, spelled-out, or image-embedded values are not caught.
  - **Generic suffixes.** `-get-values` and `-get-spreadsheet` are short. On a gateway that also fronts another server with a tool of the same name, its responses would be redacted too. Over-redaction is the safe direction, but rename or scope the suffixes if it gets in the way.
  - **Values only.** SSNs stored as plain 9-digit numbers (no dashes), or split across cells, are not caught.
  - **Group names are placeholders** — replace `privacy-reviewers` with your IdP's group name at import time.

  > **Compliance note.** This policy supports alignment with the cited framework controls **on the MCP path only**. No policy or bundle makes an organization compliant with any framework; web-UI, native-API, and in-app access are outside the gateway's reach by design. Validate against your own compliance program before relying on it.
direction: egress
apps:
  - google-sheets
industries: []
bundles:
  - productivity-stack-google
experimental: true
schemaVersion: 1.0.0
minimumGatewayVersion: 1.0.0b24
---

```rego
package google_sheets.egress.redact_pii

# Transform-only egress policy: rewrites PII in Google Sheets responses to fixed
# redaction tokens before the response reaches the agent. Never denies.
# Callers in the placeholder `privacy-reviewers` IdP group receive unredacted
# responses; the group check fails closed, so a caller with missing claims
# gets over-redaction, never disclosure.
default allow := true

# -----------------------------------------------------------------------------
# Scope: Google Sheets tools that return cell values. Google's official Sheets
# MCP server exposes `get_values` and `get_spreadsheet` (arrive on the gateway
# as e.g. `sheets-get-values`); the taylorwilsdon Workspace server exposes
# `read_sheet_values`.
#
# Names are normalized before matching: lowercased, with underscores folded to
# hyphens. The gateway converts the server's snake_case tool names to hyphens,
# so an underscore-only suffix would miss every real call. The leading hyphen
# on each suffix anchors it to the gateway's server-name prefix.
# -----------------------------------------------------------------------------

normalize_name(raw) := replace(lower(raw), "_", "-")

pii_read_suffixes := {
    "-get-values",        # Google official Sheets MCP server (get_values)
    "-batch-get-values",  # Google official, multi-range variant
    "-get-spreadsheet",   # Google official (cell data when includeGridData is true)
    "-read-sheet-values", # taylorwilsdon/google_workspace_mcp
}

is_pii_read_tool if {
    input.mode == "output"
    some suffix in pii_read_suffixes
    endswith(normalize_name(object.get(object.get(input, "resource", {}), "name", "")), suffix)
}

is_pii_read_tool if {
    # Egress hooks also expose the tool name under tool_metadata.name — check
    # both so we match regardless of which surface the gateway populates.
    input.mode == "output"
    some suffix in pii_read_suffixes
    meta := object.get(input, "tool_metadata", {})
    endswith(normalize_name(object.get(meta, "name", "")), suffix)
}

# -----------------------------------------------------------------------------
# Group exemption — placeholder IdP group whose members receive unredacted
# responses. Replace "privacy-reviewers" with your IdP's group name at import
# time. object.get chains mean a missing subject/claims/groups claim is never
# exempt: the grant fails closed and redaction applies.
# -----------------------------------------------------------------------------

exempt_groups := {"privacy-reviewers"}

caller_groups := object.get(
    object.get(object.get(input, "subject", {}), "claims", {}),
    "groups",
    [],
)

is_exempt if {
    some g in caller_groups
    lower(g) in exempt_groups
}

is_exempt if {
    # Some IdPs emit a single group as a bare string rather than an array.
    is_string(caller_groups)
    lower(caller_groups) in exempt_groups
}

# -----------------------------------------------------------------------------
# Detection patterns — anchored and conservative to limit false positives.
# -----------------------------------------------------------------------------

# Email addresses in the conservative mailbox@domain.tld shape. Also matches
# user@host substrings inside URLs and connection strings — a documented
# false-positive cost of regex over arbitrary file content.
email_pattern := `\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}\b`

# US SSN in the canonical hyphenated form only. Bare 9-digit runs collide
# with file IDs and raw phone digits, so they are deliberately not
# matched.
ssn_pattern := `\b\d{3}-\d{2}-\d{4}\b`

# National-ID class: UK National Insurance number — two prefix letters
# (excluding D, F, I, Q, U, V), six digits, suffix letter A-D. Uppercase only;
# add your jurisdictions' national-ID shapes alongside this one.
nino_pattern := `\b[A-CEGHJ-PR-TW-Z]{2}[0-9]{6}[A-D]\b`

# Separator-formatted US phone numbers (e.g. 206-555-0100, (206) 555-0100,
# (206)555-0100, +1 206.555.0100). A parenthesized area code may be followed by
# an optional separator ((206)555-0100 as well as (206) 555-0100); a bare area
# code still requires a separator, so bare 10-digit runs are deliberately not
# matched.
phone_pattern := `(?:\+?1[-. ])?(?:\(\d{3}\)[-. ]?|\b\d{3}[-. ])\d{3}[-. ]\d{4}\b`

# -----------------------------------------------------------------------------
# Redaction steps — each is total over strings (regex.replace returns the
# input unchanged when its pattern doesn't match), so the steps chain safely.
# -----------------------------------------------------------------------------

redact_emails(t) := regex.replace(t, email_pattern, "[REDACTED-EMAIL]")

redact_ssns(t) := regex.replace(t, ssn_pattern, "[REDACTED-SSN]")

redact_ninos(t) := regex.replace(t, nino_pattern, "[REDACTED-NATIONAL-ID]")

redact_phones(t) := regex.replace(t, phone_pattern, "[REDACTED-PHONE]")

# Order matters: emails first, so the digit patterns can never half-eat a
# digit-bearing local part; then SSNs (tightest digit shape), national IDs
# (alphanumeric, disjoint from the digit patterns), and phones last (loosest).
redact_block(b) := redact_phones(redact_ninos(redact_ssns(redact_emails(b)))) if {
    is_string(b)
}

# Non-string content blocks (structured blocks) pass through unmodified.
redact_block(b) := b if { not is_string(b) }

# -----------------------------------------------------------------------------
# Transform — emitted only when in scope, the caller is not exempt, and at
# least one block actually changed. Otherwise the rule is undefined and the
# aggregator skips this policy, returning the response byte-identical.
# -----------------------------------------------------------------------------

response_payload := object.get(input, "payload", {})

text_blocks := object.get(response_payload, "text", [])

redacted_blocks := [out |
    some block in text_blocks
    out := redact_block(block)
]

transform := {
    "transformed_payload": object.union(response_payload, {"text": redacted_blocks}),
} if {
    is_pii_read_tool
    not is_exempt
    is_array(text_blocks)
    redacted_blocks != text_blocks
}

# Some gateways/tools emit `payload.text` as a bare string rather than a
# content-block array. Redact that shape too (string in, string out — the
# rewrite is shape-preserving) so PII is not leaked on this fail-open path.
# Mutually exclusive with the array rule above (is_string vs is_array), so the
# two complete-value transform rules never both fire.
transform := {
    "transformed_payload": object.union(response_payload, {"text": redacted_text}),
} if {
    is_pii_read_tool
    not is_exempt
    is_string(text_blocks)
    redacted_text := redact_block(text_blocks)
    redacted_text != text_blocks
}
```
