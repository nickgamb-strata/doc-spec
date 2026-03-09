# Appendix: waveForms Structural Mapping

**Formal decomposition of DOC structures into waveForms facets**

This appendix provides a detailed mapping between Desired Outcome Contract (DOC) structures and the ten facets of convention identified by the waveForms framework [Glasgow 2026]. The structural role labels used throughout (Concise Expression, Expanded Expression, etc.) are descriptive characterizations of how each facet constrains meaning — they are not a formal taxonomy of governing rules. See [Glasgow 2026] for the full theoretical foundation.

This mapping serves two purposes:

1. **Structural completeness verification**: If any waveForms facet is absent from the DOC schema, the schema may have a structural gap.
2. **HITL interaction derivation**: The facets directly determine what must be presented to and resolved by the principal during consent.

---

## The Ten Facets in DOC Context

### 1. Concept (Concise Expression)

**Role in DOC:** Atomic naming and identification. Concepts anchor meaning early by binding a label to a stable referent.

| DOC Field | Example Value | Purpose |
|-----------|--------------|---------|
| `outcome_type.id` | `"account_inquiry"` | Machine identifier for the outcome type |
| `outcome_type.name` | `"Account Inquiry"` | Human-readable label |
| `doc.id` | `"doc-7f3a..."` | Unique DOC identifier |
| `doc.version` | `"0.1.0"` | Schema version |
| `agent.provider` | `"anthropic"` | Agent provider identifier |
| `confirmation.consent_method` | `"hitl_browser_popup"` | How consent was obtained |

### 2. Elaboration (Expanded Expression)

**Role in DOC:** Detailed explanation, rationale, and constraint specification. Where Concept names, Elaboration explains.

| DOC Field | Example Value | Purpose |
|-----------|--------------|---------|
| `outcome_type.description` | `"Read-only access to account information..."` | Detailed outcome type description |
| `machine_register.constraints` | `{ "max_actions": 10, "timeout_seconds": 300 }` | Enforceable constraint details |
| `machine_register.purpose_of_use` | `"customer_support"` | GDPR purpose limitation |
| NEGOTIATE `justification` | `"Compliance review requires audit log access"` | Rationale for proposed changes |

### 3. Address (Addressing)

**Role in DOC:** Routable identity coordinates. Address binds the agreement to specific, reachable participants.

| DOC Field | Example Value | Purpose |
|-----------|--------------|---------|
| `principal.id` | `"user@example.com"` | Who authorized the DOC |
| `agent.id` | `"claude-code/mcp-client-cli"` | Which agent operates under the DOC |
| `agent.instance_id` | `"session-7f3a..."` | Specific agent instance |
| `confirmation.confirmed_by` | `"user@example.com"` | Who confirmed (may differ from principal in delegation) |
| `parent_doc_id` | `"parent-doc-uuid"` | Reference to parent DOC in delegation chain |

### 4. Belonging (Adaptive Applicability)

**Role in DOC:** Which elements from an enumerated domain apply? Belonging resolves scope, classification, and inclusion. Multiple selections are possible.

| DOC Field | Example Value | Purpose |
|-----------|--------------|---------|
| `machine_register.allowed_actions` | `["listAccounts", "getAccount", "getTransactions"]` | Which actions may be performed |
| `machine_register.prohibited_actions` | `["updateAccountStatus", "getCustomerPII"]` | Which actions must not be performed |
| `machine_register.required_scopes` | `["audit:read"]` | Which OAuth scopes are needed |
| CLASSIFY result `matching_outcome_types` | `[{id: "account_inquiry"}, {id: "account_management"}]` | Which outcome types match |
| `outcome_type.tags` | `["financial", "read-only"]` | Classification tags |

### 5. Preference (Fixed Applicability)

**Role in DOC:** Which one prevails? Preference forces an exclusive choice from alternatives. Where Belonging asks "which apply?", Preference asks "which one wins?"

| DOC Interaction | Example | Purpose |
|----------------|---------|---------|
| SELECT (when multiple outcome types match) | User selects `account_inquiry` over `account_management` | Exclusive outcome type selection |
| NEGOTIATE (accept vs. reject proposal) | Principal accepts or rejects scope expansion | Binary decision on each proposal |

Preference is an **interaction facet** — it is resolved during the DOC lifecycle rather than stored as a persistent field. The result of Preference resolution is captured in the `outcome_type` field (which outcome type was selected).

### 6. Enablement (State Affirmation)

**Role in DOC:** Binary system state — active or inactive. Enablement resolves whether a condition is on or off.

| DOC Field | Example Value | Purpose |
|-----------|--------------|---------|
| `status` | `"frozen"` / `"revoked"` | Whether the DOC is active and enforceable |
| CONSENT action | Approve button clicked | Activating the DOC |
| REVOKE action | DOC terminated | Deactivating the DOC |
| `outcome_type.deprecated` | `true` | Whether the outcome type is still usable |

### 7. Assertion (Claim Affirmation)

**Role in DOC:** Attestation of a claim's truth. Assertion carries responsibility — the asserter is declaring something they may be held accountable for.

| DOC Interaction | Example | Purpose |
|----------------|---------|---------|
| CONSENT ("I approve this contract") | Principal clicks Approve | Attesting that this is their intent |
| ATTEST (trajectory entry) | Agent records action execution | Attesting that this action was performed |
| ATTRIBUTE (provenance record) | System generates attribution | Asserting the link between intent and outcomes |

Like Preference, Assertion is primarily an **interaction facet**. The result of Assertion resolution is captured in the `confirmation` object (that consent occurred) and the `trajectory` (that actions occurred).

### 8. Temporal Anchor (Time)

**Role in DOC:** First-class temporal coordinates that bind the agreement to chronology.

| DOC Field | Example Value | Purpose |
|-----------|--------------|---------|
| `created_at` | `"2026-03-09T10:30:00Z"` | When the DOC was created |
| `expires_at` | `"2026-03-09T10:35:00Z"` | When the DOC expires |
| `confirmation.confirmed_at` | `"2026-03-09T10:30:02Z"` | When consent was given |
| `trajectory[].timestamp` | `"2026-03-09T10:30:05Z"` | When each action occurred |
| `constraints.timeout_seconds` | `300` | Maximum duration (defines expires_at) |

### 9. Evidence (Proof)

**Role in DOC:** External artifacts that may substantiate claims, assertions, or states. Evidence does not resolve meaning at the moment it is introduced — it enables proof to be evaluated later.

| DOC Field | Example Value | Purpose |
|-----------|--------------|---------|
| `confirmation.doc_hash` | `"sha256:abc123..."` | Cryptographic proof of machine register at consent time |
| `trajectory[].hash` | `"sha256:def456..."` | Cryptographic proof of each action in the chain |
| `trajectory[].prev_hash` | `"sha256:abc123..."` | Link to previous entry (tamper evidence) |
| `intent_bundle.rats_evidence` | `{ ... }` | Platform attestation evidence |
| `provenance.attribution_record` | `{ ... }` | Complete provenance linking intent to outputs |

### 10. Instruction (Context)

**Role in DOC:** Context that shapes interpretation without demanding state capture. Instruction teaches participants how to engage the convention.

| DOC Field | Example | Purpose |
|-----------|---------|---------|
| `human_register` | `"Look up account details and transaction history"` | Frames the consent decision |
| `outcome_type.description` (in HITL display) | Shown as explanation text | Teaches what this outcome type means |
| Constraint summary (in HITL display) | "Max 10 actions, 5 min timeout" | Context for understanding bounds |
| Denial reason (in evaluation response) | "Tool 'getCustomerPII' is not in allowed_actions" | Explains why an action was denied |

---

## Convention → Agreement → Proof Mapping

| Stage | waveForms Concept | DOC Realization |
|-------|------------------|-----------------|
| **Convention** | Shared structure defining what is being asked, how answered, what completion means | The **outcome type**: defines allowed/prohibited actions, constraints, human register text |
| **Agreement** | All required facets resolved; shared state recognized as settled | The **frozen DOC**: principal has consented (Assertion), DOC is active (Enablement), machine register is immutable |
| **Proof** | Verifiable record that convention was honored | The **trajectory**: hash-chained evidence of every action, cryptographically anchored to the confirmed DOC |

---

## Two-Register Analysis

| Property | Machine Register | Human Register + HITL |
|----------|-----------------|----------------------|
| **Convention Type** | Input-Primary | Instruction-Primary |
| **Purpose** | Collect enforceable state | Shape understanding for consent |
| **Facets Present** | Belonging, Elaboration, Temporal Anchor, Concept | Instruction, Elaboration (read-only), Concept (read-only) |
| **State Captured** | Yes (allowed_actions, constraints, scopes) | No (instruction doesn't capture state) |
| **Mutability** | Immutable after FROZEN | Informational (read at consent time) |
| **Evaluated Against** | Yes (every EVALUATE checks machine register) | No (human register is not evaluated) |

---

## Structural Completeness Checklist

Use this checklist to verify that a DOC implementation covers all structural roles:

- [ ] **Concept**: Can all DOC entities be uniquely identified and named?
- [ ] **Elaboration**: Are constraints, descriptions, and purposes fully specified?
- [ ] **Address**: Are all participants (principal, agent, confirmer) routable?
- [ ] **Belonging**: Are allowed/prohibited actions and scopes enumerated?
- [ ] **Preference**: Can the principal choose between competing outcome types?
- [ ] **Enablement**: Can the DOC be activated and deactivated?
- [ ] **Assertion**: Can the principal attest to their intent? Can actions be attested?
- [ ] **Temporal Anchor**: Are creation, expiry, and action timestamps recorded?
- [ ] **Evidence**: Is there cryptographic proof of the agreement and execution?
- [ ] **Instruction**: Does the human register provide sufficient context for consent?
