# Deployment Architecture: Lambda, EC2, DynamoDB, S3, OpenSearch

> The AWS resource topology that hosts the 9-step pipeline, including
> compute, storage, network, IAM, and cost trade-offs.

---

## Scope

This document describes a reference deployment on AWS. The patterns
generalize -- the same topology is buildable on Azure (Functions +
NV-series VMs + Cosmos DB + Blob Storage + Cognitive Search) or GCP
(Cloud Functions + GPU VMs + Firestore + Cloud Storage + Vertex AI
Search). AWS is used here because it is the most common deployment
target in regulated US enterprises.

The deployment is split into three planes:

1. **Control plane** -- Lambda-based stateless request handlers and
   serverless compute. Scales to zero when idle.
2. **Data plane** -- DynamoDB (hot), OpenSearch (warm), S3 (cold) for
   audit/session/consent storage.
3. **Inference plane** -- EC2 GPU instance(s) running the local model.
   Stateful, cost-dominant, scheduled to active hours.

---

## High-Level Topology

```
                  +--------------------------------------+
                  |  User (browser, Slack, Teams, etc.)  |
                  +-------------------+------------------+
                                      |
                                      | HTTPS
                                      v
                  +-------------------+------------------+
                  |          Application Frontend         |
                  |   (web app, chat bot, IDE plugin)    |
                  +-------------------+------------------+
                                      |
                                      | HTTPS, signed
                                      v
                  +-------------------+------------------+
                  |          API Gateway (HTTPS)          |
                  +-------------------+------------------+
                                      |
                                      v
                  +-------------------+------------------+
                  |       Policy Gateway Lambda           |
                  |   (Python 3.12, 1024MB, 30s timeout)  |
                  |   Steps 1-5 of the 9-step pipeline    |
                  +-+----------+-------------+------------+
                    |          |             |
                    |          |             |
                    v          v             v
          +---------+--+  +----+----+   +----+----------+
          | DynamoDB   |  |   S3    |   |  Inference EC2|
          | hot tier   |  | cold    |   |  (GPU, vLLM)  |
          | (consent,  |  | tier    |   |  port 8080    |
          |  sessions, |  | (policy |   |  AWQ INT4     |
          |  audit)    |  |  cfg,   |   +---------------+
          +------------+  |  audit  |
                          |  archv) |
                          +---------+
                                      ^
                                      |
                  +-------------------+------------------+
                  |        OpenSearch (warm tier)         |
                  |  (audit search index, 90-day TTL)     |
                  +---------------------------------------+
```

The vertical lines are not network paths; they are logical
relationships. All Lambda-to-AWS-service traffic uses VPC endpoints
where available (DynamoDB, S3) to avoid crossing the public internet.

---

## Component Inventory

| Component | AWS Service | Reference Sizing | Purpose |
|-----------|-------------|------------------|---------|
| API Gateway | API Gateway HTTP API | $1/M req | TLS termination, request signing |
| Policy Gateway | Lambda | 1024MB, 30s timeout | Stateless pipeline steps 1-5 |
| Redactor | Lambda | 1024MB, 15s timeout | Step 6 PII strip |
| Audit writer | Lambda | 512MB, 10s timeout | Step 9 fan-out to DDB/S3/OS |
| Hot store | DynamoDB | PAY_PER_REQUEST | Consent tokens, sessions, recent audit |
| Warm store | OpenSearch | 3 x t3.medium.search | Audit query index, 90-day retention |
| Cold store | S3 | Standard + Glacier | Policy config, audit archive (7y) |
| Local inference | EC2 g6e.xlarge | NVIDIA L40S 48GB | Self-hosted LLM (vLLM AWQ INT4) |
| Cloud inference | (Bedrock / OpenAI / Anthropic) | per-token | Escalation target |

---

## Lambda Functions

The control plane is decomposed into small Lambdas, each owning a
narrow concern. This is deliberate -- a single monolithic Lambda
would be hard to update in a partial-rollback incident.

### `policy-gateway-lambda`

**Owns**: Steps 1-5 of the 9-step pipeline.

| Property | Value |
|----------|-------|
| Runtime | Python 3.12 |
| Memory | 1024 MB |
| Timeout | 30 seconds |
| Environment | `ENVIRONMENT=dev|prod`, `ESCALATION_ENABLED`, `SEMANTIC_CLASSIFIER_ENABLED` |
| Concurrency | Reserved 100 in prod |

**Why memory=1024MB**: keyword config is loaded into memory at cold
start (~5MB for the YAML file plus indexes). Sub-1GB instances see
slower cold start due to CPU allocation scaling with memory in Lambda.

**Why timeout=30s**: covers the worst-case local inference round-trip
(20s) plus pipeline overhead. Anything beyond 30s is a clear
infrastructure failure, not a slow user query.

### `redactor-lambda`

**Owns**: Step 6 (PII redaction) for both local-bound and cloud-bound
payloads.

| Property | Value |
|----------|-------|
| Runtime | Python 3.12 |
| Memory | 1024 MB |
| Timeout | 15 seconds |

Separated from `policy-gateway-lambda` because the PII libraries
(spaCy, regex catalogs, name lists) are large and benefit from being
versioned independently.

### `audit-writer-lambda`

**Owns**: Step 9 (audit fan-out).

| Property | Value |
|----------|-------|
| Runtime | Python 3.12 |
| Memory | 512 MB |
| Timeout | 10 seconds |
| Trigger | SQS queue (decouples audit writes from user request path) |

Audit writes are async via SQS. This is the one place where async is
acceptable, because the audit record is durable in the SQS queue from
the moment of enqueue. The user-facing path does not block on audit
write completion.

### `escalation-lambda`

**Owns**: Cloud-model invocation (when consent is approved).

| Property | Value |
|----------|-------|
| Runtime | Python 3.12 |
| Memory | 1024 MB |
| Timeout | 240 seconds (cloud model streaming tolerance) |
| Concurrency | Reserved 20 (cap on concurrent cloud invocations) |

The reserved concurrency is intentional. It caps the maximum number
of in-flight cloud invocations, which:

1. Bounds cost in the worst case (e.g., a runaway client looping
   approve clicks).
2. Provides a natural rate limit against the cloud vendor.
3. Makes cost forecasting predictable.

---

## Local Inference EC2

The local model runs on a single GPU instance (or a small fleet for
HA, depending on traffic).

| Property | Value |
|----------|-------|
| Instance type | `g6e.xlarge` |
| GPU | NVIDIA L40S 48GB |
| OS | Deep Learning AMI Ubuntu 22.04 (pre-installed CUDA, drivers) |
| Inference engine | vLLM 0.x with AWQ INT4 quantization |
| Model size at quant | 13B-35B (depending on accuracy/cost target) |
| KV cache | fp8_e4m3 (saves ~50% KV cache memory) |
| Listen port | 8080 (OpenAI-compatible API) |
| Public IP | None (private subnet only) |
| Schedule | ET 8:00 AM - PT 6:00 PM (~13 hr/day) via CloudWatch Events |

**Why on-demand instead of spot**: the inference instance must be
predictable. Spot interruptions during peak hours produce user-
visible failures that cascade into the consent-card flow. The
incremental cost of on-demand is ~$350/month, which is worth it for
SLA stability.

**Why scheduled (13 hr/day)**: the user base operates in a known time
window. Outside that window, the instance is stopped (not
terminated -- root volume is preserved with the model weights).
This cuts compute cost by ~46% with zero functional impact.

**Sample CloudWatch Events rule** (synthetic):

```json
{
  "Name": "inference-instance-start",
  "ScheduleExpression": "cron(0 12 ? * MON-FRI *)",
  "Description": "Start at 08:00 ET (12:00 UTC) on weekdays",
  "Targets": [{
    "Arn": "arn:aws:ssm:us-west-2::automation-definition/AWS-StartEC2Instance",
    "Input": "{\"InstanceId\":[\"i-XXXXXXXXXX\"]}"
  }]
}
```

---

## Storage Tiers

The audit / session / consent data fans out across three tiers.

### Hot: DynamoDB

Used for data accessed within minutes-to-hours of writing.

| Table | Partition Key | Sort Key | TTL | Notes |
|-------|---------------|----------|-----|-------|
| `consent-tokens` | `consent_token` (S, ULID) | -- | `ttl` (10 min) | PITR + Stream NEW_IMAGE |
| `user-sessions` | `session_id` (S) | `turn_seq` (N) | `ttl` (24 hr) | Conversation history |
| `audit-recent` | `request_id` (S) | `event_seq` (N) | `ttl` (7 days) | Recent audit, hot-path query |

**Sample DDB record (audit-recent)** (synthetic):

```json
{
  "request_id": "01J7K3M4N5P6Q7R8S9T0V1W2X3",
  "event_seq": 4,
  "ts": "2026-05-06T14:23:45.123Z",
  "event_type": "policy_decision",
  "user_id_hash": "sha256:abcd1234...",
  "decision": "ALLOW",
  "rule_id": "fin-cross-entity-deny",
  "classification": "CONFIDENTIAL",
  "ttl": 1747232625
}
```

`user_id_hash` is a SHA-256 of the user identifier with a per-tenant
salt. The raw user ID is never stored in DDB at this tier; the hash
is enough for correlation but not for identifying the user without
the salt.

### Warm: OpenSearch

Used for compliance team queries against 30-90 days of audit data.

| Index | Mapping | Retention |
|-------|---------|-----------|
| `audit-events` | flattened DDB schema + full-text on user_message | 90 days, ILM rollover |
| `consent-events` | full consent state machine | 90 days |

OpenSearch is fed from DynamoDB Streams via Lambda. The mapping
flattens nested fields so compliance can query with simple Kibana /
OpenSearch Dashboards queries.

**Cluster sizing** (synthetic): 3 x `t3.medium.search` for dev,
3 x `m6g.large.search` for prod. Storage 100GB per node.

### Cold: S3

Used for the legal-required 7-year retention.

| Bucket | Path | Storage Class | Object Lock |
|--------|------|---------------|-------------|
| `audit-archive` | `archive/YYYY/MM/DD/{ulid}.json.gz` | Standard -> Glacier (30d) -> Deep Archive (90d) | Compliance mode, 7 years |
| `policy-config` | `policies/{version}.yaml` | Standard | Retention only |
| `external-ai-fulltext` | `external-ai-fulltext/{token}.txt` | Standard | -- |

**Why Object Lock in Compliance mode**: legal cannot tolerate
deletion of audit records, even by privileged operators. Compliance
mode prevents deletion until the retention period elapses, even by
the AWS root account.

---

## VPC Topology

The Lambdas run inside a VPC to enable VPC endpoints for DynamoDB and
S3 (private connectivity, no NAT charges, faster).

```
VPC: 10.0.0.0/16
+-- Public subnet (10.0.1.0/24)         [NAT Gateway only]
+-- Private subnet AZ-a (10.0.10.0/24)  [Lambda, EC2 inference]
+-- Private subnet AZ-b (10.0.11.0/24)  [Lambda, EC2 inference replica]
+-- VPC endpoints
    +-- com.amazonaws.us-west-2.dynamodb (Gateway)
    +-- com.amazonaws.us-west-2.s3 (Gateway)
    +-- com.amazonaws.us-west-2.bedrock-runtime (Interface)
    +-- com.amazonaws.us-west-2.opensearch (Interface)
```

**Egress paths**:

- DynamoDB / S3: Gateway endpoint (no NAT, free).
- OpenSearch / Bedrock / external HTTPS: NAT Gateway in public subnet.
- External LLM vendors (Anthropic, OpenAI): NAT Gateway egress over
  HTTPS to public endpoints; allowed via egress security group only.

**Why split AZs**: the inference EC2 has a hot replica in a second
AZ for cluster failover. Lambda is regional and auto-distributes.

---

## IAM

Each Lambda has a minimal-privilege role. The reference set:

| Lambda | Permissions |
|--------|-------------|
| `policy-gateway-lambda` | DDB R/W on `consent-tokens`, `user-sessions`, `audit-recent`; S3 GetObject on `policy-config`; Lambda Invoke on `redactor-lambda`; SQS SendMessage to audit queue |
| `redactor-lambda` | None outside its own logging |
| `audit-writer-lambda` | SQS ReceiveMessage from audit queue; DDB PutItem on `audit-recent`; S3 PutObject on `audit-archive` (with Object Lock); OpenSearch document write |
| `escalation-lambda` | DDB R/W on `consent-tokens`; S3 PutObject on `external-ai-fulltext`; bedrock:InvokeAgent (or vendor equivalent) on the agent ARN |

**Sample IAM policy fragment for escalation-lambda** (synthetic):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "BedrockAgentInvoke",
      "Effect": "Allow",
      "Action": ["bedrock:InvokeAgent"],
      "Resource": "arn:aws:bedrock:us-west-2:111122223333:agent-alias/AGENT/ALIAS"
    },
    {
      "Sid": "ConsentTableCRUD",
      "Effect": "Allow",
      "Action": ["dynamodb:PutItem","dynamodb:GetItem","dynamodb:UpdateItem"],
      "Resource": "arn:aws:dynamodb:us-west-2:111122223333:table/consent-tokens"
    },
    {
      "Sid": "ExternalFulltextRW",
      "Effect": "Allow",
      "Action": ["s3:PutObject","s3:GetObject"],
      "Resource": "arn:aws:s3:::audit-archive/external-ai-fulltext/*"
    }
  ]
}
```

The example uses the synthetic account ID `111122223333`. No real
account IDs appear in this repo.

---

## CloudFormation Layout

The deployment is split across multiple CloudFormation stacks, each
with its own lifecycle:

| Stack | Resources | Lifecycle |
|-------|-----------|-----------|
| `network` | VPC, subnets, NAT Gateway, VPC endpoints | Long-lived, rarely changes |
| `data-stores` | DynamoDB tables, S3 buckets, OpenSearch | Long-lived, retain on delete |
| `lambdas` | All 4 Lambdas + IAM roles + SQS queue | Frequent updates |
| `inference` | EC2 launch template, scheduling rules | Quarterly model updates |
| `consent-tokens` | Standalone DDB table | DeletionPolicy: Retain |

The `consent-tokens` stack has `DeletionPolicy: Retain` and
`UpdateReplacePolicy: Retain` set explicitly. Accidental stack
deletion must NOT delete the table -- the table holds in-flight user
consent state.

---

## Cost Reference

The following is a rough reference for a dev environment with low
traffic (~10K requests/month). Actual costs depend on traffic shape
and region.

| Component | Monthly Cost (synthetic) |
|-----------|--------------------------|
| Lambda (4 functions, ~100ms avg) | $20 |
| API Gateway | $10 |
| DynamoDB (PAY_PER_REQUEST) | $30 |
| S3 (incl. Glacier transitions) | $15 |
| OpenSearch (3 x t3.medium) | $150 |
| EC2 g6e.xlarge (~13 hr/day, ~22 weekdays) | $530 |
| NAT Gateway + data egress | $50 |
| **Total** | **~$805/month dev** |

The inference EC2 dominates. For a prod environment, expect:

- Larger instance (g6e.2xlarge or 4xlarge): $1100-2200/month
- Hot replica for HA: 2x the inference cost
- More DDB / S3 / OS storage: $200-400/month

A reasonable prod estimate: **$3000-5000/month per region** for low-
to-mid traffic. This is the cost of running a code-centric LLM
gateway -- not cheap, but predictable, auditable, and compliant.

---

## Disaster Recovery

| Failure | Recovery |
|---------|----------|
| Single AZ outage | Lambda auto-routes to the other AZ; inference replica takes over within ~60s. |
| Full region outage | Cross-region DDB Global Tables (optional, for tier-1 deployments); manual failover for inference. |
| Inference EC2 corrupt | Stop instance; relaunch from AMI; model weights are baked into the AMI for fast recovery. |
| DDB table corrupted | PITR restore (35-day window). |
| S3 audit archive deleted | Object Lock prevents this; if the bucket is somehow deleted, escalation to AWS Support is required. |

The "Object Lock prevents this" row is the load-bearing one. Audit
archive deletion is the one failure that legal absolutely cannot
recover from, so the protection is enforced at the AWS service level,
not at the application level.

---

## Environment Separation

Dev and prod are fully separated:

| Aspect | Dev | Prod |
|--------|-----|------|
| AWS account | Separate account | Separate account |
| CloudFormation stack names | `*-dev` | `*-prod` |
| Lambda env var | `ENVIRONMENT=dev` | `ENVIRONMENT=prod` |
| DDB table names | `consent-tokens-dev` | `consent-tokens-prod` |
| S3 bucket names | `audit-archive-dev-{accountid}` | `audit-archive-prod-{accountid}` |
| Inference instance | Single g6e.xlarge | g6e.xlarge with hot replica |

Cross-environment access is forbidden by IAM. A dev Lambda role
cannot read prod tables, even with the same name pattern.

---

## What's Next

- See [`06-audit-and-observability.md`](06-audit-and-observability.md)
  for the schema and queries that operate over the storage tiers
  described here.
- See [`../diagrams/deployment-topology.mmd`](../diagrams/deployment-topology.mmd)
  for a Mermaid diagram of the resource topology.
