# Enterprise LLM Compliance Architecture

> A reference architecture for production-grade LLM access governance in regulated enterprises.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Architecture: Reference](https://img.shields.io/badge/Architecture-Reference-green.svg)]()
[![Status: Active](https://img.shields.io/badge/Status-Active-success.svg)]()

---

## What This Is

This repository captures the design patterns, data flow, and policy
enforcement architecture for an enterprise LLM compliance gateway -- a
system that sits between corporate users and large language models (both
self-hosted and cloud-hosted) to enforce data classification, role-based
access, sensitivity-based routing, and full audit trails.

It is a **reference architecture**, not a deployable product. Every concept
documented here has been validated in a production system processing
multi-billion-dollar transactional financial and operational data, but
all company-specific identifiers, infrastructure addresses, account IDs,
schema names, and business metrics have been removed. What remains are
the patterns themselves -- the kind that any organization deploying LLMs
in a regulated environment will need to design from scratch otherwise.

## Why It Matters

Most public material on "secure LLM deployment" stops at the prompt-
injection layer. That is the easy part. The hard problems are:

1. **Data classification at request time** -- which data is the user
   allowed to see, before any LLM call is made?
2. **Sensitivity-based routing** -- when does a query stay on the local
   model, when does it escalate to a cloud model, and who consents to
   that escalation?
3. **Per-role per-domain access policies** -- how does a Staff engineer's
   query differ from a Department Head's query for the same data?
4. **Audit trail invariants** -- what must every request produce so that
   compliance, legal, and incident response teams can reconstruct any
   decision the system made?
5. **Fail-closed semantics** -- what happens when classification is
   uncertain, when a model returns malformed output, when consent times
   out, when escalation fails?

This architecture answers all five questions. The answers are
opinionated, code-centric (not LLM-centric), and built for failure.

## Core Design Principles

| Principle | Why It Exists |
|-----------|---------------|
| **Code-centric, not LLM-centric** | Most decisions are made by deterministic rules. The LLM is a secondary judge, never the sole gatekeeper. |
| **Fail-closed** | Any unhandled error results in DENY. There is no permissive default. |
| **One-way escalation** | The model can escalate risk (raise sensitivity), but never de-escalate. Classification can only get stricter, never looser, as it flows through the pipeline. |
| **Both input AND output gates** | User queries are filtered before reaching the model. Model responses are filtered before reaching the user. Neither alone is sufficient. |
| **3-axis access policy** | Entity x Domain x Role-Level. A 1D RBAC model is insufficient for cross-functional enterprise data access. |
| **Hybrid sensitivity classification** | Keyword rules + semantic classification. Either alone produces unacceptable false-negative rates. |
| **Minimum data class is Internal** | There is no "Public" tier in production -- all data is at least Internal. This eliminates an entire class of misclassification bugs. |

## Repository Structure

```
enterprise-llm-compliance-architecture/
+-- README.md                                       # This file
+-- LICENSE                                         # MIT
+-- docs/
|   +-- 01-9-step-pipeline.md                       # End-to-end request lifecycle
|   +-- 02-3-axis-access-policy.md                  # Entity x Domain x Role-Level
|   +-- 03-hybrid-sensitivity-classification.md     # Keyword + semantic fusion
|   +-- 04-local-vs-cloud-fallback.md               # Escalation flow with consent
|   +-- 05-deployment-architecture.md               # Lambda, EC2, DynamoDB, S3, OpenSearch
|   +-- 06-audit-and-observability.md               # What to log, where, why
+-- diagrams/
|   +-- 9-step-pipeline.mmd                         # Mermaid: full pipeline
|   +-- access-policy-matrix.mmd                    # Mermaid: 3-axis decision matrix
|   +-- escalation-decision-tree.mmd                # Mermaid: local fail -> consent -> cloud
|   +-- deployment-topology.mmd                     # Mermaid: AWS resource topology
+-- examples/
    +-- policies.yaml                               # Sample policy rules
    +-- semantic-classifier-prompt.txt              # JSON-only classifier prompt
    +-- consent-card.json                           # Sample consent UI payload
    +-- audit-log-record.json                       # Sample audit record
```

## Reading Order

If you are new to the architecture, read in this order:

1. **[01-9-step-pipeline.md](docs/01-9-step-pipeline.md)** -- The high-level request lifecycle. Read first to see the overall shape.
2. **[02-3-axis-access-policy.md](docs/02-3-axis-access-policy.md)** -- The access decision model. Read second to understand who can see what.
3. **[03-hybrid-sensitivity-classification.md](docs/03-hybrid-sensitivity-classification.md)** -- How classification actually works. Read third to understand the keyword-vs-semantic trade-off.
4. **[04-local-vs-cloud-fallback.md](docs/04-local-vs-cloud-fallback.md)** -- The escalation path with user consent. Read fourth to understand the most operationally complex flow.
5. **[05-deployment-architecture.md](docs/05-deployment-architecture.md)** -- The AWS topology. Read fifth if you are planning to implement.
6. **[06-audit-and-observability.md](docs/06-audit-and-observability.md)** -- Logging, audit, and incident response. Read last but treat as load-bearing.

## Companion Repository

For data classification ontology patterns (sales, supply chain, finance,
HR domain modeling), see the companion repository:
**[enterprise-data-ontology-patterns](https://github.com/mason5052/enterprise-data-ontology-patterns)**.

The two repositories are designed to be read together: this repository
covers the policy enforcement engine, the companion repository covers
the data classification model that the engine consumes.

## What Is Explicitly NOT Here

This repository deliberately omits:

- Any company name, employee name, or organizational identifier
- Any production IP address, account ID, or resource ARN
- Any production SQL schema, table name, or business metric
- Any production code -- this is design documentation only
- Any vendor-specific tuning that would not transfer to a different stack
- Prompt injection mitigation (well-covered elsewhere; out of scope)

If you are looking for a runnable demo, that is the role of a separate
companion project (TBD).

## Author

Built and documented by Mason (Junkuk) Kim.

- M.S. Cybersecurity, Georgia Institute of Technology (in progress)
- CEH (EC-Council), CASE Java (EC-Council), HashiCorp Terraform Associate
- LinkedIn: [linkedin.com/in/junkukkim](https://www.linkedin.com/in/junkukkim)
- Portfolio: [mason5052.github.io/mason-kim](https://mason5052.github.io/mason-kim/)
- GitHub: [mason5052](https://github.com/mason5052)

## License

MIT License -- see [LICENSE](LICENSE) for details.

You are free to use these patterns in any project, commercial or
otherwise. Attribution is appreciated but not required.
