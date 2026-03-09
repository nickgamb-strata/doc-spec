# DOC Lifecycle State Machine

## Full State Diagram

```
                         ┌──────────┐
              PROPOSE ──>│ PROPOSED │
                         └────┬─────┘
                              │
                         CLASSIFY (system)
                              │
                         SELECT (principal or auto)
                              │
                         ┌────v─────┐
              ┌──────────│  DRAFT   │<──── NEGOTIATE (loop)
              │          └────┬─────┘
              │               │
              │          CONSENT + BIND (principal)
              │               │
              │          ┌────v─────┐
       REVOKE │          │  FROZEN  │───── EVALUATE (per action)
              │          └────┬─────┘      ATTEST (per action)
              │               │
              │     ┌─────────┼──────────┐
              │     │         │          │
              v     v         v          v
           ┌──────────┐ ┌────────┐ ┌──────────┐
           │ REVOKED  │ │EXPIRED │ │COMPLETED │
           └────┬─────┘ └────────┘ └────┬─────┘
                │                       │
           ATTRIBUTE               ATTRIBUTE
```

## State Descriptions

| State | Entry Condition | Exit Conditions |
|-------|----------------|-----------------|
| PROPOSED | PROPOSE received from principal/agent | SELECT advances to DRAFT |
| DRAFT | Outcome type selected | CONSENT advances to FROZEN; no timeout (principal controls pace) |
| FROZEN | Principal consented; machine register immutable | COMPLETED (all actions done), REVOKED (explicit), EXPIRED (timeout) |
| COMPLETED | Agent signals done or max_actions reached | Terminal. ATTRIBUTE may run. |
| REVOKED | Principal/system terminates DOC | Terminal. ATTRIBUTE may run. |
| EXPIRED | `expires_at` has passed | Terminal. Detected on next EVALUATE. |

## Transition Rules

```
PROPOSED ──SELECT──> DRAFT
  - Precondition: CLASSIFY has returned >= 1 matching outcome type
  - If 1 match: auto-select
  - If N matches: principal chooses (Preference facet)

DRAFT ──NEGOTIATE──> DRAFT
  - Precondition: DOC is DRAFT
  - May repeat
  - Changes are proposed, not applied until next CONSENT

DRAFT ──CONSENT──> FROZEN
  - Precondition: Principal has reviewed human register
  - Side effects: doc_hash computed, confirmation recorded
  - machine_register becomes immutable

FROZEN ──EVALUATE──> FROZEN
  - No state change
  - 10-step cascade (see evaluation-cascade.md)

FROZEN ──ATTEST──> FROZEN
  - Trajectory grows (append-only)
  - Hash chain extended

FROZEN ──(system)──> COMPLETED
  - Trigger: Agent signals completion OR max_actions reached
  - Side effect: ATTRIBUTE may be generated

FROZEN ──REVOKE──> REVOKED
  - Trigger: Principal request, system policy, or drift detection
  - Immediate: all subsequent EVALUATEs denied

FROZEN ──(system)──> EXPIRED
  - Trigger: current_time > expires_at
  - Detected lazily on next EVALUATE attempt
```

## V1 vs. Spec Comparison

```
V1:     (create) ──> DRAFT ──(confirm)──> FROZEN ──(timeout)──> EXPIRED
                                                  ──(manual)───> COMPLETE

Spec:   PROPOSE ──> PROPOSED ──(classify+select)──> DRAFT ──(negotiate*)──> DRAFT
                                                           ──(consent)────> FROZEN
                                                                           ──> COMPLETED
                                                                           ──> REVOKED
                                                                           ──> EXPIRED
```
