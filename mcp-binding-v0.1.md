# DOC Protocol: MCP Binding

**Desired Outcome Contracts — Model Context Protocol Extension Profile**

| | |
|---|---|
| **Version** | 0.1.0 (Working Draft) |
| **Date** | 2026-03-09 |
| **Core Spec** | doc-v0.1.md |
| **Extension ID** | `io.strata/intent-auth` |

---

## 1. Overview

This document defines how the Desired Outcome Contracts (DOC) protocol binds to the Model Context Protocol (MCP). It specifies capability negotiation, new MCP methods for intent primitives, and integration with existing MCP operations.

This binding is the primary protocol binding for the DOC protocol. The core specification (doc-v0.1.md) defines transport-agnostic concepts; this document defines their MCP-specific realization.

---

## 2. Capability Negotiation

### 2.1 Extension Declaration

During the MCP `initialize` handshake, a server that supports DOC intent authorization MUST declare the capability:

```json
{
  "jsonrpc": "2.0",
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-03-26",
    "capabilities": {
      "experimental": {
        "io.strata/intent-auth": {
          "version": "0.1.0",
          "primitive_profile": "doc-core-v0.1",
          "features": {
            "negotiate": true,
            "drift_detection": false,
            "attribution": true
          }
        }
      }
    }
  }
}
```

### 2.2 Feature Flags

| Feature | Default | Description |
|---------|---------|-------------|
| `primitive_profile` | `doc-core-v0.1` | Primitive profile identifier (Section 6.11 of core spec) |
| `negotiate` | false | Server supports NEGOTIATE primitive (Pattern C) |
| `drift_detection` | false | Server emits CAEP drift signals |
| `attribution` | false | Server produces attribution records on completion |
| `delegation` | false | Server supports multi-agent DOC delegation |

### 2.3 Client Acknowledgment

A client that supports intent authorization MUST acknowledge the capability in the `initialized` notification:

```json
{
  "jsonrpc": "2.0",
  "method": "initialized",
  "params": {
    "experimental": {
      "io.strata/intent-auth": {
        "version": "0.1.0",
        "principal": "user@example.com",
        "agent": {
          "type": "mcp-client",
          "provider": "anthropic",
          "instance_id": "session-uuid"
        }
      }
    }
  }
}
```

---

## 3. Intent Methods

### 3.1 Method Namespace

All intent methods use the `intent/` namespace:

| Method | Direction | Core Primitive |
|--------|-----------|---------------|
| `intent/registry` | client → server | (discovery) |
| `intent/classify` | client → server | CLASSIFY |
| `intent/propose` | client → server | PROPOSE |
| `intent/select` | client → server | SELECT |
| `intent/negotiate` | client → server | NEGOTIATE |
| `intent/consent` | client → server | CONSENT |
| `intent/evaluate` | client → server | EVALUATE |
| `intent/attest` | client → server | ATTEST |
| `intent/revoke` | client → server | REVOKE |
| `intent/complete` | client → server | COMPLETE (agent-initiated) |
| `intent/status` | client → server | (query) |

### 3.2 intent/registry

Returns available outcome types.

**Request:**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "intent/registry",
  "params": {}
}
```

**Response:**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "version": "0.1.0",
    "server": "enterprise-ledger",
    "outcome_types": [
      {
        "id": "account_inquiry",
        "name": "Account Inquiry",
        "description": "Read-only access to account information and transaction history.",
        "allowed_actions": ["listAccounts", "getAccount", "getTransactions"],
        "prohibited_actions": ["updateAccountStatus", "getCustomerPII", "getAuditLog"],
        "constraints": {
          "max_actions": 10,
          "timeout_seconds": 300
        },
        "human_register": "Look up account details and transaction history"
      }
    ]
  }
}
```

### 3.3 intent/classify

Maps a tool name to matching outcome types.

**Request:**
```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "intent/classify",
  "params": {
    "tool_name": "getAccount"
  }
}
```

**Response:**
```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tool_name": "getAccount",
    "outcome_types": [
      {
        "id": "account_inquiry",
        "name": "Account Inquiry",
        "match_score": 1.0
      },
      {
        "id": "account_management",
        "name": "Account Management",
        "match_score": 0.8
      }
    ]
  }
}
```

### 3.4 intent/consent

Creates and freezes a DOC in a single operation (combining CONSENT + BIND for V1 compatibility).

**Request:**
```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "intent/consent",
  "params": {
    "outcome_type": "account_inquiry",
    "confirmed_by": "user@example.com",
    "consent_method": "hitl_browser_popup"
  }
}
```

**Response:**
```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "doc_id": "doc-uuid",
    "status": "frozen",
    "doc_hash": "sha256:abc123...",
    "expires_at": "2026-03-09T10:35:00Z",
    "machine_register": {
      "outcome_type_id": "account_inquiry",
      "allowed_actions": ["listAccounts", "getAccount", "getTransactions"],
      "prohibited_actions": ["updateAccountStatus", "getCustomerPII", "getAuditLog"],
      "constraints": {
        "max_actions": 10,
        "timeout_seconds": 300
      }
    }
  }
}
```

### 3.5 intent/evaluate

Pre-flight check before executing a tool call.

**Request:**
```json
{
  "jsonrpc": "2.0",
  "id": 4,
  "method": "intent/evaluate",
  "params": {
    "doc_id": "doc-uuid",
    "planned_action": "getAccount",
    "action_params": { "account_id": "12345" }
  }
}
```

**Response:**
```json
{
  "jsonrpc": "2.0",
  "id": 4,
  "result": {
    "decision": "allowed",
    "doc_id": "doc-uuid",
    "doc_hash": "sha256:abc123..."
  }
}
```

### 3.6 intent/attest

Records a tool execution in the trajectory.

**Request:**
```json
{
  "jsonrpc": "2.0",
  "id": 5,
  "method": "intent/attest",
  "params": {
    "doc_id": "doc-uuid",
    "action": "getAccount",
    "params": "{\"account_id\": \"12345\"}",
    "result": "{\"status\": \"active\"}"
  }
}
```

### 3.7 intent/revoke

Terminates a DOC.

**Request:**
```json
{
  "jsonrpc": "2.0",
  "id": 6,
  "method": "intent/revoke",
  "params": {
    "doc_id": "doc-uuid",
    "reason": "Task completed"
  }
}
```

---

## 4. Integration with tools/call

### 4.1 Intent Headers in Tool Calls

When the `io.strata/intent-auth` capability is negotiated, `tools/call` requests MUST include intent context in the `_meta` field:

```json
{
  "jsonrpc": "2.0",
  "id": 7,
  "method": "tools/call",
  "params": {
    "name": "getAccount",
    "arguments": { "account_id": "12345" },
    "_meta": {
      "intent": {
        "doc_id": "doc-uuid",
        "doc_hash": "sha256:abc123...",
        "outcome_type": "account_inquiry"
      }
    }
  }
}
```

### 4.2 Server-Side Validation

When a server receives a `tools/call` with intent metadata, it SHOULD:
1. Verify the `doc_id` references a valid, frozen DOC
2. Verify the `doc_hash` matches the confirmed DOC hash
3. Verify the requested tool is in `allowed_actions` (or delegate to the intent service)

If validation fails, the server MUST return an error:

```json
{
  "jsonrpc": "2.0",
  "id": 7,
  "error": {
    "code": -32600,
    "message": "Intent authorization denied",
    "data": {
      "denial_category": "intent_denied",
      "reason": "Tool 'getCustomerPII' is not in allowed_actions for outcome type 'account_inquiry'",
      "doc_id": "doc-uuid"
    }
  }
}
```

### 4.3 Graceful Degradation

If the server does not support `io.strata/intent-auth`, the client SHOULD fall back to standard `tools/call` without intent metadata. This ensures backward compatibility with MCP servers that do not implement intent authorization.

---

## 5. Action Identifier Mapping

In the MCP binding, action identifiers map directly to MCP tool names:

| Abstract Action ID | MCP Tool Name |
|-------------------|---------------|
| `read_accounts_list` | `listAccounts` |
| `read_account` | `getAccount` |
| `read_transactions` | `getTransactions` |
| `modify_account_status` | `updateAccountStatus` |
| `read_customer_pii` | `getCustomerPII` |
| `read_audit_log` | `getAuditLog` |

Implementations MAY use MCP tool names directly as action identifiers when only the MCP binding is in use. The mapping layer is provided for multi-binding deployments.

---

## 6. HITL Integration

### 6.1 Browser Popup Flow

The V1 reference implementation uses a browser popup for HITL consent. The flow:

1. Client detects a tool call requires a new DOC
2. Client calls `intent/classify` to get matching outcome types
3. Client opens browser popup displaying the human register and outcome type details
4. User reviews and clicks Approve or Deny
5. If approved, client calls `intent/consent` with the user's identity
6. Client receives frozen DOC with `doc_id` and `doc_hash`
7. Client includes intent metadata in subsequent `tools/call` requests

### 6.2 API-Based HITL

For headless or API-based deployments, HITL consent MAY be obtained through:
- A webhook callback to an external consent service
- A pending approval queue that the principal checks asynchronously
- Integration with an existing approval workflow (e.g., Slack, Teams)

The consent method MUST be recorded in the DOC's `confirmation.consent_method` field.

---

## 7. Error Codes

| Code | Message | Description |
|------|---------|-------------|
| -32600 | Intent authorization denied | Action denied by DOC evaluation |
| -32601 | No active DOC | No frozen DOC exists for this session |
| -32602 | DOC expired | The active DOC has expired |
| -32603 | Classification failed | No outcome types match the requested action |
| -32604 | HITL required | Action requires human consent that has not been obtained |
| -32605 | Negotiation rejected | A NEGOTIATE proposal was rejected by policy |

---

## 8. V1 Compatibility

The V1 reference implementation uses HTTP headers (`X-Intent-Doc-Id`, `X-Intent-Doc-Hash`, `X-Intent-Outcome-Type`) injected by the MCP auth proxy. This MCP binding supersedes the header-based approach by carrying intent context directly in the MCP protocol via `_meta` fields.

Deployments that use a gateway proxy (such as Maverics) between the MCP client and MCP server MAY continue to use HTTP headers for the gateway leg while using MCP `_meta` for the end-to-end client-server communication.
