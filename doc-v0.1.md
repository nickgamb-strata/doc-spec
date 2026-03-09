# Desired Outcome Contracts for Agentic Authorization

**A protocol for intent-based authorization in AI agent workflows**

| | |
|---|---|
| **Version** | 0.1.0 (Working Draft) |
| **Date** | 2026-03-09 |
| **Status** | Pre-standard specification |
| **License** | Apache 2.0 |
| **Authors** | Eve Maler (Venn Factory), Nick Gamb (Strata Identity, Inc.) |
| **References** | Glasgow, J.O. "waveForms -- Collapsing Uncertainty" (2026); Maler, E. "Intent in Agentic AI" (2026) |

---

## Table of Contents

1. [Introduction](#1-introduction) (1.7 Conformance Levels)
2. [Terminology and Conventions](#2-terminology-and-conventions)
3. [Architectural Overview](#3-architectural-overview)
4. [Structural Foundation](#4-structural-foundation)
5. [Outcome Type Registry](#5-outcome-type-registry)
6. [Intent Primitives](#6-intent-primitives)
7. [DOC Lifecycle](#7-doc-lifecycle)
8. [DOC Schema](#8-doc-schema)
9. [Authorization Patterns](#9-authorization-patterns)
10. [Human-in-the-Loop Interaction Design](#10-human-in-the-loop-interaction-design)
11. [Evaluation Protocol](#11-evaluation-protocol)
12. [Trajectory and Provenance](#12-trajectory-and-provenance)
13. [Multi-Agent Delegation](#13-multi-agent-delegation)
14. [Protocol Bindings](#14-protocol-bindings)
15. [Security Considerations](#15-security-considerations)
16. [Privacy Considerations](#16-privacy-considerations)
17. [IANA / Registry Considerations](#17-iana--registry-considerations)
18. [References](#18-references)

---

## 1. Introduction

### 1.1 The Intent-Execution Gap

Identity and access management (IAM) answers **who** is acting and **what** resources they can access. In traditional software, this is sufficient: a human user authenticates, receives authorization for specific resources, and acts within those bounds.

Agentic AI changes this fundamentally. AI agents need unusually wide latitude to be useful -- they must access multiple tools, make multi-step decisions, and adapt their approach based on intermediate results. Without intent governance, wide latitude is indistinguishable from malicious lateral movement [Maler 2026].

The question is no longer whether to grant access. It is how to constrain how that access is used.

### 1.2 Why Authorization Alone Is Insufficient

Current authorization standards (OAuth 2.0, GNAP, Cedar, OPA) govern resource access at the action level. They answer "may this agent call this API?" but not "is this API call consistent with the task the agent was asked to perform?"

This creates a critical vulnerability: an agent may hold valid tokens and pass every authorization check while pursuing an objective entirely different from what the principal intended. Individual actions look authorized; the pattern does not.

### 1.3 Desired Outcome Contracts

This specification defines **Desired Outcome Contracts (DOCs)** -- a protocol for binding declared intent to agent authorization, execution monitoring, and accountability.

A DOC is a cryptographically bound, time-scoped agreement between a principal and an authorization system that specifies:
- **What** the agent is authorized to accomplish (outcome type)
- **How** the authorization is constrained (machine register)
- **Why** the principal consented (human register)
- **Whether** each action is consistent with declared intent (evaluation)
- **That** the agreement was honored (trajectory)

### 1.4 Relationship to Existing Standards

The DOC protocol does not replace existing authorization standards. It composes them:

| Standard | Role in DOC Protocol |
|----------|---------------------|
| OAuth 2.0 / GNAP | Authentication and token issuance |
| OAuth RAR (RFC 9396) | Rich authorization requests carrying intent context |
| Transaction Tokens | Per-action bounded tokens with purpose claims |
| OIDC-A | Agent identity representation |
| IETF RATS | Agent platform attestation |
| OPA / Cedar | Per-action policy evaluation (complements DOC evaluation) |
| UMA 2.0 | HITL consent model |
| Kantara Consent Receipts | Consent record format |
| C2PA | Attribution and provenance |
| CAEP/SSF | Drift detection signal distribution |
| waveForms | Structural foundation for DOC schema completeness |

### 1.5 Design Goals

1. **Composable:** DOCs compose with existing standards, not replace them
2. **Negotiable:** Support for iterative refinement between principal and agent
3. **Auditable:** Hash-chained trajectory provides tamper-evident execution records
4. **Transport-agnostic:** Core protocol is independent of MCP, HTTP, or any specific transport
5. **Structurally grounded:** DOC schema is derived from waveForms facets, ensuring completeness
6. **Human-centered:** HITL interactions are designed from the facets that need human resolution, not from arbitrary UI conventions

### 1.6 Scope

This specification defines:
- The DOC data model and lifecycle
- Intent primitives and their semantics
- The evaluation protocol
- Authorization patterns
- HITL interaction requirements
- Multi-agent delegation rules
- Security and privacy considerations

This specification does not define:
- Specific UI implementations for HITL
- Agent training or behavior modification techniques
- Specific drift detection algorithms
- Federation protocols between authorization servers

### 1.7 Conformance Levels

This specification defines three conformance levels:

**DOC Core:** A conforming DOC Core implementation MUST support:
- Outcome type registry and classification (Section 5)
- DOC lifecycle: DRAFT → FROZEN → COMPLETED / EXPIRED (Section 7)
- Evaluation cascade steps 1-8 (Section 11)
- Hash-chained trajectory (Section 12)
- Pattern B: Library Selection (Section 9.3)
- At least one protocol binding (Section 14)

**DOC Negotiation:** A conforming DOC Negotiation implementation MUST support DOC Core plus:
- The NEGOTIATE primitive (Section 6.5)
- Pattern C: Live Negotiation (Section 9.4)
- The PROPOSED lifecycle state (Section 7)

**DOC Full:** A conforming DOC Full implementation MUST support DOC Negotiation plus:
- The PROPOSE and ATTRIBUTE primitives (Sections 6.2, 6.10)
- Multi-agent delegation (Section 13)
- Drift detection signals (Section 11.5)
- Pattern D: Novel Intent (Section 9.5)

Implementations MUST declare their conformance level in capability negotiation.

---

## 2. Terminology and Conventions

### 2.1 Notational Conventions

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC 2119].

### 2.2 Definitions

**Declared Intent**
A prospective statement by a principal of what an agent is authorized to accomplish. Declared intent is made at task initiation and forms the reference baseline against which all agent behavior is evaluated. Currently under-formalized; the research effort is to make it sufficiently structured for cryptographic binding and automated conformance checking.

**Intent Signal**
Observable evidence from which intent MAY be inferred retrospectively. For humans, intent signals are behavioral (what was accessed, requested, done). For agents, intent signals are the pattern of API calls, token requests, and resource accesses. Intent signals operate at the action level, not the semantic outcome level. Drift from declared intent can be invisible signal-by-signal.

**Purpose of Use**
The stated reason for which a resource is accessed. Borrowed from privacy regulation (GDPR Article 5(1)(b) purpose limitation, ISO 29184, Kantara Consent Receipts). Purpose of use constrains how results MAY be used beyond the task boundary.

**Desired Outcome Contract (DOC)**
A cryptographically bound, time-scoped agreement between a principal and an authorization system specifying the intended outcome, permitted actions, and enforceable constraints for an agent session. A DOC implements the Convention-Agreement-Proof progression: the outcome type defines the convention, HITL confirmation resolves it into agreement, and the trajectory provides proof.

**Outcome Type**
A reusable template defining a class of intended outcomes with associated action permissions, constraints, and human-readable descriptions. Outcome types are the resource-side declaration: "here are the things you can intend to do." Outcome types MAY be composed from other outcome types.

**Human Register**
The human-readable representation of a DOC, sufficient for informed consent. The human register is Instruction-Primary: it shapes understanding without capturing state. Its purpose is to ensure the principal understands what they are authorizing.

**Machine Register**
The machine-enforceable representation of a DOC, sufficient for automated policy evaluation. The machine register is Input-Primary: it collects the enforceable state against which all evaluation decisions are made.

**Trajectory**
An append-only, hash-chained execution log recording every action taken under a DOC. Each entry is cryptographically linked to its predecessor, creating a tamper-evident audit trail. The trajectory is the proof layer of the Convention-Agreement-Proof progression.

**Intent Bundle**
A composed credential binding declared intent, agent identity, and platform attestation into policy. The intent bundle assembles building blocks (DOC reference, OAuth tokens, OIDC-A claims, RATS evidence) into a named, deployable pattern. No current standard or product assembles these into a single enforceable credential.

**Intent Drift**
Divergence between an agent's actual behavior pattern and the declared intent. Intent drift is detectable across behavioral patterns but potentially invisible at the individual action level. An agent may be technically compliant with DOC constraints while violating the spirit of declared intent.

**Convention**
The shared structure that gives signals meaning. A convention defines what is being asked, how it is answered, and what completion means. Without a convention, communication cannot occur. In this specification, outcome types are conventions and DOCs are instances of conventions that have been resolved into agreements.

**Facet**
A distinct way a convention can engage a participant in the formation of an agreement. Each facet constrains meaning differently. Facets are composable, neutral, and pre-software. They describe the shape of participation, not its implementation. This specification identifies the facets present in DOC structures using the waveForms framework [Glasgow 2026].

**Agreement**
A shared state that all parties recognize as settled. Agreement is not consensus (shared belief) but resolution (all required facets of a convention have been resolved). In the DOC protocol, agreement is achieved when a principal confirms a DOC through HITL consent, freezing its machine register.

**Proof**
A verifiable record that a convention was honored and the agreement held. Proof emerges from ordinary interaction rather than being reconstructed after the fact. In the DOC protocol, the hash-chained trajectory is the proof mechanism.

**Principal**
The entity that authorizes a DOC. In most agentic workflows, the principal is a human user, but a principal MAY be a business policy engine (Pattern A) or an organizational authority.

**Agent**
An AI-powered software entity capable of autonomous or semi-autonomous action based on instructions. Agents act under the authority granted by a DOC and are identified through OIDC-A claims, RATS attestation, or simpler OAuth client credentials.

**Authorization Server (Orchestrator)**
The system that enforces DOC constraints, performs per-action evaluation, manages the intent service, and orchestrates HITL interactions. In the reference implementation, this role is fulfilled by the Maverics identity orchestrator.

**Resource Server**
A service that provides capabilities (tools, APIs) to agents. Resource servers define outcome types for the capabilities they expose and MAY participate in DOC evaluation.

**Intent Service**
A component responsible for DOC lifecycle management: creation, confirmation, evaluation, trajectory recording, and expiry. The intent service is the canonical source of truth for all DOC state.

---

## 3. Architectural Overview

### 3.1 Roles

The DOC protocol involves five roles:

| Role | Responsibility |
|------|---------------|
| **Principal** | Declares intent, selects outcome type, consents to DOC |
| **Agent** | Executes actions under DOC constraints, records trajectory |
| **Authorization Server** | Manages DOC lifecycle, evaluates actions, orchestrates HITL |
| **Resource Server** | Exposes capabilities, defines outcome types, enforces tokens |
| **Intent Service** | Maintains DOC state, evaluation logic, trajectory integrity |

A single deployment MAY combine multiple roles. The authorization server and intent service MAY be co-located. The agent and principal MAY interact through a proxy that handles DOC orchestration on their behalf.

### 3.2 Trust Relationships

```
Principal ──trust──> Authorization Server ──trust──> Intent Service
    │                        │
    │ delegates to           │ issues tokens for
    v                        v
  Agent ──presents──> Resource Server
```

- The principal MUST trust the authorization server to faithfully represent DOC terms in the human register and enforce them via the machine register.
- The authorization server MUST trust the intent service to maintain DOC integrity and perform correct evaluation.
- The resource server MUST trust tokens issued by the authorization server and MAY independently verify intent headers.
- The agent operates under the authority of the DOC. The agent does NOT need to be trusted to self-govern -- the DOC and evaluation cascade provide external governance.

### 3.3 Intent Lifecycle Phases

This specification addresses all eight phases of the intent lifecycle identified by [Maler 2026]:

| Phase | Name | DOC Operations | Spec Section |
|-------|------|---------------|--------------|
| 1 | Declaration | PROPOSE | Section 6 |
| 2 | Intent Binding | CLASSIFY, SELECT, CONSENT, BIND | Sections 6, 7 |
| 3 | Planning | Outcome type constraints, ordering | Section 5 |
| 4 | Per-Action Authorization | EVALUATE | Section 11 |
| 4.5 | HITL Callback | HITL interaction design | Section 10 |
| 5 | Execution | ATTEST (trajectory recording) | Section 12 |
| 6 | Behavioral Monitoring | Drift detection signals | Section 11 |
| 7 | Attribution | ATTRIBUTE (provenance records) | Section 12 |

### 3.4 Deployment Topology

The DOC protocol is transport-agnostic. The core concepts (outcome types, DOC lifecycle, evaluation cascade, trajectory) are independent of how messages are carried. Protocol bindings (Section 14) define how DOC operations map to specific transports.

```
                    ┌─────────────────────────────────────┐
                    │       DOC Protocol (Core Spec)       │
                    │  Outcome Types · Lifecycle · Eval    │
                    │  Trajectory · Delegation · Patterns  │
                    └──────┬──────────┬──────────┬────────┘
                           │          │          │
                    ┌──────v──┐ ┌─────v────┐ ┌──v────────┐
                    │   MCP   │ │   HTTP   │ │  Future   │
                    │ Binding │ │ Binding  │ │ (GNAP,    │
                    │ (14a)   │ │ (14b)    │ │  A2A,     │
                    └─────────┘ └──────────┘ │  DIDComm) │
                                             └───────────┘
```

---

## 4. Structural Foundation

### 4.1 The Convention-Agreement-Proof Progression

All structured communication follows a fundamental progression [Glasgow 2026]:

1. **Convention**: A shared structure that gives signals meaning. Before any agreement can be reached, participants must share at least a minimal alignment on how meaning will be expressed, transported, and interpreted.

2. **Agreement**: A shared state that all parties recognize as settled. Agreement is not consensus but resolution -- the successful resolution of all required facets under a convention.

3. **Proof**: A verifiable record that the convention was honored and the agreement held. Proof emerges from ordinary interaction rather than being reconstructed after the fact.

A DOC implements this progression:
- The **outcome type** is the convention (it defines what is being asked, how it is answered, and what completion means)
- **HITL confirmation** resolves the convention into an agreement (the principal resolves all required facets by consenting)
- The **trajectory** provides proof (a hash-chained record that the agreement was honored during execution)

### 4.2 The Dýnamis Dyad

When communication succeeds, two things MUST occur [Glasgow 2026]: participants must be **coordinated** (aligned in how interaction happens) and that coordination must resolve into **agreement** (a shared state all parties recognize as settled). This irreducible pairing is the dýnamis dyad.

In the DOC protocol:
- **Coordination** is achieved through the protocol itself: shared message formats, state transitions, evaluation rules, and capability negotiation ensure all parties interact through the same structure.
- **Agreement** is achieved through the DOC: when a principal confirms a DOC, all parties share a frozen, hash-committed state that defines what is authorized and what is not.

Remove either, and the protocol collapses. Coordination without agreement produces activity without closure (agents calling tools with no enforceable contract). Agreement without coordination produces coincidence without structure (aligned intent that no system can verify).

### 4.3 Facets of Convention

The waveForms framework [Glasgow 2026] identifies ten irreducible facets through which conventions engage participants in the formation of agreements. Each facet exhibits a characteristic structural role:

| # | Facet | Structural Role | Description |
|---|-------|----------------|-------------|
| 1 | **Concept** | Concise Expression | Atomic naming, identifiers, short claims |
| 2 | **Elaboration** | Expanded Expression | Narrative, rationale, extended explanation |
| 3 | **Address** | Addressing | Routable identity coordinate |
| 4 | **Belonging** | Adaptive Applicability | Which of these apply? (multi-select) |
| 5 | **Preference** | Fixed Applicability | Which one prevails? (exclusive choice) |
| 6 | **Enablement** | State Affirmation | Off/on, active/inactive (system control) |
| 7 | **Assertion** | Claim Affirmation | Is this claim true? (attestation) |
| 8 | **Temporal Anchor** | Time | First-class temporal coordinate |
| 9 | **Evidence** | Proof | External artifact that may substantiate |
| 10 | **Instruction** | Context | Shapes interpretation without capturing state |

These facets are not UI widgets, data types, or protocol messages. They are the abstract structural roles through which participants engage in forming agreements. The structural role labels (Concise Expression, Expanded Expression, etc.) are descriptive — they characterize how each facet constrains meaning, not a formal taxonomy of governing rules. See [Glasgow 2026] for the full theoretical foundation.

Every DOC field maps to a specific facet (see Section 8.2).

### 4.4 Two-Register Architecture

The DOC protocol distinguishes two registers of the same convention:

**Machine Register (Input-Primary)**
The machine register exists to collect enforceable state. Its facets resolve into captured values: allowed actions (Belonging), prohibited actions (Belonging), constraints (Elaboration), temporal bounds (Temporal Anchor). The machine register is the artifact against which every evaluation decision is made.

**Human Register (Instruction-Primary)**
The human register exists to shape understanding for consent. Its facets are Instruction-Primary: they provide context, guidance, and framing without demanding state capture. The human register ensures the principal understands what they are authorizing. Instruction-Primary conventions can teach how to participate AND collect the result of that participation.

This distinction is not cosmetic. In an Input-Primary convention, instruction is supportive. In an Instruction-Primary convention, instruction *is* the convention and input is optional confirmation. The HITL consent interaction (Section 10) is the point where both registers meet: the human register teaches, and the principal's consent resolves the Assertion facet ("I attest this is my intent") that activates the machine register.

---

## 5. Outcome Type Registry

### 5.1 Overview

An outcome type is a reusable template defining a class of intended outcomes. Outcome types are the resource-side declaration: they define the convention that DOCs instantiate.

An authorization server MUST maintain a registry of available outcome types. Outcome types MAY be:
- Defined by resource servers (describing their own capabilities)
- Defined by organizational policy (describing approved workflows)
- Composed from other outcome types (inheritance or composition)

### 5.2 Outcome Type Schema

An outcome type MUST include the following fields:

| Field | Type | Facet | Required | Description |
|-------|------|-------|----------|-------------|
| `id` | string | Concept | REQUIRED | Unique identifier for this outcome type |
| `name` | string | Concept | REQUIRED | Human-readable name |
| `description` | string | Elaboration | REQUIRED | Detailed description of what this outcome type authorizes |
| `allowed_actions` | array of string | Belonging | REQUIRED | Action identifiers that MAY be performed |
| `prohibited_actions` | array of string | Belonging | RECOMMENDED | Action identifiers that MUST NOT be performed |
| `required_scopes` | array of string | Belonging | OPTIONAL | OAuth scopes required to activate this outcome type |
| `constraints` | OutcomeConstraint | Elaboration | REQUIRED | Lifecycle and trajectory constraints |
| `human_register` | string | Instruction | REQUIRED | Human-readable summary for HITL consent |

An outcome type MAY include the following fields:

| Field | Type | Facet | Description |
|-------|------|-------|-------------|
| `version` | string | Concept | Semantic version of this outcome type |
| `extends` | string | Concept | ID of a parent outcome type (inheritance) |
| `purpose_of_use` | string | Elaboration | GDPR/ISO 29184 purpose limitation |
| `tags` | array of string | Belonging | Classification tags for discovery |
| `deprecated` | boolean | Enablement | Whether this type is deprecated |

### 5.3 Outcome Constraints

The `constraints` object defines enforcement boundaries:

| Field | Type | Description |
|-------|------|-------------|
| `max_actions` | integer | Maximum number of actions allowed under a DOC of this type. A value of 0 means unlimited. |
| `timeout_seconds` | integer | Maximum duration in seconds from DOC creation to expiry |
| `required_predecessors` | map[string]string | Actions that MUST precede other actions (key=action, value=required predecessor) |
| `prohibited_sequences` | array of [string, string] | Pairs of actions that MUST NOT occur consecutively |
| `max_concurrent_agents` | integer | Maximum number of sub-agents that MAY operate under DOCs delegated from this type |

### 5.4 Action Identifiers

Action identifiers in outcome types are transport-agnostic abstract identifiers. They are NOT tool names, API endpoints, or resource paths. Protocol bindings (Section 14) define how abstract action identifiers map to transport-specific operations.

For example, an action identifier `read_account` maps to:
- MCP binding: tool name `getAccount`
- HTTP binding: `GET /api/accounts/{id}`
- Future bindings: equivalent operations in their respective protocols

Implementations MAY use tool names directly as action identifiers when only a single protocol binding is in use. When multiple bindings are active, abstract identifiers SHOULD be used.

> **Note on examples in this specification:** The core spec uses abstract action identifiers (e.g., `read_account`, `read_transactions`) to maintain transport-agnosticism. Protocol binding documents and V1 implementation references use transport-specific names (e.g., MCP tool names `getAccount`, `getTransactions`). The V1 reference implementation uses MCP tool names directly as action identifiers because it operates with a single protocol binding.

### 5.5 Registry Discovery

An authorization server MUST expose a registry discovery endpoint that returns all available outcome types. The discovery mechanism is defined by the protocol binding (Section 14).

A registry response MUST include:

```json
{
  "version": "0.1.0",
  "outcome_types": [ ... ]
}
```

### 5.6 Classification

Given an action identifier, the authorization server MUST be able to classify it against available outcome types. Classification returns all outcome types whose `allowed_actions` include the given action, sorted by restrictiveness (most constrained first).

Classification implements the Belonging facet: it answers "which of these outcome types apply to this action?"

**Match scoring:** The `match_score` field in CLASSIFY responses indicates how well an outcome type matches the requested action(s). When classifying a single action, `match_score` is 1.0 if the action appears in `allowed_actions`, 0.0 otherwise. When classifying multiple proposed actions, `match_score` is the ratio of proposed actions that appear in the outcome type's `allowed_actions`. Implementations MAY use richer scoring algorithms that consider factors such as prohibited action overlap, constraint stringency, or semantic relevance.

**Sort order:** Classification results MUST be sorted by restrictiveness (most constrained first). Restrictiveness is determined by the number of `allowed_actions` — fewer allowed actions means more restrictive. When restrictiveness is equal, results SHOULD be sorted by `match_score` descending.

---

## 6. Intent Primitives

### 6.1 Overview

Intent primitives are the atomic operations of the DOC protocol. Each primitive:
- Has a machine-readable message format (JSON)
- Has a human-readable interaction affordance (what the UI SHOULD present)
- Has felicity conditions (under what circumstances the primitive is valid)
- Produces a DOC state transition (Section 7)
- Resolves one or more waveForms facets

### 6.2 PROPOSE

Initiates the DOC lifecycle by declaring what the principal intends to accomplish.

| Property | Value |
|----------|-------|
| **Facets Resolved** | Elaboration (what the user wants), Temporal Anchor (when) |
| **Triggered By** | Principal (explicitly) or Agent (on behalf of principal) |
| **Felicity Conditions** | Principal is authenticated; no active DOC for this scope |
| **State Transition** | (none) → PROPOSED |
| **HITL Affordance** | Free-text input or structured form for declaring intent |

**Message Format:**

```json
{
  "primitive": "PROPOSE",
  "intent_description": "Look up recent transactions for my checking account",
  "requested_actions": ["read_account", "read_transactions"],
  "temporal_bounds": {
    "preferred_duration_seconds": 300
  },
  "principal": "user@example.com"
}
```

In V1, PROPOSE is implicit: the agent's first `tools/call` triggers classification. The spec makes it explicit to support Pattern C (negotiation) and Pattern D (novel intent).

### 6.3 CLASSIFY

Maps a proposed intent or action to available outcome types.

| Property | Value |
|----------|-------|
| **Facets Resolved** | Belonging (which outcome types match the proposed intent) |
| **Triggered By** | Authorization Server (automatically) |
| **Felicity Conditions** | A PROPOSE has been received; registry is available |
| **State Transition** | PROPOSED → PROPOSED (classification does not advance state) |
| **HITL Affordance** | None (system operation) |

**Message Format:**

```json
{
  "primitive": "CLASSIFY",
  "proposed_actions": ["read_account", "read_transactions"],
  "matching_outcome_types": [
    {
      "id": "account_inquiry",
      "name": "Account Inquiry",
      "match_score": 1.0,
      "missing_actions": [],
      "extra_actions": []
    }
  ]
}
```

### 6.4 SELECT

Selects a specific outcome type from the classification results.

| Property | Value |
|----------|-------|
| **Facets Resolved** | Preference (which outcome type prevails -- exclusive choice) |
| **Triggered By** | Principal or Agent (if only one match, MAY auto-select) |
| **Felicity Conditions** | CLASSIFY has returned at least one matching outcome type |
| **State Transition** | PROPOSED → DRAFT |
| **HITL Affordance** | Radio buttons or single-select list when multiple types match |

**Message Format:**

```json
{
  "primitive": "SELECT",
  "selected_outcome_type": "account_inquiry",
  "auto_selected": true,
  "selection_reason": "single_match"
}
```

When CLASSIFY returns exactly one matching outcome type, the system SHOULD auto-select it (setting `auto_selected: true`). When multiple types match, the system MUST present the choice to the principal or agent.

### 6.5 NEGOTIATE

Proposes modifications to the draft DOC constraints. This primitive enables iterative refinement between the agent and principal.

| Property | Value |
|----------|-------|
| **Facets Resolved** | Belonging (modify allowed/prohibited actions), Elaboration (modify constraints) |
| **Triggered By** | Agent or Principal |
| **Felicity Conditions** | DOC is in DRAFT status |
| **State Transition** | DRAFT → DRAFT (loop) |
| **HITL Affordance** | Modification form showing proposed changes with accept/reject |

**Message Format:**

```json
{
  "primitive": "NEGOTIATE",
  "doc_id": "doc-uuid",
  "proposed_changes": {
    "add_actions": ["read_audit_log"],
    "remove_actions": [],
    "modify_constraints": {
      "max_actions": 25,
      "timeout_seconds": 900
    }
  },
  "justification": "Compliance review requires audit log access"
}
```

NEGOTIATE MAY be repeated. Each iteration MUST be recorded. The authorization server MAY reject negotiations that would exceed organizational policy bounds.

### 6.6 CONSENT

The principal confirms the DOC terms, resolving the Assertion facet ("I attest this is my intent") and the Enablement facet (activating the DOC).

| Property | Value |
|----------|-------|
| **Facets Resolved** | Assertion (I attest this is my intent), Enablement (activate the DOC) |
| **Triggered By** | Principal (MUST be the principal, never the agent) |
| **Felicity Conditions** | DOC is in DRAFT status; principal has reviewed the human register |
| **State Transition** | DRAFT → FROZEN |
| **HITL Affordance** | Confirmation dialog showing human register with Approve/Deny buttons |

**Message Format:**

```json
{
  "primitive": "CONSENT",
  "doc_id": "doc-uuid",
  "confirmed_by": "user@example.com",
  "confirmed_at": "2026-03-09T10:30:00Z",
  "consent_method": "hitl_browser_popup",
  "doc_hash": "sha256:abc123..."
}
```

CONSENT MUST compute the `doc_hash` as the SHA-256 hash of the canonical JSON serialization of the machine register. This hash becomes the cryptographic anchor for the trajectory.

**BIND as a sub-operation of CONSENT:** CONSENT performs two logically distinct operations: (1) recording the principal's attestation (Assertion facet), and (2) freezing the DOC and binding identities to it (Evidence facet via doc_hash, Address facet via principal+agent binding). These are called CONSENT and BIND respectively in the conceptual model. Protocol bindings MAY expose them as a single atomic operation (as V1 does via the `confirm` endpoint) or as separate messages. When separated, BIND MUST immediately follow CONSENT with no intervening state changes. BIND resolves the Evidence facet (doc_hash computation) and the Address facet (binding principal and agent to the DOC).

### 6.7 EVALUATE

Checks whether a planned action is permitted under the frozen DOC.

| Property | Value |
|----------|-------|
| **Facets Resolved** | Belonging (is this action in scope?), Temporal Anchor (is the DOC still valid?) |
| **Triggered By** | Authorization Server (before each action) |
| **Felicity Conditions** | DOC is FROZEN; action is identified |
| **State Transition** | FROZEN → FROZEN (no state change on evaluation) |
| **HITL Affordance** | None (system operation); denied evaluations MAY trigger HITL escalation |

**Message Format (Request):**

```json
{
  "primitive": "EVALUATE",
  "doc_id": "doc-uuid",
  "planned_action": "read_account",
  "action_params": { "account_id": "12345" }
}
```

**Message Format (Response):**

```json
{
  "decision": "allowed",
  "doc_id": "doc-uuid",
  "doc_hash": "sha256:abc123..."
}
```

Or when denied:

```json
{
  "decision": "denied",
  "denial_category": "intent_denied",
  "reason": "Action 'write_account' is not in allowed_actions for outcome type 'account_inquiry'",
  "doc_id": "doc-uuid",
  "doc_hash": "sha256:abc123..."
}
```

The full evaluation cascade is defined in Section 11.

### 6.8 ATTEST

Records an action execution in the trajectory.

| Property | Value |
|----------|-------|
| **Facets Resolved** | Evidence (trajectory entry with cryptographic hash) |
| **Triggered By** | Agent or Authorization Server (after action execution) |
| **Felicity Conditions** | DOC is FROZEN; action was evaluated and allowed |
| **State Transition** | FROZEN → FROZEN (trajectory grows, DOC state unchanged) |
| **HITL Affordance** | None |

**Message Format:**

```json
{
  "primitive": "ATTEST",
  "doc_id": "doc-uuid",
  "entry": {
    "index": 0,
    "action": "read_account",
    "params": "{\"account_id\": \"12345\"}",
    "result": "{\"status\": \"active\", \"balance\": 1500.00}",
    "hash": "sha256:def456...",
    "prev_hash": "sha256:abc123...",
    "timestamp": "2026-03-09T10:30:05Z"
  }
}
```

The hash chain computation is defined in Section 12.

### 6.9 REVOKE

Terminates a DOC before its natural expiry.

| Property | Value |
|----------|-------|
| **Facets Resolved** | Enablement (deactivate the DOC) |
| **Triggered By** | Principal, Authorization Server, or organizational policy |
| **Felicity Conditions** | DOC is FROZEN |
| **State Transition** | FROZEN → REVOKED |
| **HITL Affordance** | Confirmation if triggered by system; notification if triggered by principal |

**Message Format:**

```json
{
  "primitive": "REVOKE",
  "doc_id": "doc-uuid",
  "revoked_by": "user@example.com",
  "revoked_at": "2026-03-09T10:35:00Z",
  "reason": "Task completed early",
  "revocation_method": "principal_request"
}
```

Revocation is immediate. All subsequent EVALUATE requests for a revoked DOC MUST return `denied` with `denial_category: "intent_denied"`.

### 6.10 ATTRIBUTE

Produces a provenance record linking declared intent to executed actions and their outputs.

| Property | Value |
|----------|-------|
| **Facets Resolved** | Evidence (provenance record linking intent → actions → outputs) |
| **Triggered By** | Authorization Server (on DOC completion or revocation) |
| **Felicity Conditions** | DOC is COMPLETED or REVOKED; trajectory exists |
| **State Transition** | terminal state → terminal state (no state change) |
| **HITL Affordance** | Provenance report available for download/review |

**Message Format:**

```json
{
  "primitive": "ATTRIBUTE",
  "doc_id": "doc-uuid",
  "attribution": {
    "declared_intent": "account_inquiry",
    "principal": "user@example.com",
    "agent": "claude-code/mcp-client-cli",
    "actions_executed": 3,
    "trajectory_hash": "sha256:final...",
    "duration_seconds": 45,
    "outcome": "completed",
    "delegation_chain": []
  }
}
```

### 6.11 Primitive Extensibility

The intent primitives defined in this section (PROPOSE, CLASSIFY, SELECT, NEGOTIATE, CONSENT, EVALUATE, ATTEST, REVOKE, ATTRIBUTE) form the default **primitive profile** `doc-core-v0.1`.

Alternative primitive profiles MAY be defined for different deployment models, protocol bindings, or governance requirements. A primitive profile is a named set of primitives that together satisfy the **facet completeness requirement**: across all primitives in the profile, every one of the ten waveForms facets (Section 4.3) MUST be resolved at least once during the DOC lifecycle.

**Defining an alternative profile:**
1. Identify the primitives in the profile
2. For each primitive, map which facets it resolves (as in Sections 6.2-6.10)
3. Verify all 10 facets are covered across the profile
4. Register the profile with a unique identifier (e.g., `doc-minimal-v0.1`)

**Examples of alternative profiles (non-normative):**
- A **minimal profile** that merges CONSENT and BIND into a single COMMIT primitive, and omits NEGOTIATE and PROPOSE (suitable for Pattern A/B only)
- A **split-evaluate profile** that separates EVALUATE into CHECK_SCOPE (Belonging facet) and CHECK_TRAJECTORY (Evidence facet) for finer-grained evaluation
- A **streaming profile** that adds a CHECKPOINT primitive for long-running agent sessions that need periodic re-attestation

Protocol bindings SHOULD support primitive profile negotiation. In the MCP binding, the profile is declared during capability negotiation:

```json
{
  "io.strata/intent-auth": {
    "version": "0.1.0",
    "primitive_profile": "doc-core-v0.1"
  }
}
```

---

## 7. DOC Lifecycle

### 7.1 State Machine

```
                    ┌──────────┐
         PROPOSE ──>│ PROPOSED │
                    └────┬─────┘
                         │ CLASSIFY + SELECT
                    ┌────v─────┐
         ┌─────────│  DRAFT   │<─── NEGOTIATE (loop)
         │         └────┬─────┘
         │              │ CONSENT (+ BIND)
         │         ┌────v─────┐
  REVOKE │         │  FROZEN  │──── EVALUATE (per action)
         │         └────┬─────┘     ATTEST (per action)
         │              │
         │    ┌─────────┼──────────┐
         │    │         │          │
         v    v         v          v
      ┌──────────┐ ┌────────┐ ┌──────────┐
      │ REVOKED  │ │EXPIRED │ │COMPLETED │
      └──────────┘ └────────┘ └──────────┘
                                   │
                              ATTRIBUTE
```

### 7.2 States

| State | Description | Terminal |
|-------|-------------|---------|
| **PROPOSED** | Intent has been declared but not yet bound to an outcome type | No |
| **DRAFT** | Outcome type selected; DOC is open for negotiation | No |
| **FROZEN** | DOC confirmed by principal; machine register is immutable; actions may be evaluated | No |
| **COMPLETED** | All intended actions have been executed or the agent has signaled completion | Yes |
| **REVOKED** | DOC terminated by principal, system, or policy before natural completion | Yes |
| **EXPIRED** | DOC temporal bounds exceeded | Yes |

### 7.3 Transitions

| From | To | Primitive | Preconditions | Who May Trigger |
|------|-----|-----------|---------------|-----------------|
| (none) | PROPOSED | PROPOSE | Principal is authenticated | Principal, Agent |
| PROPOSED | DRAFT | SELECT | CLASSIFY has returned matches | Principal, Agent, System |
| DRAFT | DRAFT | NEGOTIATE | DOC is DRAFT | Agent, Principal |
| DRAFT | FROZEN | CONSENT | Principal has reviewed human register | Principal only |
| FROZEN | FROZEN | EVALUATE | DOC is FROZEN and not expired | System |
| FROZEN | FROZEN | ATTEST | Action was evaluated and allowed | Agent, System |
| FROZEN | COMPLETED | (system) | Agent signals completion or all actions exhausted | Agent, System |
| FROZEN | REVOKED | REVOKE | DOC is FROZEN | Principal, System |
| FROZEN | EXPIRED | (system) | `expires_at` has passed | System (automatic) |
| COMPLETED | COMPLETED | ATTRIBUTE | Trajectory exists | System |
| REVOKED | REVOKED | ATTRIBUTE | Trajectory exists | System |

### 7.4 Immutability

Once a DOC transitions to FROZEN, the following fields MUST NOT be modified:
- `machine_register` (all subfields)
- `confirmation` (all subfields)
- `outcome_type`
- `created_at`
- `expires_at`

The only mutable field on a FROZEN DOC is `trajectory` (append-only).

### 7.5 Completion Signaling

A DOC transitions from FROZEN to COMPLETED in one of two ways:

1. **Auto-completion:** When the trajectory reaches `max_actions`, the authorization server MUST transition the DOC to COMPLETED. The next EVALUATE request MUST be denied with `trajectory_denied` and reason "Max actions reached."

2. **Agent-initiated completion:** The agent MAY signal early completion by sending an intent-specific completion message (e.g., `intent/complete` in the MCP binding). Upon receiving a valid completion signal, the authorization server MUST transition the DOC to COMPLETED.

In both cases, the authorization server SHOULD generate an attribution record (Section 12.4) upon completion.

### 7.6 Error Recovery

**Intent service unavailable:** When the intent service is unreachable, implementations MAY proceed without DOC enforcement if organizational policy explicitly permits degraded operation. This MUST be logged as a security-relevant event. Degraded operation SHOULD NOT be the default mode.

**HITL timeout:** If the principal does not respond within the configured HITL timeout, the system MUST treat it as denial (Section 10.5). The pending DOC SHOULD be discarded.

**Trajectory append failure:** Trajectory recording is RECOMMENDED but failure to append MUST NOT block the agent's operation if the action was already evaluated and allowed. Implementations MUST log trajectory gaps. Trajectory gaps SHOULD be detectable via `index` discontinuity (a missing index value in the sequence).

**Evaluate timeout:** If the intent service does not respond to an EVALUATE request within a configurable timeout, the system MUST default to denial. The RECOMMENDED default evaluate timeout is 5 seconds.

**Stale DOC recovery:** When an evaluation returns an error indicating the DOC is not found (e.g., after intent service restart), the client SHOULD clear its local DOC state and initiate a new DOC lifecycle on the next action.

### 7.7 DOC Continuation

When a DOC expires or is revoked before the agent's task is complete, a new DOC MAY be created as a **continuation** of the prior DOC. The new DOC MUST include a `continuation_of` field referencing the prior DOC's ID:

```json
{
  "continuation_of": "prior-doc-uuid"
}
```

Continuation provides audit continuity — the new DOC's trajectory can be linked to the prior DOC's trajectory for complete task history. However, continuation does NOT inherit consent: the new DOC MUST go through its own CONSENT lifecycle. The principal MUST explicitly consent to the new DOC even if it has the same outcome type and constraints as the prior DOC.

Continuation chains SHOULD be bounded. The RECOMMENDED maximum chain length is 3.

### 7.8 Task Boundaries and Multi-DOC Sessions

In a multi-step session, an agent may operate under multiple DOCs sequentially. A **task boundary** occurs when the agent's next planned action falls outside the scope of the active DOC (the action is not in the active DOC's `allowed_actions` or `prohibited_actions`).

When a task boundary is detected:
1. The client SHOULD complete or allow the current DOC to expire
2. The client SHOULD initiate a new DOC lifecycle for the new action (starting with CLASSIFY)
3. The prior DOC's trajectory remains intact for audit purposes

Implementations SHOULD detect task boundaries by checking whether the planned action appears in either `allowed_actions` or `prohibited_actions` of the active DOC. An action present in neither list indicates a task boundary.

### 7.8 V1 Evolution

V1 implements: DRAFT → FROZEN → EXPIRED/COMPLETE. The spec adds: PROPOSED (pre-classification), DRAFT with negotiation loop, REVOKED (explicit termination), and COMPLETED with attribution.

---

## 8. DOC Schema

### 8.1 DOC Object

A DOC MUST include the following fields:

```json
{
  "id": "string (UUID or URI)",
  "version": "string (schema version, e.g., '0.1.0')",
  "status": "proposed | draft | frozen | completed | revoked | expired",
  "outcome_type": "string (outcome type ID)",
  "principal": {
    "id": "string (principal identifier)",
    "type": "human | policy | organization",
    "display_name": "string"
  },
  "agent": {
    "id": "string (agent identifier)",
    "type": "string (e.g., 'mcp-client')",
    "provider": "string (e.g., 'anthropic')",
    "instance_id": "string (unique instance)",
    "attestation": "object (RATS evidence, optional)"
  },
  "human_register": "string (human-readable description)",
  "machine_register": {
    "outcome_type_id": "string",
    "allowed_actions": ["string"],
    "prohibited_actions": ["string"],
    "constraints": {
      "max_actions": "integer",
      "timeout_seconds": "integer",
      "required_predecessors": { "action": "required_predecessor" },
      "prohibited_sequences": [["action_a", "action_b"]]
    },
    "purpose_of_use": "string (GDPR/ISO 29184 purpose, optional)",
    "required_scopes": ["string"]
  },
  "confirmation": {
    "confirmed_by": "string (principal identifier)",
    "confirmed_at": "string (ISO 8601 timestamp)",
    "doc_hash": "string (SHA-256 of canonical machine_register)",
    "consent_method": "string (hitl_browser_popup | hitl_api | policy_auto)"
  },
  "trajectory": [
    {
      "index": "integer",
      "action": "string",
      "params": "string (JSON)",
      "result": "string (JSON)",
      "hash": "string (SHA-256)",
      "prev_hash": "string (SHA-256)",
      "timestamp": "string (ISO 8601)"
    }
  ],
  "intent_bundle": {
    "oauth_token_ref": "string (opaque reference to the OAuth token used — NOT the token itself)",
    "oidc_a_claims": {
      "agent_id": "string (OIDC-A agent identifier)",
      "provider": "string (agent provider organization)",
      "delegation_chain": ["string (parent agent IDs in delegation order)"]
    },
    "rats_evidence": {
      "platform_type": "string (e.g., 'tee', 'tpm', 'software')",
      "attestation_format": "string (e.g., 'eat', 'tpm2')",
      "evidence_ref": "string (reference to RATS evidence document)"
    }
  },
  "provenance": {
    "attribution_record": "object (generated on completion, optional)"
  },
  "parent_doc_id": "string (for delegated DOCs, optional)",
  "created_at": "string (ISO 8601)",
  "expires_at": "string (ISO 8601)"
}
```

### 8.2 Facet Mapping

Every DOC field maps to a waveForms facet, ensuring structural completeness:

| DOC Field | Facet | Principle | Register |
|-----------|-------|-----------|----------|
| `id` | Concept | Concise Expression | Machine |
| `version` | Concept | Concise Expression | Machine |
| `outcome_type` | Concept | Concise Expression | Machine |
| `principal.id` | Address | Addressing | Machine |
| `principal.display_name` | Concept | Concise Expression | Human |
| `agent.id` | Address | Addressing | Machine |
| `agent.provider` | Concept | Concise Expression | Machine |
| `human_register` | Instruction | Context | Human |
| `machine_register.allowed_actions` | Belonging | Adaptive Applicability | Machine |
| `machine_register.prohibited_actions` | Belonging | Adaptive Applicability | Machine |
| `machine_register.constraints` | Elaboration | Expanded Expression | Machine |
| `machine_register.purpose_of_use` | Elaboration | Expanded Expression | Both |
| `machine_register.required_scopes` | Belonging | Adaptive Applicability | Machine |
| `status` | Enablement | State Affirmation | Machine |
| `confirmation.confirmed_by` | Address | Addressing | Machine |
| `confirmation.confirmed_at` | Temporal Anchor | Time | Machine |
| `confirmation.doc_hash` | Evidence | Proof | Machine |
| `confirmation.consent_method` | Concept | Concise Expression | Machine |
| `trajectory[].hash` | Evidence | Proof | Machine |
| `trajectory[].timestamp` | Temporal Anchor | Time | Machine |
| `created_at` | Temporal Anchor | Time | Machine |
| `expires_at` | Temporal Anchor | Time | Machine |
| `parent_doc_id` | Address | Addressing | Machine |

**Completeness check:** All 10 waveForms facets are represented in the DOC schema:
- Concept (6 fields), Elaboration (3 fields), Address (5 fields), Belonging (4 fields), Preference (implicit in SELECT primitive), Enablement (1 field), Assertion (implicit in CONSENT primitive), Temporal Anchor (4 fields), Evidence (3 fields), Instruction (1 field)

Note: Preference and Assertion are resolved during the DOC lifecycle (SELECT and CONSENT primitives) rather than stored as persistent fields. This is correct: they are interaction facets, not data facets.

---

## 9. Authorization Patterns

### 9.1 Overview

The DOC protocol supports four authorization patterns, addressing the variety of design patterns identified by [Maler 2026]. Each pattern specifies when to use it, which primitives are required, HITL requirements, and which facets are resolved by the principal versus the system.

### 9.2 Pattern A: Pre-Approved (Business Policy)

**When to use:** Organizational policy pre-authorizes certain outcome types for certain agent classes without requiring runtime HITL.

**Flow:**
1. Agent triggers action → CLASSIFY (system)
2. Policy engine determines outcome type → SELECT (system, auto)
3. Policy engine confirms → CONSENT (principal = policy engine, `consent_method: "policy_auto"`)
4. DOC frozen → EVALUATE per action

**Primitives required:** CLASSIFY, SELECT, CONSENT (automated)
**HITL:** None. The principal is the business policy engine, not a human.
**Facets resolved by system:** Preference (auto-select), Assertion (policy attestation), Enablement (auto-activate)

**Example:** "All customer service agents may perform `account_inquiry` without approval."

**Security consideration:** Pre-approved patterns MUST be explicitly configured by policy administrators, never by agents. The `policy_auto` consent method MUST only be accepted when a pre-configured policy explicitly authorizes the specific outcome type for the requesting agent class. The authorization server MUST validate that the (agent, outcome_type) combination is covered by an active pre-approval policy before accepting `policy_auto` consent. Agents MUST NOT be able to request `policy_auto` consent directly — the authorization server determines consent method eligibility. The authorization server MUST log all pre-approved DOC activations.

### 9.3 Pattern B: Library Selection (Template-Based)

**When to use:** Principal selects from a curated library of outcome types. This is the most common pattern and matches V1 behavior.

**Flow:**
1. Agent triggers action → CLASSIFY (system)
2. Classification returns matches → presented to principal
3. If single match, auto-SELECT; if multiple, principal selects → SELECT
4. Principal reviews human register → CONSENT (HITL)
5. DOC frozen → EVALUATE per action

**Primitives required:** CLASSIFY, SELECT, CONSENT
**HITL:** Minimal. Principal reviews pre-defined outcome type and approves.
**Facets resolved by principal:** Preference (if multiple matches), Assertion (consent)

**Example:** Agent calls `getAccount` → classified to `account_inquiry` → principal sees "Look up account details and transaction history" → approves.

### 9.4 Pattern C: Live Negotiation (Handshake)

**When to use:** Agent or principal needs to modify the default outcome type constraints. The NEGOTIATE primitive enables iterative refinement.

**Flow:**
1. Agent triggers action → CLASSIFY → SELECT
2. Agent proposes modifications → NEGOTIATE
3. Principal reviews proposal → accepts, counters, or rejects
4. Repeat NEGOTIATE until agreement or abandonment
5. Principal confirms → CONSENT
6. DOC frozen → EVALUATE per action

**Primitives required:** CLASSIFY, SELECT, NEGOTIATE (1+), CONSENT
**HITL:** Moderate to heavy. Principal evaluates each negotiation round.
**Facets resolved by both:** Belonging (modify actions), Elaboration (modify constraints), Assertion (consent)

**Example:** "I need `account_inquiry` plus `getAuditLog` — can we extend scope?" Agent proposes adding `read_audit_log`; principal reviews and approves expanded outcome type.

### 9.5 Pattern D: Novel Intent (Extension)

**When to use:** Agent encounters a capability not covered by any registered outcome type. System creates a new draft outcome type on the fly.

**Flow:**
1. Agent triggers action → CLASSIFY → no matches
2. System creates draft outcome type from the action's capabilities
3. Elevated HITL: principal reviews a novel contract with full constraint specification
4. Principal confirms → CONSENT
5. DOC frozen → EVALUATE per action
6. OPTIONAL: System registers the new outcome type for future use

**Primitives required:** PROPOSE (explicit), CLASSIFY (no match), NEGOTIATE, CONSENT
**HITL:** Heavy. Principal must approve a novel contract they haven't seen before.
**Facets resolved by principal:** All input facets (full specification review)

**Example:** MCP server exposes a new tool `transferFunds` not in any registered outcome type. System creates a draft outcome type with tight constraints; principal reviews all fields.

### 9.6 Step-Up Authentication

When an outcome type specifies `required_scopes` (e.g., `pii:read`, `audit:read`), the agent's current OAuth token may not include these scopes. The DOC protocol supports a step-up authentication pattern:

1. Agent initiates DOC lifecycle for an outcome type with `required_scopes`
2. Authorization server detects that the agent's current token lacks required scopes
3. Authorization server initiates an OAuth step-up authentication flow, requesting additional scopes from the principal
4. Principal consents to elevated scopes (this is a separate consent from DOC consent)
5. Agent receives elevated token; DOC lifecycle proceeds

Step-up authentication MUST require principal consent (HITL) for elevated scopes. Elevated tokens SHOULD have a shorter lifetime than standard tokens (RECOMMENDED: 5 minutes or less).

When an EVALUATE returns `authorization_denied` due to insufficient scopes, the client MAY retry after completing a step-up authentication flow. The evaluation cascade (Section 11) checks OAuth-level authorization before DOC-level evaluation.

---

## 10. Human-in-the-Loop Interaction Design

### 10.1 Overview

The HITL interaction is where the human register and machine register meet. The waveForms framework dictates what MUST be presented to the principal and what the principal MUST resolve.

### 10.2 Display-Only Facets (Instruction-Primary)

The following information MUST be presented to the principal but does not require input:

| Display Element | Facet | Purpose |
|----------------|-------|---------|
| Outcome type name | Concept | Identify what is being authorized |
| Outcome type description | Elaboration | Explain in detail what this outcome type does |
| Human register text | Instruction | Frame the consent decision with context |
| Allowed actions list | Belonging (read-only) | Show what the agent will be permitted to do |
| Prohibited actions list | Belonging (read-only) | Show what the agent will NOT be able to do |
| Constraint summary | Elaboration (read-only) | Show time limits, call limits, ordering rules |
| Required scopes | Belonging (read-only) | Show what OAuth scopes will be requested |

### 10.3 Resolution Facets (Input-Primary)

The following facets MUST be resolved by the principal:

| Resolution Element | Facet | Input Type | Required |
|-------------------|-------|------------|----------|
| Outcome type selection | Preference | Radio buttons / single-select | Only if multiple matches |
| Consent decision | Assertion | Approve / Deny buttons | REQUIRED |
| DOC activation | Enablement | Implicit in Approve action | REQUIRED |

### 10.4 Pattern-Specific Requirements

| Pattern | Display Facets | Resolution Facets | Interaction Level |
|---------|---------------|-------------------|-------------------|
| A (Pre-Approved) | None (no HITL) | None (policy resolves) | None |
| B (Library Selection) | All display facets | Preference (if needed), Assertion | Light |
| C (Live Negotiation) | All display facets + proposed changes | Preference, Assertion, Belonging (accept/reject changes) | Moderate |
| D (Novel Intent) | Full specification review | All resolution facets + Elaboration (constraint review) | Heavy |

### 10.5 Timeout Behavior

If the principal does not respond to a HITL interaction within the configured timeout, the system MUST treat the non-response as denial. HITL timeouts MUST NOT default to approval under any circumstances.

The timeout value SHOULD be configurable by the authorization server. The RECOMMENDED default is 120 seconds. Implementations MUST document their timeout behavior.

### 10.6 Consent Record

Every HITL interaction that results in CONSENT MUST produce a consent record compatible with [Kantara Consent Receipts v1.1]. The consent record MUST include:
- Principal identifier
- Timestamp
- What was consented to (human register text)
- Consent method (how consent was obtained)
- DOC hash (cryptographic binding to machine register)

---

## 11. Evaluation Protocol

### 11.1 Evaluation Cascade

When an EVALUATE primitive is received, the intent service MUST execute the following cascade. The cascade is **first-deny-wins**: the first check that fails terminates evaluation with a denial.

| Step | Check | Denial Category | Description |
|------|-------|----------------|-------------|
| 1 | DOC exists | `intent_denied` | DOC with given ID MUST exist |
| 2 | DOC is FROZEN | `intent_denied` | DOC status MUST be `frozen` |
| 3 | DOC not expired | `intent_denied` | Current time MUST be before `expires_at` |
| 4 | Action not prohibited | `intent_denied` | Action MUST NOT be in `prohibited_actions` |
| 5 | Action is allowed | `intent_denied` | Action MUST be in `allowed_actions` |
| 6 | Max actions not exceeded | `trajectory_denied` | Trajectory length MUST be less than `max_actions` |
| 7 | Required predecessors satisfied | `trajectory_denied` | If action has a required predecessor, it MUST appear in trajectory |
| 8 | Prohibited sequences not detected | `trajectory_denied` | The [last_action, planned_action] pair MUST NOT be in `prohibited_sequences` |
| 9 | Semantic consistency (OPTIONAL) | `intent_denied` | Action parameters SHOULD be consistent with declared purpose of use |
| 10 | Drift detection signal (OPTIONAL) | (signal only) | If behavioral pattern diverges from declared intent, system SHOULD emit a CAEP event |

### 11.2 Denial Categories

| Category | Meaning |
|----------|---------|
| `authorization_denied` | OAuth-level denial (insufficient scopes, invalid token) |
| `intent_denied` | Action not aligned with declared outcome (DOC constraint violation) |
| `trajectory_denied` | Execution history violation (max calls, ordering, sequences) |

### 11.3 Evaluation Response

An evaluation response MUST include:

```json
{
  "decision": "allowed | denied",
  "denial_category": "intent_denied | trajectory_denied | authorization_denied",
  "reason": "Human-readable explanation of denial",
  "doc_id": "string",
  "doc_hash": "string"
}
```

### 11.4 Semantic Consistency (Step 9)

This is an OPTIONAL extension for implementations that can assess whether action parameters are semantically consistent with the declared purpose of use. For example, a DOC with `purpose_of_use: "customer_support"` authorizing `read_account` might flag a request to read an account belonging to an employee rather than a customer.

Semantic consistency checking is implementation-defined. This specification does not mandate a particular algorithm but defines the interface contract:

**Input:**
- `planned_action` — the action to check
- `action_params` — the action parameters
- `purpose_of_use` — from the DOC's machine register (if present)
- `outcome_type_id` — the DOC's outcome type
- `trajectory` — the execution history so far

**Output:**
```json
{
  "consistent": true | false,
  "confidence": 0.0 to 1.0,
  "reason": "Human-readable explanation"
}
```

**Integration:** If `consistent` is `false` AND `confidence` is at or above the implementation's configured threshold, the evaluation MUST return `denied` with `denial_category: "intent_denied"` and reason `"Inconsistent with declared purpose of use"`. The confidence threshold is implementation-defined; the RECOMMENDED default is 0.8.

Semantic consistency addresses the gap between syntactic compliance (action is in `allowed_actions`) and semantic compliance (action furthers the declared intent).

### 11.5 Drift Detection (Step 10)

When an authorization server detects that an agent's behavioral pattern diverges from declared intent — even if individual actions pass evaluation — it SHOULD emit a drift detection signal using [CAEP/SSF].

Drift detection is distinct from per-action evaluation. An agent may be technically compliant (every action passes steps 1-8) while exhibiting a pattern inconsistent with declared intent. Drift detection operates at the session level, not the action level.

The drift detection signal is informational. It MAY trigger:
- Logging only (default)
- HITL escalation (present drift evidence to principal)
- Automatic DOC revocation (for high-risk scenarios)

**Drift Signal Event Schema** (compatible with [CAEP/SSF]):

```json
{
  "event_type": "https://strata.io/events/intent-drift-detected",
  "subject": {
    "doc_id": "doc-uuid",
    "outcome_type": "account_inquiry"
  },
  "drift_signal": {
    "pattern_description": "Agent queried all accounts sequentially (enumeration pattern)",
    "trajectory_window": { "start_index": 0, "end_index": 5 },
    "severity": "medium",
    "recommended_action": "escalate"
  },
  "timestamp": "2026-03-09T10:32:00Z"
}
```

The `severity` field MUST be one of: `low`, `medium`, `high`. The `recommended_action` field MUST be one of: `log`, `escalate`, `revoke`.

### 11.6 Denial Log

The trajectory records actions that were executed. To support behavioral monitoring and security analysis, implementations SHOULD also maintain a **denial log** recording actions that were evaluated and denied.

Denial log entries are informational (not hash-chained) and MUST include:

```json
{
  "doc_id": "doc-uuid",
  "planned_action": "read_customer_pii",
  "action_params": { "customer_id": "12345" },
  "denial_category": "intent_denied",
  "reason": "Action 'read_customer_pii' is in prohibited_actions",
  "timestamp": "2026-03-09T10:31:00Z"
}
```

Denial logs enable:
- Detection of agents systematically probing DOC boundaries
- Cross-DOC behavioral analysis (pattern of denied actions across multiple DOCs)
- Security incident investigation
- Drift detection input (frequency of denials as a drift signal)

---

## 12. Trajectory and Provenance

### 12.1 Hash-Chained Trajectory

The trajectory is an append-only execution log where each entry is cryptographically linked to its predecessor.

**Hash computation:**

```
entry.hash = SHA-256(entry.prev_hash | entry.action | entry.params | entry.result)
```

The `|` character (U+007C, VERTICAL LINE) MUST be used as the field delimiter between the UTF-8 string representations of each field. Bare concatenation without a delimiter MUST NOT be used, as it creates ambiguity when adjacent field values could be split differently.

> **Example:** `SHA-256("sha256:abc123|read_account|{\"id\":\"12345\"}|{\"status\":\"active\"}")`

**Seed value:** The first trajectory entry's `prev_hash` MUST be the `doc_hash` from the DOC's confirmation. This cryptographically chains the trajectory to the confirmed DOC.

**Immutability:** Once appended, a trajectory entry MUST NOT be modified or removed. The hash chain provides tamper evidence: any modification to a prior entry invalidates all subsequent hashes.

### 12.2 Trajectory Entry Schema

```json
{
  "index": 0,
  "action": "read_account",
  "params": "{\"account_id\": \"12345\"}",
  "result": "{\"status\": \"active\"}",
  "hash": "sha256:...",
  "prev_hash": "sha256:...",
  "timestamp": "2026-03-09T10:30:05Z"
}
```

### 12.3 Parameter Redaction

Implementations MAY redact sensitive parameters before recording them in the trajectory. Redacted fields MUST be replaced with a placeholder value (e.g., `"[REDACTED]"`) and the hash MUST be computed against the redacted value, not the original. This preserves hash chain integrity while protecting sensitive data.

### 12.4 Attribution Records

On DOC completion or revocation, the authorization server SHOULD produce an attribution record linking:
- Original declared intent (outcome type, human register)
- Each per-action authorization decision
- HITL decisions (consent, negotiation rounds)
- Agent identity chain (OIDC-A claims, delegation chain)
- Outputs (or references to outputs)

The attribution record format SHOULD be compatible with [C2PA] content credentials for process provenance. This is the complement to C2PA's content provenance: while C2PA establishes "who created this content," attribution records establish "under what declared intent was this content created."

---

## 13. Multi-Agent Delegation

### 13.1 Scope Attenuation

When a parent agent spawns a sub-agent, the parent agent's DOC is the **ceiling** for any sub-agent DOC:

- `sub_doc.allowed_actions ⊆ parent_doc.allowed_actions`
- `sub_doc.prohibited_actions ⊇ parent_doc.prohibited_actions`
- `sub_doc.constraints` MUST be equal or stricter than `parent_doc.constraints`
- `sub_doc.expires_at` MUST be equal or earlier than `parent_doc.expires_at`

### 13.2 Delegation Chain

Each delegated DOC MUST reference its parent:

```json
{
  "parent_doc_id": "parent-doc-uuid",
  "delegation_depth": 1
}
```

The authorization server MUST enforce a maximum delegation depth. The RECOMMENDED default is 3.

### 13.3 Cascading Revocation

When a DOC is revoked, ALL DOCs in its delegation chain MUST also be revoked. Specifically: any DOC whose `parent_doc_id` directly or transitively references the revoked DOC MUST be transitioned to REVOKED status. The authorization server MUST propagate revocation through the delegation chain within a bounded time (RECOMMENDED: immediately upon revocation of the parent).

Cascading revocation applies regardless of how the parent DOC was terminated:
- Explicit REVOKE → cascade
- EXPIRED → child DOCs whose `expires_at` exceeds the parent's `expires_at` MUST be revoked
- COMPLETED → child DOCs MAY continue if they are independently scoped (implementation-defined)

### 13.4 Delegation Chain Verification

When creating a delegated DOC, the authorization server MUST verify:
1. The `parent_doc_id` references a valid, FROZEN DOC
2. The requesting agent is authorized under the parent DOC
3. The delegated DOC satisfies the scope attenuation rules (Section 13.1)

The delegated DOC SHOULD include the parent DOC's `doc_hash` in a `parent_doc_hash` field for tamper evidence. This enables offline verification that the delegation chain is intact.

### 13.5 Re-Consent Rules

Whether delegation requires re-consent depends on the authorization pattern:

| Pattern | Re-Consent Required | Rationale |
|---------|-------------------|-----------|
| A (Pre-Approved) | No | Policy pre-authorizes delegation within bounds |
| B (Library Selection) | No if attenuated, Yes if same scope | Narrower scope is inherently safer |
| C (Live Negotiation) | Yes | Novel scope combinations require human review |
| D (Novel Intent) | Yes | Novel contracts always require human review |

---

## 14. Protocol Bindings

### 14.1 MCP Binding

The MCP binding is defined in the companion document `mcp-binding-v0.1.md`. Key points:

- Extension identifier: `io.strata/intent-auth` (initial), targeting `io.modelcontextprotocol/intent-auth` for standardization
- Capability negotiation during MCP `initialize` handshake
- New MCP methods for each intent primitive
- Integration with `tools/call`: when intent-auth capability is negotiated, `tools/call` requests MUST include `doc_id` and `doc_hash`

### 14.2 HTTP Binding (Gateway)

For HTTP-based deployments (e.g., API gateways), the DOC protocol uses:

**Intent Headers:**
- `X-Intent-Doc-Id` — DOC identifier
- `X-Intent-Doc-Hash` — SHA-256 hash of confirmed machine register
- `X-Intent-Outcome-Type` — Outcome type identifier

**REST API for Intent Service:**

| Method | Path | Operation |
|--------|------|-----------|
| GET | `/api/v1/registry` | Registry discovery |
| POST | `/api/v1/classify` | Classification |
| POST | `/api/v1/doc` | Create DOC |
| POST | `/api/v1/doc/{id}/confirm` | CONSENT + BIND |
| POST | `/api/v1/doc/{id}/evaluate` | EVALUATE |
| POST | `/api/v1/doc/{id}/trajectory` | ATTEST |
| GET | `/api/v1/doc/{id}` | Get DOC |
| POST | `/api/v1/doc/{id}/revoke` | REVOKE |

**OAuth RAR Integration:**
The DOC MAY be expressed as an `authorization_details` type per [RFC 9396]:

```json
{
  "type": "intent_contract",
  "doc_id": "doc-uuid",
  "outcome_type": "account_inquiry",
  "doc_hash": "sha256:abc123..."
}
```

**Transaction Token Integration:**
For agent-to-service calls, the DOC reference MAY be included in the `purp` (purpose) claim of a Transaction Token per [draft-oauth-transaction-tokens-for-agents]:

```json
{
  "iss": "https://auth.example.com",
  "sub": "agent-instance-id",
  "aud": "https://resource.example.com",
  "txn": "txn-uuid",
  "purp": "intent:account_inquiry:doc-uuid",
  "actor": { "sub": "agent-instance-id" },
  "principal": { "sub": "user@example.com" }
}
```

### 14.3 Future Bindings (Non-Normative)

The DOC protocol is designed to support future protocol bindings:

- **GNAP (RFC 9635):** DOC as grant negotiation context, leveraging GNAP's native negotiation capabilities for Pattern C
- **A2A Protocol:** DOC propagation across agent networks, where each agent-to-agent handoff carries intent context
- **DIDComm v2:** DOC as verifiable credential exchange for decentralized agent scenarios

---

## 15. Security Considerations

### 15.1 Prompt Injection Attacks

Malicious content in tool results MAY attempt to modify agent intent. The DOC protocol mitigates this through DOC immutability: once FROZEN, the machine register cannot be modified. Even if an agent is influenced by injected content, it cannot expand its own DOC scope. The trajectory hash chain detects tampering.

### 15.2 Scope Escalation

An agent attempting to exceed DOC bounds is caught by the evaluation cascade (Section 11). The first-deny-wins approach means any check failure immediately blocks the action. Multi-agent attenuation (Section 13) prevents delegation-based escalation.

### 15.3 Intent Drift

An agent may be technically compliant with DOC letter while violating its spirit. For example, an agent authorized for "account inquiry" that systematically queries every account may be drifting from the specific inquiry intent. Semantic consistency checks (Section 11.4) and behavioral monitoring (Section 11.5) address this. Rate-distortion tradeoff is acknowledged: perfect intent specification is impossible.

### 15.4 Replay Attacks

Reusing a DOC or trajectory entry is prevented by:
- Temporal bounds (`expires_at`) ensure DOCs have limited lifetimes
- Hash chain integrity means replayed trajectory entries break the chain
- DOC IDs are UUIDs, preventing identifier collision

Evaluation response replay is mitigated by including a `request_id` (UUID) in EVALUATE requests and echoing it in responses. Implementations operating over untrusted channels MUST include a request nonce to bind each evaluation response to its request.

### 15.5 DOC Forgery

Creating or modifying a DOC without authorization is detectable through:
- Confirmation hash (SHA-256 of machine register) provides tamper evidence
- Intent bundle binding provides cryptographic proof linking the DOC to authenticated principals and agents
- Authorization server is the sole issuer of DOC confirmations

DOC transmission MUST occur over authenticated, integrity-protected channels (e.g., TLS). The `doc_hash` provides at-rest integrity but does not replace transport-layer security. Implementations requiring end-to-end integrity beyond transport-layer protection SHOULD sign the DOC using JWS [RFC 7515] or similar mechanisms.

### 15.6 HITL Bypass

Circumventing human consent is prevented by:
- Pattern A (pre-approved) MUST be explicitly configured by policy administrators, never by agents
- The `policy_auto` consent method MUST be validated against a pre-approval policy database; agents MUST NOT self-designate as pre-approved
- CONSENT primitive MUST be triggered by the principal, never the agent
- HITL timeouts MUST default to denial (Section 10.5)
- Consent records MUST be logged and auditable

### 15.7 Entitlement Accumulation

When HITL expands scope beyond the original intent, the expansion MUST be recorded. The DOC protocol prevents silent accumulation by requiring DOC revocation and new DOC creation (not modification) for scope changes. Each consent decision creates a distinct, auditable DOC.

### 15.8 Stale DOCs

Using expired authorization is prevented by automatic expiry checking on every evaluation (Step 3). The authorization server MUST transition expired DOCs to the EXPIRED state and reject all subsequent evaluations.

### 15.9 Cross-Domain Leakage

Intent headers MUST be stripped at domain boundaries and re-established via local DOC creation. A DOC issued by one authorization server MUST NOT be honored by another without explicit federation agreement.

### 15.10 Denial of Service

Excessive DOC creation or evaluation requests MUST be rate-limited. The authorization server SHOULD enforce per-principal and per-agent quotas on active DOCs.

### 15.11 Client-Side DOC Caching

Clients MAY cache DOC state (allowed actions, prohibited actions, doc_hash) locally for performance. When used, the client MUST treat cached state as a performance optimization, not an authoritative source. All authorization decisions MUST be confirmed by the intent service via EVALUATE. Client-side pre-filtering (e.g., skipping EVALUATE for actions known to be in `prohibited_actions`) is permitted as a latency optimization but does not replace server-side evaluation.

Cached DOC state MUST be invalidated when:
- The DOC expires (based on locally tracked `expires_at`)
- An EVALUATE response indicates the DOC is no longer valid
- A task boundary is detected (Section 7.7)

### 15.12 Confused Deputy

An agent authorized under one DOC may attempt to use credentials or information obtained during that DOC's execution to access resources outside the DOC's scope through a different channel (e.g., using a discovered API key or URL). The DOC protocol mitigates this through scope attenuation (the DOC limits which actions are permitted) but cannot prevent out-of-band credential use. Resource servers SHOULD implement independent access controls that do not rely solely on DOC evaluation.

### 15.13 Information Disclosure

DOC contents MAY reveal sensitive intent information. DOC storage MUST be access-controlled. Trajectory entries MAY redact sensitive parameters (Section 12.3). DOC IDs SHOULD be opaque (UUIDs) to prevent information leakage through identifiers.

---

## 16. Privacy Considerations

### 16.1 Purpose of Use Binding

The `purpose_of_use` field in the machine register supports GDPR Article 5(1)(b) purpose limitation. Purpose of use governance exists at three maturity levels:

1. **Auditable** (current state of the art): The `purpose_of_use` is recorded in the DOC and included in attribution records. Compliance is verified post-hoc through audit. This level requires no runtime enforcement capability.

2. **Enforceable** (emerging): When semantic consistency checking (Section 11.4) is implemented, the `purpose_of_use` can serve as input to the semantic consistency checker, enabling runtime evaluation of whether an action aligns with declared purpose. This is the bridge between audit and enforcement.

3. **Cryptographically bound** (aspirational): The `purpose_of_use` flows into the Transaction Token `purp` claim (Section 14.2), creating a cryptographic binding between the stated purpose and the per-action authorization. Resource servers can then independently verify purpose alignment.

Implementations MUST record `purpose_of_use` when specified. Implementations SHOULD progress toward enforcement as capabilities mature. The current specification does not mandate a particular enforcement mechanism, acknowledging that purpose of use governance is "currently auditable, not automatically enforceable" [Maler 2026].

### 16.2 Data Minimization in Trajectory

Trajectory entries SHOULD record the minimum information necessary for evaluation and audit. Parameter redaction (Section 12.3) MUST be used when tool parameters contain personal data.

### 16.3 Consent Record Compatibility

HITL consent records SHOULD be compatible with:
- [Kantara Consent Receipts v1.1] for machine-readable consent records
- [IEEE P7012/MyTerms] for personal terms expression
- The consent record MUST include sufficient information for the principal to understand what they consented to and when

### 16.4 Right to Explanation

The human register MUST be sufficient for meaningful consent. A principal MUST be able to understand, from the human register alone, what actions the agent will be permitted to take and what constraints apply. Technical identifiers (action IDs, scope strings) SHOULD be accompanied by human-readable descriptions.

---

## 17. IANA / Registry Considerations

This specification defines the following registries that would require formal registration if submitted to a standards body:

- **DOC Status Values:** proposed, draft, frozen, completed, revoked, expired
- **Intent Primitives:** PROPOSE, CLASSIFY, SELECT, NEGOTIATE, CONSENT, EVALUATE, ATTEST, REVOKE, ATTRIBUTE
- **Denial Categories:** authorization_denied, intent_denied, trajectory_denied
- **Outcome Constraint Types:** max_actions, timeout_seconds, required_predecessors, prohibited_sequences, max_concurrent_agents
- **Consent Methods:** hitl_browser_popup, hitl_api, policy_auto

---

## 18. References

### Normative References

- **[RFC 2119]** Bradner, S., "Key words for use in RFCs to Indicate Requirement Levels", BCP 14, RFC 2119, March 1997.
- **[RFC 9396]** Lodderstedt, T., Richer, J., and B. Campbell, "OAuth 2.0 Rich Authorization Requests", RFC 9396, May 2023.
- **[RFC 9635]** Richer, J., Ed., "Grant Negotiation and Authorization Protocol", RFC 9635, November 2024.
- **[RFC 9334]** Birkholz, H., Thaler, D., Richardson, M., Smith, N., and W. Pan, "Remote ATtestation procedureS (RATS) Architecture", RFC 9334, January 2023.
- **[RFC 8693]** Jones, M., Nadalin, A., Campbell, B., Bradley, J., and C. Mortimore, "OAuth 2.0 Token Exchange", RFC 8693, January 2020.
- **[MCP]** Anthropic, "Model Context Protocol Specification", 2024.

### Informative References

- **[Glasgow 2026]** Glasgow, J.O., "waveForms -- Collapsing Uncertainty: A Foundational Treatise on Structured Communication", Zenodo DOI: 10.5281/zenodo.18611527, 2026.
- **[Maler 2026]** Maler, E., "Intent in Agentic AI: A research brief for internal discussion", Venn Factory / Agentic AI Research, March 2026.
- **[TxnTokenAgents]** Raut, A., "Transaction Tokens For Agents", draft-oauth-transaction-tokens-for-agents-03, January 2026.
- **[TxnTokens]** Tulshibagwale, A., et al., "Transaction Tokens", draft-ietf-oauth-transaction-tokens-08, 2026.
- **[OIDC-A]** Nagabhushanaradhya, S., "OpenID Connect for Agents (OIDC-A) 1.0", arXiv:2509.25974, September 2025.
- **[UMA]** Maler, E., Machulak, M., and J. Richer, "User-Managed Access (UMA) 2.0 Grant for OAuth 2.0 Authorization", Kantara Initiative, 2018.
- **[ConsentReceipts]** Lizar, M. and D. Turner, "Consent Receipt Specification v1.1", Kantara Initiative, 2018.
- **[C2PA]** Coalition for Content Provenance and Authenticity, "C2PA Specification", 2024.
- **[VCDM]** Sporny, M., et al., "Verifiable Credentials Data Model v2.0", W3C Recommendation, 2024.
- **[CAEP]** Cappalli, T. and A. Tulshibagwale, "Continuous Access Evaluation Profile", OpenID Foundation, 2024.
- **[SSF]** Tulshibagwale, A., et al., "Shared Signals Framework", OpenID Foundation, 2024.
- **[Cedar]** Amazon Web Services, "Cedar Policy Language", 2023.
- **[IEEE P7012]** IEEE Standards Association, "Standard for Machine Readable Personal Privacy Terms", Active Draft.
- **[Windley]** Windley, P., "Policy as Planning Constraint", 2025.
