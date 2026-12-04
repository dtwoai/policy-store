---
name: "Gmail: Redact PII from Mail"
tags:
  - gmail
  - redact-pii
  - pii
  - dlp
  - redaction
  - egress
publishedAt: 2026-12-03
description: |
  # gmail / redact-pii-egress

  **Direction:** egress (`tool_post_invoke`)
  **Default:** allow (transform-only — never denies)
  **Package:** `gmail.egress.redact_pii`

  ## What it does

  Rewrites personal data in email the agent reads, before it reaches the agent:

  - US Social Security numbers (`123-45-6789`) → `[REDACTED-SSN]`
  - Payment card numbers that pass the Luhn checksum → `[REDACTED-PAN]`
  - IBANs that pass the ISO 13616 mod-97 checksum → `[REDACTED-IBAN]`
  - US phone numbers with separators → `[REDACTED-PHONE]`

  Email addresses are **not** redacted. Reading and replying to mail needs sender and recipient addresses, and an agent that can't see them can't do the job. The patterns are the same as [`ms365/redact-pii-egress`](../../ms365/redact-pii-egress/policy.md), so Gmail and Outlook tenants get the same behavior.

  Callers in the placeholder `pii-readers` IdP group (`input.subject.claims.groups`) get unredacted mail. Missing or malformed claims fail closed: redaction applies.

  ## Tool name matching

  Applies on the output path (`input.mode == "output"`) to tools matched by suffix on `input.resource.name`, with `input.tool_metadata.name` as a fallback. Names are lowercased and underscores are folded to hyphens before matching, because the gateway converts the server's snake_case tool names to hyphens (Google's `get_thread` arrives as `mail-get-thread`).

  - **Google official Gmail MCP server:** `-get-thread`, `-get-message`, `-search-threads`, `-list-drafts`, `-get-draft`
  - **GongRzhe/Gmail-MCP-Server:** `-read-email`, `-search-emails`
  - **taylorwilsdon/google_workspace_mcp:** `-get-gmail-message-content`, `-get-gmail-messages-content-batch`, `-get-gmail-thread-content`, `-get-gmail-threads-content-batch`, `-search-gmail-messages`

  Verify the exact names your gateway sends with the dump-input debug technique before relying on this in production.

  ## Response shape

  Each string in `input.payload.text` is redacted in place, and the transform returns the payload with the redacted `text` array via `transformed_payload`. If `payload.text` arrives as a single string instead of an array, it is redacted the same way and returned as a string. Non-string blocks pass through unchanged. No transform is emitted when nothing matched.

  ## Examples

  ### Redacted

  ```jsonc
  {
    "input": {
      "action": "tool_post_invoke",
      "mode": "output",
      "resource": { "name": "mail-get-thread", "type": "tool" },
      "payload": { "text": ["Hi, my SSN is 123-45-6789, call me at 415-555-0123."] }
    }
  }
  ```

  `transform.transformed_payload.text` = `["Hi, my SSN is [REDACTED-SSN], call me at [REDACTED-PHONE]."]`

  ### Passed through

  A `mail-list-labels` response, or any response from a caller in `pii-readers`, is not transformed.

  ## Composition

  Transform-only, so it composes with any deny policy. Pairs with [`mask-pan-egress`](../mask-pan-egress/policy.md) if you want card numbers masked rather than replaced; attach one or the other, not both, or the second sees already-redacted text.

  ## Known limitations

  - **Pattern-based detection is best-effort.** SSNs only in hyphenated form, phones only in separator-formatted US shapes, IBANs only in contiguous form. Obfuscated, spelled-out, split, or image-embedded values are not caught.
  - **Attachments and raw MIME are not covered.** `get_message` with `messageFormat: RAW` returns base64 MIME that patterns can't read, and attachment-content tools are not matched. Gate those at ingress if they matter.
  - **Email addresses pass through by design** (see above).
  - **Group names are placeholders** — replace `pii-readers` with your IdP's group name at import time.

  > **Compliance note.** This policy supports alignment with the cited framework controls **on the MCP path only**. No policy or bundle makes an organization compliant with any framework; web-UI, native-API, and in-app access are outside the gateway's reach by design. Validate against your own compliance program before relying on it.
direction: egress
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
package gmail.egress.redact_pii

# Transform-only egress policy: rewrites PII in Gmail message-read tool responses to fixed
# redaction tokens before the response reaches the agent. Never denies.
# Callers in the placeholder `pii-readers` IdP group receive unredacted
# responses; the group check fails closed, so a caller with missing claims
# gets over-redaction, never disclosure.
default allow := true

# -----------------------------------------------------------------------------
# Scope: Gmail tools that return message bodies, subjects or snippets, across
# Google's official Gmail MCP server and the two common community servers
# (GongRzhe, taylorwilsdon). Google's `get_thread` arrives on the gateway as
# e.g. `mail-get-thread` or `gmail-get-thread`.
#
# Names are normalized before matching: lowercased, with underscores folded to
# hyphens. The gateway converts the server's snake_case tool names to hyphens,
# so an underscore-only suffix would miss every real call. The leading hyphen
# on each suffix anchors it to the gateway's server-name prefix.
# -----------------------------------------------------------------------------

normalize_name(raw) := replace(lower(raw), "_", "-")

pii_read_suffixes := {
    "-get-thread",           # Google official — full plaintext bodies of every message
    "-get-message",          # Google official — one message, plaintext body
    "-search-threads",       # Google official — subjects and snippets
    "-list-drafts",          # Google official — draft bodies
    "-get-draft",            # Google official
    "-read-email",           # GongRzhe
    "-search-emails",        # GongRzhe
    "-get-gmail-message-content",        # taylorwilsdon
    "-get-gmail-messages-content-batch", # taylorwilsdon
    "-get-gmail-thread-content",         # taylorwilsdon
    "-get-gmail-threads-content-batch",  # taylorwilsdon
    "-search-gmail-messages",            # taylorwilsdon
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
# responses. Replace "pii-readers" with your IdP's group name at import time.
# object.get chains mean a missing subject/claims/groups claim is never
# exempt: the grant fails closed and redaction applies.
# -----------------------------------------------------------------------------

exempt_groups := {"pii-readers"}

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

# US SSN in the canonical hyphenated form only. Bare 9-digit runs collide with
# long numeric IDs and raw phone digits, so they are deliberately not matched.
ssn_pattern := `\b\d{3}-\d{2}-\d{4}\b`

# 16-digit card-shaped runs in 4x4 groups with optional space/hyphen
# separators. Candidates are only redacted after passing the Luhn check below —
# a matching shape alone is not enough.
pan_pattern := `\b\d{4}[- ]?\d{4}[- ]?\d{4}[- ]?\d{4}\b`

# IBAN in contiguous ISO 13616 form: two country letters (either case, since
# real IBANs are sometimes transmitted lowercased), two check digits, then
# 11-30 alphanumerics (15-34 chars total). Word-boundary anchored, so it never
# fires inside longer alphanumeric runs (base64 blobs, long IDs). Candidates
# are only redacted after passing the mod-97 checksum below, which keeps the
# looser letter class from adding false positives.
iban_pattern := `\b[A-Za-z]{2}[0-9]{2}[A-Za-z0-9]{11,30}\b`

# Separator-formatted US phone numbers (e.g. 206-555-0100, (206) 555-0100,
# +1 206.555.0100). Bare 10-digit runs are deliberately not matched.
phone_pattern := `(?:\+?1[-. ])?(?:\(\d{3}\)|\b\d{3})[-. ]\d{3}[-. ]\d{4}\b`

# -----------------------------------------------------------------------------
# Luhn check — validates card-shaped candidates so invoice/reference numbers
# that merely look like PANs are left alone.
# -----------------------------------------------------------------------------

digits_only(s) := regex.replace(s, `[^0-9]`, "")

luhn_contribution(d, parity) := d if { parity == 0 }

luhn_contribution(d, parity) := 2 * d if {
    parity == 1
    (2 * d) < 10
}

luhn_contribution(d, parity) := (2 * d) - 9 if {
    parity == 1
    (2 * d) >= 10
}

luhn_valid(digits) if {
    chars := split(digits, "")
    n := count(chars)
    total := sum([v |
        some i, c in chars
        v := luhn_contribution(to_number(c), (n - 1 - i) % 2)
    ])
    total % 10 == 0
}

# All card-shaped substrings of t that pass the Luhn check.
pan_candidates(t) := {c |
    some c in regex.find_n(pan_pattern, t, -1)
    luhn_valid(digits_only(c))
}

# -----------------------------------------------------------------------------
# ISO 13616 mod-97 check — validates IBAN-shaped candidates so ID-like
# alphanumeric tokens that merely look like IBANs are left alone.
# -----------------------------------------------------------------------------

# Numeric value of an IBAN character: digits map to themselves, letters to
# 10..35 (A=10 … Z=35).
iban_char_value(c) := to_number(c) if { regex.match(`^[0-9]$`, c) }

iban_char_value(c) := indexof("abcdefghijklmnopqrstuvwxyz", lower(c)) + 10 if {
    regex.match(`^[A-Za-z]$`, c)
}

# 10^k mod 97 for k = 0..67, precomputed because OPA's modulo loses precision
# above float64 magnitude, so the expanded IBAN digit string cannot be taken
# mod 97 as one big number. 68 entries covers the longest possible expansion
# (34 IBAN chars, all letters, at 2 digits each).
pow10_mod97 := [
    1, 10, 3, 30, 9, 90, 27, 76, 81, 34,
    49, 5, 50, 15, 53, 45, 62, 38, 89, 17,
    73, 51, 25, 56, 75, 71, 31, 19, 93, 57,
    85, 74, 61, 28, 86, 84, 64, 58, 95, 77,
    91, 37, 79, 14, 43, 42, 32, 29, 96, 87,
    94, 67, 88, 7, 70, 21, 16, 63, 48, 92,
    47, 82, 44, 52, 35, 59, 8, 80,
]

iban_valid(s) if {
    # Move the country code + check digits to the end and map every char to
    # its numeric value per ISO 13616.
    rearranged := concat("", [substring(s, 4, count(s) - 4), substring(s, 0, 4)])
    numeric := concat("", [d |
        some c in split(rearranged, "")
        d := sprintf("%d", [iban_char_value(c)])
    ])
    # Take the expanded number mod 97 digit-by-digit via the precomputed power
    # table — every intermediate value stays small and exact. A genuine IBAN
    # yields exactly 1.
    digit_chars := split(numeric, "")
    n := count(digit_chars)
    total := sum([v |
        some i, c in digit_chars
        v := to_number(c) * pow10_mod97[n - 1 - i]
    ])
    total % 97 == 1
}

# All IBAN-shaped substrings of t that pass the mod-97 check.
iban_candidates(t) := {c |
    some c in regex.find_n(iban_pattern, t, -1)
    iban_valid(c)
}

# -----------------------------------------------------------------------------
# Redaction steps — each is total over strings: it returns the input unchanged
# when its class doesn't apply, so the steps chain safely.
# -----------------------------------------------------------------------------

redact_ssn(t) := regex.replace(t, ssn_pattern, "[REDACTED-SSN]")

redact_pans(t) := out if {
    cands := pan_candidates(t)
    count(cands) > 0
    # Candidates contain only digits, spaces, and hyphens, so joining them into
    # an alternation of literals is regex-safe.
    literal := concat("|", sort([c | some c in cands]))
    out := regex.replace(t, literal, "[REDACTED-PAN]")
}

redact_pans(t) := t if { count(pan_candidates(t)) == 0 }

redact_ibans(t) := out if {
    cands := iban_candidates(t)
    count(cands) > 0
    # Candidates are purely alphanumeric, so the alternation is regex-safe.
    literal := concat("|", sort([c | some c in cands]))
    out := regex.replace(t, literal, "[REDACTED-IBAN]")
}

redact_ibans(t) := t if { count(iban_candidates(t)) == 0 }

redact_phones(t) := regex.replace(t, phone_pattern, "[REDACTED-PHONE]")

# Order matters: SSNs first (so a later pattern can never half-eat one), then
# Luhn-checked PANs (digit groups), then checksum-valid IBANs (alphanumeric,
# disjoint from the digit patterns), then separator-formatted phones.
redact_block(b) := redact_phones(redact_ibans(redact_pans(redact_ssn(b)))) if {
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
