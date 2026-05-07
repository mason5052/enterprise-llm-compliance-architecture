# 3-Axis Access Policy: Entity x Domain x Role-Level

> Why one-dimensional RBAC is insufficient for enterprise LLM access, and how to design a policy model that survives real organizations.

---

## The Problem with 1-D RBAC

Most LLM access control implementations use a single axis: role.
"Admins can ask anything; users can ask less." This works for ten
people. It does not work for ten thousand people in a multi-entity,
multi-domain enterprise.

Consider three failure cases that 1-D RBAC cannot express:

1. **A Sales Director at Subsidiary A asks about Subsidiary B's
   margin.** Their role-level (Director) is high enough to see margin
   data, but the *entity* is wrong -- they have no business need for
   another subsidiary's numbers.

2. **An HR Department Head asks about Engineering headcount cost.**
   Their role-level is high enough, but the *domain* is wrong --
   HR has access to compensation but not engineering team financial
   structure.

3. **A Staff Engineer asks for their own team's incident report.**
   Their role-level is the lowest, but their *domain* matches
   (Engineering) and the *entity* matches (their own team's BU). They
   should be allowed.

A 1-D model gets all three cases wrong. A 3-D model gets all three
right.

---

## The Three Axes

### Axis 1: Entity (Organizational Boundary)

**What it represents**: The legal, financial, or operational entity
the data belongs to. In a parent-subsidiary structure, each subsidiary
is a separate entity. In a project-based structure, each major project
or business unit may be an entity.

**Sample values** (synthetic):

| Entity Code | Description |
|-------------|-------------|
| `SUB-A` | Subsidiary A (regional manufacturing) |
| `SUB-B` | Subsidiary B (regional distribution) |
| `SUB-C` | Subsidiary C (international operations) |
| `CORP` | Corporate / parent company |
| `JV-X` | Joint venture X (special access rules) |
| `XFN` | Cross-functional (no single entity owner) |

**Why this axis exists**: Legal and financial data often cannot cross
entity boundaries even when individuals have high seniority. A CFO
of Subsidiary A is not implicitly authorized to see Subsidiary B's
P&L. Tax law, M&A confidentiality, and inter-company billing rules
all depend on entity isolation.

### Axis 2: Domain (Functional Area)

**What it represents**: The functional or business domain of the
query content.

**Sample values** (synthetic):

| Domain Code | Description |
|-------------|-------------|
| `FIN` | Finance (revenue, margin, P&L, AR/AP) |
| `HR` | Human Resources (compensation, headcount, performance) |
| `OPS` | Operations (supply chain, logistics, manufacturing) |
| `ENG` | Engineering (architecture, code, infrastructure) |
| `SALES` | Sales (pipeline, customer data, commission) |
| `LEGAL` | Legal (contracts, IP, compliance) |
| `STRAT` | Strategy (M&A, long-term planning) |

**Why this axis exists**: Functional separation prevents cross-domain
overreach. An HR Director should not casually browse Engineering
incident reports; an Engineering Director should not casually browse
HR compensation tables. Cross-domain access is sometimes legitimate
but always requires explicit policy approval, not implicit role
inheritance.

### Axis 3: Role Level (Seniority Tier)

**What it represents**: The user's seniority within the organization,
abstracted to four tiers.

| Tier | Code | Approximate Title Range |
|------|------|-------------------------|
| 1 | `STAFF` | Individual contributor, Staff, Senior |
| 2 | `LEAD` | Team Lead, Manager, Senior Manager |
| 3 | `DEPT` | Department Head, Director, Senior Director |
| 4 | `EXEC` | VP, SVP, C-suite, Executive |

**Why four tiers, not more**: More granular tiers (e.g., 7 levels of
IC) collapse for policy purposes. The data sensitivity boundaries
historically map to four tiers in practice -- attempts to use more
produce identical policy rows that just clutter the matrix.

**Why role level alone is not sufficient**: An Executive in HR is
still gated by domain when asking about Engineering specifics. The
3-axis intersection is what matters, not any single axis.

---

## The Decision Matrix

The full decision is a function:

```
allow(user, query) =
    let user_entity   = user.entity_membership
    let user_domain   = user.domain_memberships
    let user_role     = user.role_level

    let query_entity  = classify_entity(query)
    let query_domain  = classify_domain(query)
    let query_class   = classify_sensitivity(query)   -- from step 3

    in apply_policy(
        user_entity, user_domain, user_role,
        query_entity, query_domain, query_class
    )
```

The policy is a YAML rule set evaluated top-to-bottom. First match
wins. The default rule (when no rule matches) is `DENY`.

**Sample rule structure** (synthetic):

```yaml
rules:
  - id: "fin-cross-entity-deny"
    description: "Finance queries cannot cross entity boundaries below EXEC"
    when:
      query_domain: FIN
      query_classification: [CONFIDENTIAL, SECRET]
      user_entity_matches_query_entity: false
      user_role_min: STAFF
      user_role_max: DEPT
    decision: DENY
    user_message: "Cross-entity Finance queries require Executive approval."

  - id: "hr-comp-self-only"
    description: "HR compensation data: STAFF/LEAD see own team only"
    when:
      query_domain: HR
      query_subdomain: COMPENSATION
      user_role_max: LEAD
    additional_constraints:
      query_must_match_user_team: true
    decision: ALLOW

  - id: "strat-exec-only"
    description: "Strategic / M&A queries: EXEC only"
    when:
      query_domain: STRAT
      user_role_min: EXEC
    decision: ALLOW

  - id: "strat-non-exec-deny"
    description: "Strategic queries: deny everyone below EXEC"
    when:
      query_domain: STRAT
      user_role_max: DEPT
    decision: DENY
    user_message: "Strategic data is restricted to Executive role level."

  - id: "default-deny"
    description: "Fallback: deny everything not explicitly allowed"
    decision: DENY
```

A complete sample lives at
[`../examples/policies.yaml`](../examples/policies.yaml).

---

## Decision Matrix Visualizations

### Sensitivity x Role-Level (1 of N matrices)

This is the simplest 2-D slice. Real policy is 3-D, but humans read
2-D matrices better.

| Sensitivity \ Role | STAFF | LEAD | DEPT | EXEC |
|--------------------|-------|------|------|------|
| INTERNAL | ALLOW | ALLOW | ALLOW | ALLOW |
| CONFIDENTIAL | DOMAIN-CHECK | DOMAIN-CHECK | DOMAIN-CHECK | ALLOW |
| SECRET | DENY | DENY | DOMAIN-CHECK | ENTITY-CHECK |

`DOMAIN-CHECK` means: allowed only if the query domain is in the user's
domain memberships. `ENTITY-CHECK` means: even Executives need to be
in the matching entity (e.g., Subsidiary A executives cannot see
Subsidiary B SECRET data without joint-venture clearance).

### Domain x Role-Level (Engineering example)

| ENG Subdomain \ Role | STAFF | LEAD | DEPT | EXEC |
|----------------------|-------|------|------|------|
| Architecture | ALLOW | ALLOW | ALLOW | ALLOW |
| Source code (own team) | ALLOW | ALLOW | ALLOW | ALLOW |
| Source code (other teams) | DENY | DOMAIN | DOMAIN | ALLOW |
| Production credentials | DENY | DENY | DENY | DENY (always) |
| Incident reports (own team) | ALLOW | ALLOW | ALLOW | ALLOW |
| Incident reports (other teams) | DENY | LEAD-PEER | DOMAIN | ALLOW |
| Compensation (engineering) | DENY | DENY | DENY | ALLOW |

**Note: Production credentials are DENY at every tier including EXEC.**
Some data classes are not role-gated; they are absolute. An Executive
asking the LLM "what is the database password" should always receive
a denial. This is enforced at policy level, not at redaction level,
so the audit trail captures the attempt.

---

## Domain Membership Resolution

A user's domain memberships are not always 1:1 with their job title.
A Staff Engineer might be a member of `ENG` (their team) plus `OPS`
(if they are on-call for operations) plus `LEGAL` (if they are a
named representative for IP filings).

Domain membership is resolved at step 1 (Identity) by querying an
identity provider (LDAP / Okta / Azure AD) for group membership and
mapping group names to domain codes via a config file.

**Sample mapping** (synthetic):

```yaml
group_to_domain_map:
  "eng-platform-team": ENG
  "ops-oncall-rotation": OPS
  "ip-counsel-program": LEGAL
  "finance-controllers": FIN
  "hr-business-partners": HR
```

A user can hold multiple domain memberships. Policy rules use these
memberships in `domain_in` predicates rather than equality checks.

---

## Entity Membership Resolution

Entity membership is usually simpler: a user belongs to one primary
entity (their employer of record) plus zero or more secondary entities
(matrixed roles, joint ventures, board memberships).

**Sample resolution** (synthetic):

```yaml
user: alice@example.com
primary_entity: SUB-A
secondary_entities:
  - JV-X      # Alice is a JV-X board member
metadata:
  effective_role_in_secondary:
    JV-X: EXEC   # Alice is STAFF in SUB-A but EXEC in JV-X
```

When a query is classified as `JV-X` entity, Alice's effective role
for that query is `EXEC`, not her primary `STAFF`. This is one of the
edge cases that motivates 3-D policy.

---

## Policy Authoring Discipline

Three rules for writing policy that does not rot:

1. **Default DENY at the bottom.** Always. If you forget, the next
   policy review will not catch it because matching positively is the
   easy case.

2. **Each rule must have a `description` and a `user_message`.** The
   description is for the policy author; the user message is what the
   end user sees on a denial. Generic "permission denied" messages
   guarantee escalation tickets to the security team. A clear message
   ("Cross-entity Finance queries require Executive approval") deflects
   most tickets.

3. **Test every rule with a positive AND negative case.** A rule that
   only matches positive cases will silently start catching cases it
   shouldn't when adjacent rules change. Golden tests are mandatory.

A test scaffold sample:

```yaml
golden_tests:
  - rule_id: "fin-cross-entity-deny"
    case: "STAFF in SUB-A asks for SUB-B revenue"
    user: { entity: SUB-A, role: STAFF, domains: [FIN] }
    query: { entity: SUB-B, domain: FIN, classification: CONFIDENTIAL }
    expect: DENY

  - rule_id: "fin-cross-entity-deny"
    case: "EXEC in CORP asks for SUB-B revenue (should NOT match this rule)"
    user: { entity: CORP, role: EXEC, domains: [FIN] }
    query: { entity: SUB-B, domain: FIN, classification: CONFIDENTIAL }
    expect_rule_match: false  # different rule should match
```

---

## Common Anti-Patterns to Avoid

| Anti-Pattern | Why It Fails |
|--------------|--------------|
| "Just use AWS IAM for this" | IAM models resources, not data semantics. The same database row may be CONFIDENTIAL for one user and INTERNAL for another, depending on entity membership. |
| "Let the LLM decide" | Non-deterministic, non-auditable, and the LLM lies under pressure. |
| "Use the user's manager's role too" | Now you have a 4-axis model that nobody reads. Manager-level escalation is a different feature (delegation), not a policy axis. |
| "Allow EXEC to see everything" | Joint ventures, regulatory walls (e.g., trading desk separation), and minority-equity entities all forbid blanket EXEC access. |
| "Time-of-day rules" | Tempting for "off-hours" detection, but produces flaky tests and confused users. Detect anomalies in audit log, not in policy. |
| "Geographic restrictions in the same matrix" | Geo restrictions are usually data-residency rules, separate from access policy. Mixing them creates rules that nobody can read. |

---

## What's Next

- See [`03-hybrid-sensitivity-classification.md`](03-hybrid-sensitivity-classification.md)
  for how the `query_classification` field used in policy rules is
  computed.
- See [`06-audit-and-observability.md`](06-audit-and-observability.md)
  for how policy decisions are logged so legal and compliance can
  reconstruct any denial.
- See [`../examples/policies.yaml`](../examples/policies.yaml) for a
  complete runnable policy file.
