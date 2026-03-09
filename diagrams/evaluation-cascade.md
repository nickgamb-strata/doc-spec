# Evaluation Cascade

## 10-Step First-Deny-Wins Cascade

```
EVALUATE request received
        │
        v
   ┌─────────────┐
   │ 1. DOC      │──No──> DENIED (intent_denied: "DOC not found")
   │    exists?   │
   └──────┬──────┘
          │ Yes
          v
   ┌─────────────┐
   │ 2. DOC      │──No──> DENIED (intent_denied: "DOC not frozen")
   │    frozen?   │
   └──────┬──────┘
          │ Yes
          v
   ┌─────────────┐
   │ 3. DOC not  │──No──> DENIED (intent_denied: "DOC expired")
   │    expired?  │
   └──────┬──────┘
          │ Yes
          v
   ┌─────────────┐
   │ 4. Action   │──Yes─> DENIED (intent_denied: "Action prohibited")
   │  prohibited? │
   └──────┬──────┘
          │ No
          v
   ┌─────────────┐
   │ 5. Action   │──No──> DENIED (intent_denied: "Action not allowed")
   │    allowed?  │
   └──────┬──────┘
          │ Yes
          v
   ┌─────────────┐
   │ 6. Max      │──Yes─> DENIED (trajectory_denied: "Max actions reached")
   │  exceeded?   │
   └──────┬──────┘
          │ No
          v
   ┌─────────────┐
   │ 7. Required │──No──> DENIED (trajectory_denied: "Predecessor missing")
   │  predecessor │
   │  satisfied?  │
   └──────┬──────┘
          │ Yes
          v
   ┌─────────────┐
   │ 8. Prohibited│──Yes─> DENIED (trajectory_denied: "Prohibited sequence")
   │   sequence?  │
   └──────┬──────┘
          │ No
          v
   ┌─────────────┐
   │ 9. Semantic │──Fail─> DENIED (intent_denied: "Inconsistent with purpose")
   │  consistency │         [OPTIONAL - implementation defined]
   │  (optional)  │
   └──────┬──────┘
          │ Pass/Skip
          v
   ┌─────────────┐
   │ 10. Drift   │──Signal─> emit CAEP event (informational only)
   │  detection   │          [OPTIONAL - does not block]
   │  (optional)  │
   └──────┬──────┘
          │
          v
      ALLOWED
```

## Denial Categories

| Category | Steps | Meaning |
|----------|-------|---------|
| `intent_denied` | 1, 2, 3, 4, 5, 9 | Action not aligned with declared outcome |
| `trajectory_denied` | 6, 7, 8 | Execution history constraint violated |
| `authorization_denied` | (pre-cascade) | OAuth-level denial (checked before DOC evaluation) |

## V1 Implementation Mapping

| Spec Step | V1 evaluate.go | Status |
|-----------|---------------|--------|
| 1. DOC exists | `s.docs[docID]` check | Implemented |
| 2. DOC frozen | `doc.Status != DOCStatusFrozen` | Implemented |
| 3. Not expired | `time.Now().After(doc.ExpiresAt)` | Implemented |
| 4. Not prohibited | `range mr.ProhibitedTools` | Implemented |
| 5. Is allowed | `range mr.AllowedTools` | Implemented |
| 6. Max actions | `len(doc.Trajectory) >= mr.Constraints.MaxToolCalls` | Implemented |
| 7. Predecessors | `mr.Constraints.RequiredPredecessors[plannedTool]` | Implemented |
| 8. Sequences | `mr.Constraints.ProhibitedSequences` | Implemented |
| 9. Semantic | Not implemented | NEW in spec |
| 10. Drift | Not implemented | NEW in spec |
