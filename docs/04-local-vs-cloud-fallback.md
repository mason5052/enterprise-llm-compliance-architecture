# Local vs Cloud Fallback: Escalation Flow with User Consent

> Why some queries cannot be answered locally, why escalating them to a
> cloud model is operationally complex, and how user consent fits in.

---

## The Problem

Step 5 of the 9-step pipeline routes a request to one of three places:

1. The **local model** (self-hosted, on-prem or private VPC, with full
   data residency control).
2. A **cloud model** (managed service, with vendor-hosted inference and
   weaker data residency).
3. **Deny** (no model can serve this request safely).

Most queries should stay local. A small but operationally significant
fraction need to escalate to a cloud model -- typically because the
local model failed (tool-loop, timeout, malformed output) and the user
explicitly accepts the trade-off of sending de-identified data to an
external vendor.

Escalation is the most complex flow in the architecture for three
reasons:

1. It crosses a trust boundary (data leaves the organization's
   infrastructure).
2. It requires explicit, recorded user consent per query (not blanket
   consent).
3. It must be reversible without breaking the audit invariants.

---

## Why Local-First

The default route is local for several non-negotiable reasons:

| Reason | Detail |
|--------|--------|
| Data residency | Cloud models often process data in jurisdictions outside the user's home region. Local models don't. |
| Vendor-side logging | Cloud vendors log requests for safety/abuse review. Even with "no training" promises, the data is briefly stored on their side. |
| Latency floor | Local models avoid round-trip to a public endpoint. P50 latency is typically 200-500ms lower. |
| Cost predictability | Local inference is fixed CapEx/OpEx. Cloud is per-token, which scales unpredictably with user behavior. |
| Compliance posture | Many regulated industries (finance, healthcare, defense) treat any data leaving the perimeter as a notifiable event. |

The bar for cloud escalation is therefore high: it must be both
**necessary** (local cannot serve the request) and **consented**
(user actively approves).

---

## The Routing Decision

Routing is a function of three inputs from earlier steps:

```
route(classification, policy_decision, local_health) -> RouteDecision

RouteDecision = LOCAL | CLOUD_PENDING_CONSENT | DENY
```

**Decision table** (synthetic):

| Classification | Policy | Local Health | Decision |
|----------------|--------|--------------|----------|
| INTERNAL | ALLOW | OK | LOCAL |
| INTERNAL | ALLOW | DEGRADED | LOCAL (retry on degraded local) |
| CONFIDENTIAL | ALLOW | OK | LOCAL |
| CONFIDENTIAL | ALLOW | LOCAL_FAILED | CLOUD_PENDING_CONSENT |
| SECRET | ALLOW | OK | LOCAL |
| SECRET | ALLOW | LOCAL_FAILED | DENY (silent, no consent offer) |
| any | DENY | any | DENY |

The most important row is the second-to-last. **A SECRET query that
the local model cannot answer is silently denied** -- the user is
shown the standard local-failure message, and no cloud-escalation
consent card is presented. This is intentional: SECRET data must not
leave the perimeter under any circumstance, and even surfacing the
*option* to escalate would create pressure on the user to approve it.

---

## What "Local Failed" Actually Means

The local model fails in several distinct ways. Each is detected by
the routing layer with explicit signals, never by best-effort
heuristics.

| Failure Mode | Detection | Action |
|--------------|-----------|--------|
| Timeout | Request exceeds deadline (e.g., 30s) | Retry once; if retry fails, mark LOCAL_FAILED. |
| HTTP 5xx from local inference | Status code >= 500 | Mark LOCAL_FAILED immediately. |
| Empty response | Model returns zero tokens | Mark LOCAL_FAILED (likely tokenizer/sampling failure). |
| Tool-loop | Same tool called >N times in a row | Mark LOCAL_FAILED with reason "tool_loop_limit". |
| Malformed response | Response fails downstream Output Gate parsing | Retry once; if same, mark LOCAL_FAILED. |
| Local unreachable | Network error, connection refused | Mark LOCAL_FAILED with reason "unreachable". |

Each failure mode is logged with a concrete reason code that surfaces
in the user-visible message ("tool 호출 한도 도달", "응답이 비어있음",
etc.). Generic "something went wrong" messages are forbidden; they
generate support tickets that consume security-team time.

---

## Consent Flow: The 3-Button Card

When a CONFIDENTIAL query has LOCAL_FAILED, the user is shown a consent
card with exactly three buttons:

1. **Send to external AI** (primary, requires explicit click)
2. **Cancel** (dismiss without escalation)
3. **Ask differently** (opens an inline text input to retry with a
   different question, abandoning the original query)

The card body shows:

- The vendor + model that would receive the query (e.g., "Claude Sonnet
  4.5 via Anthropic"). The vocabulary is **vendor-facing**, not
  infrastructure-facing -- the words "Bedrock", "OpenAI API", or any
  cloud provider name are deliberately absent.
- The classification rationale (gray subtext): why the query was
  flagged CONFIDENTIAL. This is for transparency, not negotiation --
  the user cannot override the classification.
- A short summary of what will be sent: redacted query text, no
  conversation history, no PII.

**Sample consent card payload** (synthetic):

```json
{
  "consent_token": "01J7K3M4N5P6Q7R8S9T0V1W2X3",
  "ttl_seconds": 600,
  "vendor_display": "Anthropic",
  "model_display": "Claude Sonnet 4.5",
  "classification_summary": {
    "level": "CONFIDENTIAL",
    "rationale_short": "Financial data referenced indirectly."
  },
  "what_will_be_sent": {
    "query_redacted_preview": "What is the [REDACTED] for [REDACTED] in Q4?",
    "history_included": false,
    "pii_stripped": true
  },
  "buttons": [
    {"id": "approve", "label": "Send to external AI", "style": "primary"},
    {"id": "cancel", "label": "Cancel", "style": "secondary"},
    {"id": "pivot",  "label": "Ask differently", "style": "tertiary"}
  ]
}
```

**Token semantics**:

- The `consent_token` is a ULID generated when the card is rendered.
- TTL is 10 minutes. After that, the token is invalid and the user
  must re-trigger the failure flow to get a new card.
- The token is stored in DynamoDB (`consent-tokens` table in the
  reference deployment) with table-level PITR and Stream NEW_IMAGE
  for audit reconstruction.
- One token = one cloud invocation. The token is consumed on cloud
  invocation and cannot be replayed.

---

## Three User Outcomes

Each button results in a distinct downstream flow.

### Outcome 1: Approve

```
User clicks "approve"
  -> Token validated (exists, not expired, not consumed)
  -> History sanitization: drop all prior turns
  -> Redactor re-runs on the query (PII strip, name strip, ID strip)
  -> Cloud model invoked with redacted query only
  -> Response flows through Output Gate (same as local response)
  -> Token marked consumed
  -> Audit log entry: consent_approved + cloud_invoked
```

**Critical detail**: history sanitization. The conversation history
that the local model had is NOT forwarded to the cloud model. The
cloud model sees a single-turn query, redacted. This prevents prior-
turn data leakage, where a user discusses something CONFIDENTIAL, then
asks an INTERNAL follow-up that escalates -- the cloud model would
otherwise see the full prior conversation.

### Outcome 2: Cancel

```
User clicks "cancel"
  -> Token marked consumed
  -> User sees the original local-failure message
  -> No cloud invocation
  -> Audit log entry: consent_denied
```

The user is back where they started, with the local-failure message
visible. No data has left the perimeter.

### Outcome 3: Pivot ("Ask differently")

```
User clicks "pivot"
  -> Inline text input appears
  -> Original query is abandoned (token consumed, marked pivoted)
  -> User types a new question
  -> New question is posted to /messages as a fresh request
  -> New request goes through full 9-step pipeline from step 1
  -> Audit log entry: consent_pivoted (with original query hash for
     correlation, not the original query text)
```

The pivot path is important because it prevents the consent card from
becoming a forced-yes/no dialog. Often a user realizes their question
was poorly phrased; pivot lets them restart without re-prompting them
to escalate.

---

## Consent Tokens: Storage and Lifecycle

The token store is a single DynamoDB table with these properties:

| Property | Value |
|----------|-------|
| Partition key | `consent_token` (ULID, string) |
| TTL attribute | `ttl` (epoch seconds, 10 min from creation) |
| PITR | Enabled |
| Stream | NEW_IMAGE |
| Billing | PAY_PER_REQUEST |
| Encryption | SSE with managed KMS key |

**Why DynamoDB instead of Redis or in-memory**:

- **Persistence**: tokens must survive Lambda redeployment.
- **Audit**: PITR + Stream provides reconstruction of the consent
  history for any time range.
- **Multi-region**: Global Tables can replicate consent state across
  regions if needed (not used in the reference deployment but the
  option is preserved).

**Token lifecycle states** (synthetic enum):

```
CREATED   -> rendered to user, awaiting click
APPROVED  -> user clicked approve, cloud invocation in flight
CONSUMED  -> cloud invocation complete (success or failure)
DENIED    -> user clicked cancel
PIVOTED   -> user clicked pivot
EXPIRED   -> 10 min TTL elapsed without click
```

State transitions are append-only in the audit log, so the full path
from CREATED to terminal is reconstructable.

---

## What the Cloud Model Receives

The cloud-bound payload is intentionally minimal. The Redactor (step
6) re-runs with strict mode enabled, producing a payload like:

**Sample cloud invocation** (synthetic):

```json
{
  "model": "claude-sonnet-4.5",
  "messages": [
    {
      "role": "system",
      "content": "You are a helpful assistant. Your response will be filtered before reaching the user."
    },
    {
      "role": "user",
      "content": "What is the [REDACTED] for [REDACTED] in Q4?"
    }
  ],
  "max_tokens": 4096,
  "temperature": 0.2,
  "metadata": {
    "consent_token": "01J7K3M4N5P6Q7R8S9T0V1W2X3"
  }
}
```

**What is NOT sent**:

- Conversation history (zero prior turns).
- User identity (no email, no name, no employee ID).
- Entity / domain / role-level metadata (no `SUB-A`, `FIN`, `EXEC`).
- Real names, IPs, account IDs, schema names, customer identifiers.
- The reasoning of why the local model failed.

**What IS sent**:

- The redacted query text.
- A minimal system prompt (no organizational context).
- The consent token (in metadata only, for vendor-side correlation if
  the vendor offers it).

---

## Output Gate on Cloud Responses

Cloud-model responses go through the same Output Gate as local
responses (step 8 of the pipeline). Specifically:

1. Re-classify the response with the hybrid classifier.
2. Compare to `max(request_classification, response_classification)`
   per the one-way escalation invariant.
3. Redact spans of high-sensitivity content.
4. Store the filtered response in the user's session history with
   `source="external_ai"` and the vendor/model display strings.

The cloud response may be **truncated** if it exceeds a configured
token limit (e.g., 3000 tokens). Truncation rule:

```
if response_tokens > EXTERNAL_TURN_TRUNCATE_TOKEN_LIMIT:
    head = first 1500 tokens
    tail = last 1500 tokens
    middle_marker = "[...truncated, {N} tokens omitted...]"
    truncated_text = head + middle_marker + tail
    full_text -> S3 offload at external-ai-fulltext/{token}.txt
```

`[REDACTED]` spans MUST be preserved verbatim through truncation. The
truncation logic recognizes `[REDACTED]` markers and treats them as
atomic units that cannot be split.

---

## Continuity for Subsequent Turns

After a cloud response is rendered, the next user turn returns to the
local model. To prevent the local model from being confused by the
prior cloud response, a system marker is prepended to the next turn's
context:

**Sample continuation marker** (synthetic):

```
[The previous assistant turn was authored by an external AI
(Anthropic Claude Sonnet 4.5). Do not claim to have called local
tools or action groups for that turn.]
```

This marker tells the local model: "the previous assistant turn was
written by an external system; do not claim to have called your own
tools." Without this marker, the local model often hallucinates that
it had performed the cloud-side reasoning itself, which produces
follow-up turns that contradict what the external AI actually did.

---

## Kill Switches

Two environment-variable flags govern escalation:

| Flag | Effect |
|------|--------|
| `ESCALATION_ENABLED=false` | Full revert: local failure surfaces the standard error message; no consent card; no cloud invocation possible. |
| `SEMANTIC_CLASSIFIER_ENABLED=false` | Keyword-only classification. Escalation still works for CONFIDENTIAL queries, but classification accuracy drops to keyword-only. |

These are deliberately runtime flags, not code changes. Incident
response must be able to disable escalation in seconds without a
deployment.

---

## Failure Modes of the Escalation Path

The escalation flow itself can fail. Each failure has an explicit
behavior:

| Failure | Behavior |
|---------|----------|
| Token store unreachable | Fail closed: refuse to issue tokens, surface generic error. |
| Token store latency spike | Refuse to issue tokens older than 1 second of round-trip; surface error. |
| Cloud vendor 5xx | Mark token consumed, log failure, surface "external AI is unavailable" to user. |
| Cloud vendor timeout | Same as 5xx. Token consumed; user does NOT get a free retry. |
| Output Gate denies cloud response | Surface the standard denial message; cloud response is logged in audit but not in user session. |
| Replay attempt (token already consumed) | Reject with HTTP 409; log as suspicious. |
| Token expired | Reject with HTTP 410; user must re-trigger to get a new token. |

The "no free retry on cloud failure" rule is intentional: it prevents
attackers from looping over a transient cloud failure to re-issue
tokens.

---

## Audit Invariants

Every consent flow produces these audit records:

1. **Consent card rendered** -- at the moment the user is shown the
   card, before any click.
2. **Consent state transition** -- one record per state change
   (CREATED -> APPROVED, etc.).
3. **Cloud invocation** -- the redacted payload sent (full text,
   logged for compliance reconstruction; this is one of the few cases
   where full-payload logging is required, because legal must be able
   to prove what data left the perimeter).
4. **Cloud response received** -- the response text, classification,
   Output Gate decision.
5. **User session update** -- the filtered text added to session
   history with vendor metadata.

All five records share the consent token ID, so a single query can be
reconstructed end-to-end by token.

---

## What's Next

- See [`05-deployment-architecture.md`](05-deployment-architecture.md)
  for how the Lambda + DynamoDB + S3 + cloud-model integration is
  actually deployed, including IAM and network topology.
- See [`06-audit-and-observability.md`](06-audit-and-observability.md)
  for the full audit log schema, including the consent flow records
  enumerated above.
- See [`../examples/consent-card.json`](../examples/consent-card.json)
  for a complete consent card payload sample.
