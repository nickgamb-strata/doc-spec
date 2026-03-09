# Multi-Agent Delegation Chain

## Scope Attenuation

```
Principal (nick@example.com)
        │
        │ CONSENT
        │
   ┌────v──────────────────────────────────────────┐
   │ Root DOC (doc-001)                             │
   │ outcome_type: account_management               │
   │ allowed: [listAccounts, getAccount,            │
   │           getTransactions, updateAccountStatus] │
   │ prohibited: [getCustomerPII, getAuditLog]      │
   │ max_actions: 15 │ expires: 10:40:00            │
   └────┬──────────────────────────────────────┬────┘
        │                                      │
        │ DELEGATE (attenuate)                 │ DELEGATE (attenuate)
        │                                      │
   ┌────v──────────────────────┐    ┌──────────v──────────────────┐
   │ Sub-DOC A (doc-002)       │    │ Sub-DOC B (doc-003)         │
   │ parent_doc_id: doc-001    │    │ parent_doc_id: doc-001      │
   │ parent_doc_hash: sha256:…│    │ parent_doc_hash: sha256:…  │
   │ delegation_depth: 1       │    │ delegation_depth: 1         │
   │                           │    │                             │
   │ allowed: [listAccounts,   │    │ allowed: [getAccount,       │
   │           getAccount]     │    │           updateAccountStatus│
   │ prohibited: [getCustomer- │    │ prohibited: [getCustomerPII,│
   │   PII, getAuditLog,      │    │   getAuditLog,              │
   │   updateAccountStatus,    │    │   listAccounts,             │
   │   getTransactions]        │    │   getTransactions]          │
   │ max_actions: 5            │    │ max_actions: 3              │
   │ expires: 10:38:00         │    │ expires: 10:38:00           │
   └───────────────────────────┘    └─────────────────────────────┘
```

## Attenuation Rules

```
For any sub-DOC delegated from a parent DOC:

  sub.allowed_actions  ⊆  parent.allowed_actions     (can only narrow)
  sub.prohibited_actions  ⊇  parent.prohibited_actions  (can only expand)
  sub.max_actions  ≤  parent.max_actions               (can only reduce)
  sub.expires_at  ≤  parent.expires_at                 (can only shorten)
  sub.delegation_depth  =  parent.delegation_depth + 1
```

## Cascading Revocation

```
  Root DOC REVOKED
        │
        ├──> Sub-DOC A → REVOKED (cascaded)
        │         │
        │         └──> Sub-Sub-DOC A1 → REVOKED (cascaded)
        │
        └──> Sub-DOC B → REVOKED (cascaded)

  Rule: When a DOC is revoked, ALL DOCs whose parent_doc_id
        directly or transitively references it MUST also be revoked.
```

## Re-Consent Rules by Pattern

```
Pattern A (Pre-Approved):
  Parent DOC ──delegate──> Sub-DOC   [No re-consent if attenuated]

Pattern B (Library Selection):
  Parent DOC ──delegate──> Sub-DOC   [No re-consent if strictly attenuated]
                                     [Re-consent if same scope]

Pattern C (Live Negotiation):
  Parent DOC ──delegate──> Sub-DOC   [Re-consent REQUIRED]

Pattern D (Novel Intent):
  Parent DOC ──delegate──> Sub-DOC   [Re-consent REQUIRED]
```

## V1 Note

V1 does not implement multi-agent delegation. The reference implementation operates with a single agent per DOC. Delegation is a spec-level extension for multi-agent orchestration scenarios.
