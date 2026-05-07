# Audit and Observability: What to Log, Where, Why

> The audit trail is load-bearing for compliance, legal, and incident
> response. This document defines what every request must produce,
> where it goes, and how to query it.

---

## The Three Audiences

Audit data has three distinct consumers, with different needs:

| Audience | Question They Ask | Latency Tolerance |
|----------|-------------------|-------------------|
| **Compliance** | "Show me every CONFIDENTIAL access by user X over the past quarter." | Hours to days. |
| **Legal / Incident Response** | "Reconstruct the exact decision sequence for request `01J7K3...`. What did we send to the cloud vendor at 14:23:45 UTC on 2026-05-06?" | Minutes to hours, but must be 100% complete. |
| **Engineering** | "Why did rule `fin-cross-entity-deny` start firing 10x more often this week?" | Seconds to minutes. |

A single audit pipeline serves all three by writing to three storage
tiers with different access patterns. See
[`05-deployment-architecture.md`](05-deployment-architecture.md) for
the storage layout.

---

## What Counts as an Audit Event

Every step of the 9-step pipeline emits at least one audit event, plus
several events for the consent flow. The full event-type enum:

```python
class AuditEventType(str, Enum):
    # Pipeline steps
    request_received       = "request_received"
    identity_resolved      = "identity_resolved"
    input_classified       = "input_classified"
    policy_decision        = "policy_decision"
    route_decision         = "route_decision"
    redaction_applied      = "redaction_applied"
    llm_invoked            = "llm_invoked"
    output_filtered        = "output_filtered"
    audit_finalized        = "audit_finalized"

    # Consent flow
    consent_card_rendered  = "consent_card_rendered"
    consent_state_change   = "consent_state_change"
    cloud_invoked          = "cloud_invoked"
    cloud_response         = "cloud_response"

    # Operational
    classifier_unknown     = "classifier_unknown"
    rule_matched           = "rule_matched"
    redaction_failed       = "redaction_failed"
    output_gate_redacted   = "output_gate_redacted"
```

Every event shares a common envelope so cross-event correlation is
trivial.

**Sample audit envelope** (synthetic):

```json
{
  "schema_version": "1.0",
  "request_id": "01J7K3M4N5P6Q7R8S9T0V1W2X3",
  "event_seq": 4,
  "event_type": "policy_decision",
  "ts": "2026-05-06T14:23:45.123Z",
  "user_id_hash": "sha256:abcd1234ef567890...",
  "tenant_id": "tenant-001",
  "session_id": "sess-01J7K2N1V8W9X0Y1Z2A3B4C5D6",
  "payload": {
    "decision": "ALLOW",
    "rule_id": "fin-cross-entity-deny",
    "rule_match_axis": ["query_domain", "user_role_max"],
    "classification": {
      "level": "CONFIDENTIAL",
      "keyword_score": 25,
      "semantic_status": "OK",
      "semantic_rationale": "References Q4 financial data."
    }
  }
}
```

**Envelope rules**:

- `request_id` is a ULID (lexicographically sortable, includes
  timestamp prefix). All events for one user request share the same
  ID.
- `event_seq` is a monotonic integer per `request_id`. The full event
  history for a request can be reconstructed by sorting on
  `(request_id, event_seq)`.
- `ts` is ISO 8601 UTC with millisecond precision. The audit writer
  always uses UTC; local-time conversions happen at query time only.
- `user_id_hash` is `sha256(user_id || tenant_salt)`. Raw user IDs
  never appear in audit envelopes; reverse lookup requires the salt
  (held in a separate KMS-encrypted store with limited access).
- `tenant_id` is the only field that allows cross-tenant audit
  queries. Operationally it is locked to a single tenant per query.

---

## Per-Step Audit Detail

Each step produces an event with step-specific payload fields beyond
the envelope.

### Step 1: `identity_resolved`

```json
{
  "user_id_hash": "...",
  "primary_entity": "SUB-A",
  "secondary_entities": ["JV-X"],
  "domain_memberships": ["FIN", "OPS"],
  "role_level": "DEPT",
  "auth_method": "saml-okta",
  "auth_strength": "strong"
}
```

`auth_strength` is one of `weak | strong | mfa`. The policy engine
can require `mfa` for SECRET access regardless of role level.

### Step 2: `input_classified`

```json
{
  "query_length_chars": 142,
  "query_length_tokens_est": 36,
  "keyword_axis": {
    "level": "CONFIDENTIAL",
    "score": 25,
    "matched_categories": ["financial_confidential"]
  },
  "semantic_axis": {
    "level": "CONFIDENTIAL",
    "status": "OK",
    "rationale": "References Q4 financial data.",
    "raw_response_hash": "sha256:..."
  },
  "fused_level": "CONFIDENTIAL"
}
```

The `raw_response_hash` is a hash of the classifier output for
reproducibility checks; the raw output is not stored at this tier
(it is stored in the cold tier for 7 years).

### Step 4: `policy_decision`

See the worked example in the envelope sample above. The full payload
also includes:

```json
{
  "decision": "ALLOW",
  "rule_id": "fin-cross-entity-deny",
  "rule_match_axis": ["query_domain", "user_role_max"],
  "alternative_rules_considered": [
    {"rule_id": "default-deny", "would_match": true, "shadowed_by": "fin-cross-entity-deny"}
  ]
}
```

The `alternative_rules_considered` array enables shadow-rule analysis:
which rules WOULD have matched if the matching rule had not been
present. This is critical for safe rule modification -- the impact
of removing a rule can be predicted from this data alone.

### Step 5: `route_decision`

```json
{
  "route": "LOCAL",
  "local_health": "OK",
  "alternative_route_if_failed": "DENY"
}
```

For `route="CLOUD_PENDING_CONSENT"`, the payload includes the
classifier rationale that justified offering escalation, plus the
vendor / model display strings.

### Step 6: `redaction_applied`

```json
{
  "input_redactions": [
    {"span_start": 12, "span_end": 27, "type": "EMPLOYEE_NAME"},
    {"span_start": 45, "span_end": 56, "type": "EMAIL"}
  ],
  "redaction_count": 2,
  "redactor_version": "2.4.1"
}
```

Redaction spans are character offsets, not the original strings. The
original strings are recoverable only from the cold-tier S3 archive,
and only by users with `audit-deep-access` IAM role.

### Step 7: `llm_invoked`

```json
{
  "model": "local-qwen-35b-awq",
  "model_version": "2026-04-15",
  "input_tokens": 142,
  "output_tokens": 480,
  "latency_ms": 1240,
  "tool_calls_count": 1,
  "finish_reason": "stop"
}
```

`finish_reason` is one of `stop | length | tool_call | error`. The
`error` case is correlated with the `local_failure` event in step 5.

### Step 8: `output_filtered`

```json
{
  "response_classification": {
    "level": "CONFIDENTIAL",
    "fused_via": "max_request_response"
  },
  "output_redactions": [
    {"span_start": 0, "span_end": 0, "type": "NONE"}
  ],
  "decision": "ALLOW",
  "characters_emitted": 1843
}
```

If the Output Gate denies (e.g., response classified higher than
user clearance), the `decision` is `DENY` and `characters_emitted` is
`0`. The denied response text is NOT in this audit event but IS
written to the cold-tier archive.

### Step 9: `audit_finalized`

```json
{
  "total_latency_ms": 2147,
  "step_breakdown": {
    "identity": 32,
    "input_gate": 18,
    "classification": 1240,
    "policy": 5,
    "routing": 8,
    "redaction": 22,
    "llm": 720,
    "output_gate": 95,
    "audit": 7
  }
}
```

This is the operational engineering view: where did time go on this
request?

---

## Consent Flow Audit

The consent flow produces its own event series, all sharing the
`consent_token` for correlation:

```
consent_card_rendered      -> token created
consent_state_change       -> CREATED -> APPROVED
cloud_invoked              -> redacted payload sent to vendor
cloud_response             -> response received, classification
output_filtered            -> Output Gate decision
consent_state_change       -> APPROVED -> CONSUMED
audit_finalized            -> total latency
```

A consent flow can also produce a denial sequence:

```
consent_card_rendered
consent_state_change       -> CREATED -> DENIED
audit_finalized
```

Or a pivot sequence:

```
consent_card_rendered
consent_state_change       -> CREATED -> PIVOTED
audit_finalized
... separate request ...   -> the pivoted question gets its own request_id
```

All consent events include the `consent_token` so a single token
reconstructs to the full user journey.

---

## Storage Tier Behavior

Each event is written to all three tiers, with different lifecycles.

| Tier | Storage | Retention | Query Pattern |
|------|---------|-----------|---------------|
| Hot | DynamoDB `audit-recent` | 7 days (TTL) | Lookup by `request_id` |
| Warm | OpenSearch `audit-events` | 90 days (ILM) | Full-text + aggregation |
| Cold | S3 `audit-archive` | 7 years (Object Lock) | Compliance reconstruction |

**Write path**:

```
Lambda emits event
  -> SQS queue (decouples from request path)
  -> audit-writer Lambda
     -> DynamoDB.PutItem (hot)
     -> OpenSearch.index (warm; via DDB stream Lambda, async)
     -> S3.PutObject (cold, gzip-compressed batches every 60s)
```

The cold-tier write is batched per-minute to reduce S3 PUT costs.
Each batch is a single gzipped JSONL file containing all events for
that minute, named `archive/YYYY/MM/DD/HH/MM.json.gz`.

---

## Sample Compliance Queries

### "All CONFIDENTIAL accesses by user X in Q1 2026"

```
GET audit-events/_search
{
  "query": {
    "bool": {
      "must": [
        {"term": {"user_id_hash": "sha256:abcd..."}},
        {"term": {"payload.decision": "ALLOW"}},
        {"term": {"payload.classification.level": "CONFIDENTIAL"}},
        {"range": {"ts": {
          "gte": "2026-01-01T00:00:00Z",
          "lte": "2026-03-31T23:59:59Z"
        }}}
      ]
    }
  },
  "size": 1000,
  "sort": [{"ts": "asc"}]
}
```

If the result spans more than 90 days, the query falls back to the
cold tier, which requires a different tool (Athena over S3 archive
files).

### "Why did rule X fire 10x more this week?"

```
GET audit-events/_search
{
  "query": {
    "bool": {
      "must": [
        {"term": {"event_type": "rule_matched"}},
        {"term": {"payload.rule_id": "fin-cross-entity-deny"}},
        {"range": {"ts": {"gte": "now-7d"}}}
      ]
    }
  },
  "aggs": {
    "by_day": {
      "date_histogram": {"field": "ts", "calendar_interval": "day"},
      "aggs": {
        "by_user_role": {
          "terms": {"field": "payload.user_role_level"}
        }
      }
    }
  }
}
```

The aggregation surfaces the role-level distribution per day,
isolating the cohort that drove the spike.

### "Reconstruct request `01J7K3M4N5P6Q7R8S9T0V1W2X3` end-to-end"

```
GET audit-events/_search
{
  "query": {"term": {"request_id": "01J7K3M4N5P6Q7R8S9T0V1W2X3"}},
  "sort": [{"event_seq": "asc"}],
  "size": 50
}
```

Returns the full event sequence in execution order. If this is older
than 90 days, the same request can be reconstructed from S3:

```
aws s3 cp s3://audit-archive/archive/2026/05/06/14/23.json.gz - \
  | gunzip \
  | jq 'select(.request_id == "01J7K3M4N5P6Q7R8S9T0V1W2X3")'
```

---

## What MUST Be Logged at Full Fidelity

Most fields are summaries (hashes, counts, classifications). The
following data MUST be logged at full fidelity to S3 cold tier, even
though they are not in the hot/warm tier:

1. **Cloud-bound payloads**. Every byte sent to a cloud vendor is
   logged. Legal must be able to prove what data left the perimeter.
2. **User original queries when classification = SECRET**. The
   classifier may have been wrong; the original query text is
   preserved for offline review.
3. **Output Gate denials**. The denied response text is preserved
   so engineering can debug false-positive denials.
4. **Classifier UNKNOWN events**. The full classifier raw output is
   preserved for offline tuning.

These are the only places where original user content lands in
storage. Everything else is summarized, hashed, or redacted before
write.

---

## What MUST NOT Be Logged

Symmetric exclusions, also load-bearing:

1. **Raw user IDs in hot/warm tier**. Always hashed.
2. **Production credentials**, even when they appear in the user's
   query. The Redactor strips these BEFORE the audit event is
   constructed; the audit event references the redaction span only.
3. **Cleartext tenant salt**, ever. The salt lives in KMS only.
4. **The original query when escalated to cloud**. Only the redacted
   query is in the cloud-invoked event payload.

These exclusions are tested with audit-log scrubber tests in CI: a
synthetic query containing test secrets is run through the pipeline
and the audit log is asserted to contain none of the secrets.

---

## Operational Dashboards

Engineering observability is layered on the same audit data. The core
dashboards:

| Dashboard | Source | Key Charts |
|-----------|--------|-----------|
| Pipeline latency | OpenSearch | P50/P95/P99 per step, stacked |
| Classification distribution | OpenSearch | Hourly breakdown by `fused_level` |
| Rule firing rates | OpenSearch | Top 20 rules by match count, per day |
| UNKNOWN classifier events | OpenSearch | Per hour, top user cohorts |
| Consent funnel | DynamoDB Streams | Approve / Cancel / Pivot percentages |
| Cloud cost tracking | OpenSearch + Cost Explorer | Cloud-invoked count x avg tokens, mapped to vendor cost |

Each dashboard has an alert on anomalous deviation. The most useful
alerts in practice:

- "UNKNOWN classifier rate jumped >2x" -- classifier prompt drift or
  adversarial campaign.
- "DENY rate jumped >3x" -- policy change had unintended effect.
- "P99 latency exceeded 6s for 5 min" -- inference instance degraded.
- "Consent approve rate < 20%" -- card UX is unclear or the
  escalation flow is being abused.

---

## Incident Response Checklist

When an incident is declared (data leak, policy bypass, classifier
failure), the IR runbook uses audit data in this sequence:

1. **Identify the time window** -- when did the incident start? Use
   operational dashboards to bound the time range.
2. **Pull the affected request IDs** -- query OpenSearch for events
   matching the incident pattern (e.g., specific user, specific
   rule, specific classification anomaly).
3. **Reconstruct each request** -- for each `request_id`, pull the
   full event sequence. If older than 90 days, pull from S3.
4. **Review redacted vs cleartext** -- determine whether the data
   actually left the perimeter (cloud_invoked events) or stayed
   internal.
5. **Notify legal** -- legal makes the disclosure-vs-no-disclosure
   call based on the IR findings.
6. **Patch and validate** -- after the fix, replay synthetic incident
   queries against the updated policy/classifier and assert the new
   behavior in golden tests.
7. **Postmortem with timeline** -- the audit log IS the timeline.
   No reconstruction from memory; reconstruction from data only.

The point of full audit fidelity is exactly this: a postmortem can
answer "what did the system actually do" with file-and-line precision.

---

## Schema Versioning

The audit envelope has a `schema_version` field. Schema changes
follow these rules:

1. **Additive changes** (new optional fields) bump the minor version
   (1.0 -> 1.1).
2. **Breaking changes** (renamed or removed fields) bump the major
   version (1.x -> 2.0) and require a migration plan.
3. **All consumers must handle missing optional fields gracefully.**
   Old records remain in cold storage for 7 years; queries must work
   across schema versions.

This is the slowest-moving part of the system; expect schema changes
roughly once per year, gated by compliance review.

---

## What's Next

- See [`../examples/audit-log-record.json`](../examples/audit-log-record.json)
  for a complete sample audit record covering the full 9-step pipeline
  for a single request.
- Return to [`../README.md`](../README.md) for the index of the
  reference architecture.
