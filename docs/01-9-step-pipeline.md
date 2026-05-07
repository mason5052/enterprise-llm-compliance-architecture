# 9-Step Pipeline: End-to-End Request Lifecycle

> The complete journey of an LLM query from user to response, with every gate, classifier, and audit point along the way.

---

## Why 9 Steps

The pipeline is decomposed into nine discrete steps because each step
addresses one specific class of failure or compliance requirement. A
shorter pipeline always sacrifices either auditability or fail-closed
semantics. A longer pipeline adds latency without adding safety. Nine
steps is the minimum that satisfies all of:

- Per-step audit logging (so any decision can be reconstructed)
- One-way escalation (no step can lower a sensitivity classification)
- Independent failure isolation (any step's failure has a defined
  fail-closed behavior)
- Both input and output gating (steps 1-7 are pre-LLM, steps 8-9 are
  post-LLM)
- Redaction before semantic classification (step 6 must run before any
  cloud LLM ever sees data)

## The Pipeline at a Glance

```
USER QUERY
    |
    v
+-----------------------------------------------------------+
| Step 1: Identity & Session Resolution                     |
+-----------------------------------------------------------+
    |
    v
+-----------------------------------------------------------+
| Step 2: Input Gate (keyword + entity extraction)          |
+-----------------------------------------------------------+
    |
    v
+-----------------------------------------------------------+
| Step 3: Hybrid Sensitivity Classification                 |
| (keyword axis + semantic axis -> max-fuse)                |
+-----------------------------------------------------------+
    |
    v
+-----------------------------------------------------------+
| Step 4: 3-Axis Access Policy Decision                     |
| (Entity x Domain x Role-Level -> ALLOW / DENY)            |
+-----------------------------------------------------------+
    |
    v  (DENY path: terminate, log, return policy message)
    |
    v
+-----------------------------------------------------------+
| Step 5: Query Routing                                     |
| (Local LLM | Cloud LLM | Hybrid)                          |
+-----------------------------------------------------------+
    |
    v
+-----------------------------------------------------------+
| Step 6: Redactor                                          |
| (PII / PHI / secrets stripped before any external call)   |
+-----------------------------------------------------------+
    |
    v
+-----------------------------------------------------------+
| Step 7: LLM Invocation                                    |
| (with structured tool / function call schema)             |
+-----------------------------------------------------------+
    |
    v
+-----------------------------------------------------------+
| Step 8: Output Gate                                       |
| (re-classify response, redact, enforce DLP rules)         |
+-----------------------------------------------------------+
    |
    v
+-----------------------------------------------------------+
| Step 9: Audit Sink + Memory Persistence                   |
| (S3 cold log + DynamoDB session + OpenSearch semantic)    |
+-----------------------------------------------------------+
    |
    v
USER RESPONSE
```

A Mermaid version of this diagram is at
[`../diagrams/9-step-pipeline.mmd`](../diagrams/9-step-pipeline.mmd).

---

## Step 1: Identity & Session Resolution

| Field | Value |
|-------|-------|
| **Purpose** | Authenticate the user, resolve their role(s), attach session context |
| **Input** | Raw HTTP request with auth header, conversation thread ID |
| **Output** | `RequestContext { user_id, role_level, domain_memberships[], session_id, prior_turns[] }` |
| **Latency budget** | <50ms |
| **Failure mode** | Auth fail -> 401, no audit record (intentionally pre-audit) |

**Why this is step 1, not step 0**: Auth is part of the pipeline, not
a layer above it. This means auth failures get the same audit treatment
as any other denial -- no parallel code path. Every subsequent step
assumes `RequestContext` is populated and trusted.

**Common mistake**: Treating session memory as "context the LLM sees."
It isn't. Session memory is a *retrieval* input to step 2, and the
retrieved content is itself classified at step 3 just like the new
query. Otherwise, a sensitive prior turn poisons every future turn.

---

## Step 2: Input Gate (Keyword + Entity Extraction)

| Field | Value |
|-------|-------|
| **Purpose** | Fast deterministic pre-classification before any model call |
| **Input** | `RequestContext`, raw user query text |
| **Output** | `InputAnalysis { keyword_hits[], entities[], domain_hints[], preliminary_score }` |
| **Latency budget** | <20ms |
| **Failure mode** | Parser exception -> default to MAX_SENSITIVITY (fail-closed) |

This step is intentionally dumb. It is a regex + tokenizer + entity
recognizer. It does not call any LLM. It produces a *preliminary*
sensitivity score that step 3 may upgrade but never downgrade.

**Keyword categories** (sample, not exhaustive):
- `pii_indicators`: SSN, DOB, home address, government ID
- `financial_indicators`: revenue, margin, transaction amount
- `strategic_indicators`: M&A, layoff, restructure, long-term plan
- `infra_indicators`: server IP, credential, key, token

**Entity types extracted** (using a lightweight NER):
- Person, Organization, Location, Money, Percent, Date

The keyword and entity outputs feed step 3. They also feed step 4
(access policy) because some access rules are entity-based ("can this
user see queries about *Customer X*?").

---

## Step 3: Hybrid Sensitivity Classification

| Field | Value |
|-------|-------|
| **Purpose** | Determine the final sensitivity level: PUBLIC / INTERNAL / CONFIDENTIAL / SECRET |
| **Input** | `InputAnalysis` from step 2, raw query text |
| **Output** | `Classification { level, keyword_score, semantic_score, semantic_status, rationale }` |
| **Latency budget** | <300ms (semantic axis dominates) |
| **Failure mode** | Semantic UNKNOWN + keyword score >= threshold -> upgrade to SECRET |

This step is the single most important classifier in the system.
A full discussion lives at
[`03-hybrid-sensitivity-classification.md`](03-hybrid-sensitivity-classification.md).
Summary here:

```
keyword_axis  ->  level_kw  in {INTERNAL, CONFIDENTIAL, SECRET}
semantic_axis ->  level_sem in {INTERNAL, CONFIDENTIAL, SECRET, UNKNOWN}

final_level = MAX(level_kw, level_sem)

if level_sem == UNKNOWN and keyword_score >= 30:
    final_level = SECRET   # fail-closed upgrade
```

**Note: PUBLIC is not a final classification.** The minimum class in
production is INTERNAL. PUBLIC exists only as a transient classifier
output for fully-anonymous reference questions ("what is the OWASP
Top 10?") and is upgraded to INTERNAL before policy decision.

---

## Step 4: 3-Axis Access Policy Decision

| Field | Value |
|-------|-------|
| **Purpose** | Final ALLOW / DENY decision based on user role, query domain, classification level |
| **Input** | `RequestContext`, `Classification` |
| **Output** | `PolicyDecision { allow: bool, reason: str, applicable_rules[] }` |
| **Latency budget** | <30ms |
| **Failure mode** | Policy evaluation exception -> DENY |

The decision is made by intersecting three axes:

1. **Entity** -- which business unit or organizational entity does the
   query reference? (e.g., subsidiary A vs subsidiary B vs corporate)
2. **Domain** -- which functional domain? (e.g., Finance, HR,
   Operations, Engineering, Sales)
3. **Role Level** -- the user's role tier (Staff / Team Lead / Department
   Head / Executive)

A full matrix lives at
[`02-3-axis-access-policy.md`](02-3-axis-access-policy.md).

**Key invariant**: Policy is consulted *after* classification, not
before. This means the same user asking the same question on different
data may receive different decisions, because the *data being asked
about* is the load-bearing variable, not the user alone.

---

## Step 5: Query Routing

| Field | Value |
|-------|-------|
| **Purpose** | Decide whether the query goes to the local LLM, cloud LLM, or both |
| **Input** | `Classification`, `PolicyDecision` (must be ALLOW to reach this step) |
| **Output** | `RouteDecision { target: LOCAL \| CLOUD \| HYBRID, model_id, fallback_chain[] }` |
| **Latency budget** | <5ms |
| **Failure mode** | Unknown classification level -> route to LOCAL (most restrictive) |

| Classification | Default Target | Fallback |
|----------------|----------------|----------|
| INTERNAL | LOCAL | None |
| CONFIDENTIAL | LOCAL | Cloud-with-consent |
| SECRET | LOCAL | None (cloud forbidden) |

**Critical rule**: SECRET data NEVER leaves the local model. If local
fails on a SECRET query, the user gets a "system unavailable" message,
not a consent prompt for cloud escalation. The consent UI itself is
suppressed for SECRET. See
[`04-local-vs-cloud-fallback.md`](04-local-vs-cloud-fallback.md) for
the full silent-policy specification.

---

## Step 6: Redactor

| Field | Value |
|-------|-------|
| **Purpose** | Strip PII / PHI / credentials / secrets from anything that may leave the local environment |
| **Input** | Query text + retrieved context |
| **Output** | `RedactedPayload { text_with_redaction_spans, redaction_map }` |
| **Latency budget** | <100ms |
| **Failure mode** | Redactor exception -> abort to LOCAL-only routing |

The Redactor must run *before* any external API call. It must run
*after* classification because classification needs the raw text to
make a correct sensitivity judgment. Reordering these two steps is the
most common mistake in DIY implementations -- redacting first means
the classifier under-classifies because the sensitive markers are gone.

**What gets redacted** (sample):
- Email addresses, phone numbers, government IDs (SSN, NRIC, etc.)
- Credit card numbers, bank account numbers
- API keys, OAuth tokens, JWT bearer tokens
- Private IP addresses, internal hostnames
- Person names when paired with sensitive entities (e.g., "Person X
  diagnosed with condition Y")

**Redaction format**: `[REDACTED:CATEGORY]` markers preserve the
syntactic structure so the LLM can still produce coherent output:

```
"Mason Kim's email is mason@example.com"
->
"[REDACTED:PERSON]'s email is [REDACTED:EMAIL]"
```

The redaction map is preserved so step 8 (Output Gate) can reverse-
match if needed for legitimate echo-back, with policy approval.

---

## Step 7: LLM Invocation

| Field | Value |
|-------|-------|
| **Purpose** | Send the prepared prompt to the chosen LLM and collect the response |
| **Input** | `RedactedPayload`, `RouteDecision`, tool schemas, system prompt |
| **Output** | `LLMResponse { text, tool_calls[], finish_reason, token_usage, latency_ms }` |
| **Latency budget** | 1-30 seconds (model-dependent) |
| **Failure mode** | Timeout / 5xx / malformed JSON -> trigger step 5 fallback chain |

This is the only step where the actual model is called. Everything
before it is preparation; everything after is enforcement and audit.

**Structured output is mandatory.** Free-form text from the LLM cannot
pass step 8 reliably. The pipeline always sends a tool/function-call
schema, even for "chat" queries -- the wrapper enforces a JSON envelope
of:

```json
{
  "response_text": "...",
  "citations": [...],
  "self_classification": "INTERNAL | CONFIDENTIAL | SECRET",
  "uncertainty": 0.0
}
```

**Self-classification trick**: Asking the model to classify its own
output reduces step 8's false-negative rate. The model often knows when
it leaked something the redactor missed -- it just won't tell you
unless asked.

---

## Step 8: Output Gate

| Field | Value |
|-------|-------|
| **Purpose** | Re-verify the response is safe to return; redact again if needed |
| **Input** | `LLMResponse`, original `Classification`, `RequestContext` |
| **Output** | `FilteredResponse { final_text, redactions_applied[], gate_decision }` |
| **Latency budget** | <200ms |
| **Failure mode** | Gate exception -> return generic fallback message, log to incident queue |

The Output Gate is symmetric to step 3 (input classification). It
re-runs the same hybrid keyword + semantic classifier on the LLM's
response. If the response classification is *higher* than the input
classification, that is a signal that the model leaked something --
either retrieved data the user shouldn't see, or hallucinated content
above the user's clearance.

**Three possible gate outcomes**:
- `PASS` -- response unchanged, returned to user
- `REDACT_AND_PASS` -- specific spans redacted, response returned
- `BLOCK` -- response withheld, user gets "I cannot share that"

`BLOCK` always triggers an incident-queue write (separate from the
normal audit log) for security review. Repeated BLOCK on similar
queries is a classifier-tuning signal.

---

## Step 9: Audit Sink + Memory Persistence

| Field | Value |
|-------|-------|
| **Purpose** | Persist the complete request/response trace + update conversational memory |
| **Input** | All artifacts from steps 1-8 |
| **Output** | `AuditRecord { record_id, full_trace_url, summary }` |
| **Latency budget** | <500ms (async, does not block user response) |
| **Failure mode** | Audit write fail -> retry queue + alert; user response is NOT blocked |

The audit sink is fire-and-forget from the user's perspective but
guaranteed-once-eventually from the compliance perspective. The user
sees the response as soon as step 8 completes; the audit write happens
asynchronously to a durable queue.

**What gets logged** (full record):
- All step inputs and outputs
- All classifier scores (both axes)
- The policy rule(s) that fired
- The redaction map
- The LLM call (full prompt + full response, with redaction markers)
- Latency at each step
- Final user-visible response

**Three storage tiers**:

| Tier | Storage | Retention | Use Case |
|------|---------|-----------|----------|
| Hot | DynamoDB session table | 24h TTL | Live conversation context |
| Warm | OpenSearch index | 90 days | Semantic search, anomaly detection |
| Cold | S3 with Object Lock | 7 years | Compliance, legal, incident response |

A full discussion of audit design is in
[`06-audit-and-observability.md`](06-audit-and-observability.md).

---

## Inter-Step Invariants

These invariants hold across the entire pipeline. Any implementation
that violates one of these is broken:

| # | Invariant |
|---|-----------|
| 1 | Classification is monotonically non-decreasing through the pipeline (one-way escalation) |
| 2 | No step after step 6 sees raw PII / PHI / credentials |
| 3 | Audit log is written for every terminating outcome (ALLOW + response, DENY, BLOCK, error) |
| 4 | The user response is never blocked on audit write completion |
| 5 | SECRET classification at step 3 disqualifies cloud routing forever for that request, regardless of subsequent step outcomes |
| 6 | Step 4 DENY produces a user-visible policy message, NOT a generic error -- the user must know they were denied for policy reasons |
| 7 | Step 8 BLOCK produces a user-visible refusal that does NOT reveal what was blocked (avoids confirming the existence of sensitive content) |

## Latency Budget Summary

| Step | Budget | Cumulative |
|------|--------|------------|
| 1: Identity | 50ms | 50ms |
| 2: Input Gate | 20ms | 70ms |
| 3: Classification | 300ms | 370ms |
| 4: Policy | 30ms | 400ms |
| 5: Routing | 5ms | 405ms |
| 6: Redactor | 100ms | 505ms |
| 7: LLM | 1-30s | 1.5-30.5s |
| 8: Output Gate | 200ms | 1.7-30.7s |
| 9: Audit (async) | 500ms | (not on user path) |

**P99 user-visible latency target**: 5 seconds. The LLM call (step 7)
dominates. Everything else combined must stay under 1 second.

---

## What's Next

- See [`02-3-axis-access-policy.md`](02-3-axis-access-policy.md) for
  the policy decision matrix that step 4 implements.
- See [`03-hybrid-sensitivity-classification.md`](03-hybrid-sensitivity-classification.md)
  for the classifier internals at step 3.
- See [`04-local-vs-cloud-fallback.md`](04-local-vs-cloud-fallback.md)
  for the escalation flow when step 7 fails on a CONFIDENTIAL query.
