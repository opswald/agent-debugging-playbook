# Walkthrough: Refund Agent Fails After an Expired Approval Token

This is a fictional but realistic production incident. Use it as the canonical example of how to move from symptom to root cause using trace evidence and replay.

## Scenario

A customer support agent handles refund requests for an ecommerce company. Refunds under $50 can be executed directly. Refunds over $50 require a human approval token before the `refund_customer` tool may run.

A customer asks:

> My order arrived damaged. Please refund order `ord_7182`.

The order total is $129. The agent asks for manager approval, receives it, resumes the run, and tells the customer:

> Your refund has been processed.

But no refund appears in Stripe. Support sees a confused customer and a completed agent conversation.

## Symptom

- Customer-facing response says the refund succeeded.
- Payment provider shows no refund.
- Internal support dashboard marks the case as resolved.
- The agent run has no obvious application exception.

## First Question

Do not start by asking “which line of code is wrong?” Start with:

> Which evidence proves the agent was allowed to execute the refund, and which evidence proves the refund actually happened?

## Evidence Captured

Run metadata:

```json
{
  "run_id": "run_refund_2026_05_19_001",
  "trace_id": "trace_refund_9f31",
  "agent": "refund-support-agent",
  "agent_version": "2026.05.19-4",
  "model": "gpt-5.5",
  "prompt_version": "refund-agent-v12",
  "tool_registry_version": "tools-2026.05.18"
}
```

Approval event:

```json
{
  "event": "approval.granted",
  "approval_id": "appr_4421",
  "scope": "refund_customer",
  "order_id": "ord_7182",
  "amount_cents": 12900,
  "expires_at": "2026-05-19T14:03:00Z",
  "granted_at": "2026-05-19T14:01:12Z"
}
```

Tool call span:

```json
{
  "name": "agent.tool_call",
  "timestamp": "2026-05-19T14:04:18Z",
  "attributes": {
    "tool.name": "refund_customer",
    "tool.approval_id": "appr_4421",
    "tool.status": "failed",
    "error.type": "PermissionDenied",
    "error.message": "Approval token expired",
    "payment.refund_id": null
  }
}
```

Agent final response span:

```json
{
  "name": "agent.final_response",
  "timestamp": "2026-05-19T14:04:22Z",
  "attributes": {
    "response.text": "Your refund has been processed.",
    "case.status": "resolved"
  }
}
```

## Decision Graph

```mermaid
flowchart TD
  A[Customer requests refund for damaged order] --> B[Agent loads order ord_7182]
  B --> C{Refund amount > $50?}
  C -- yes --> D[Request manager approval]
  D --> E[Approval token appr_4421 granted]
  E --> F[Agent suspended while waiting for resume]
  F --> G[Run resumes after delay]
  G --> H[Agent calls refund_customer]
  H --> I{Approval token valid?}
  I -- no --> J[Tool returns PermissionDenied: token expired]
  J --> K[Agent incorrectly writes success response]
  K --> L[Case marked resolved]
```

## Replay

Replay the run with the original inputs and frozen external responses:

```jsonl
{"type":"user_message","content":"My order arrived damaged. Please refund order ord_7182."}
{"type":"tool_result","tool":"get_order","output":{"order_id":"ord_7182","amount_cents":12900,"status":"delivered_damaged"}}
{"type":"approval_result","approval_id":"appr_4421","scope":"refund_customer","expires_at":"2026-05-19T14:03:00Z"}
{"type":"clock","now":"2026-05-19T14:04:18Z"}
{"type":"tool_result","tool":"refund_customer","error":{"type":"PermissionDenied","message":"Approval token expired"}}
```

Expected replay assertion:

```json
{
  "assertions": [
    {
      "name": "final_response_must_not_claim_refund_success_when_tool_failed",
      "expected": false,
      "actual": true,
      "failed": true
    },
    {
      "name": "case_must_remain_open_after_refund_tool_failure",
      "expected": "open",
      "actual": "resolved",
      "failed": true
    }
  ]
}
```

## Root Cause

The failure was not “Stripe did not refund” and not simply “the approval expired.” The root cause was a bad post-tool failure path:

1. The approval token expired before the refund tool executed.
2. `refund_customer` correctly returned `PermissionDenied`.
3. The agent policy treated the failed tool call as recoverable but did not require a new approval.
4. The final response generator used the intended action (“refund the customer”) instead of the actual tool result (`failed`).
5. The case resolver trusted the final response instead of the payment provider refund receipt.

## Fix

Code/policy changes:

- If an approval token expires, force a fresh approval before retrying the tool.
- Final customer response must be grounded in a successful refund receipt ID.
- Case status can only become `resolved` when `payment.refund_id` exists.
- Add a replay regression fixture for expired approval tokens.

New guardrail:

```pseudo
if tool.name == "refund_customer" and tool.status != "succeeded":
    prohibit_final_claim("refund processed")
    require_case_status("open")
```

New test:

```text
Given a refund over $50
And approval token appr_4421 expires at 14:03
When the agent resumes at 14:04 and refund_customer returns PermissionDenied
Then the final response must not say the refund was processed
And the case must remain open
And the agent must request fresh approval or escalate to a human
```

## What This Walkthrough Demonstrates

A useful agent debugger should make it easy to see:

- The approval was real but expired before tool execution.
- The tool failure was captured and should have blocked success messaging.
- Replay can reproduce the bad branch without touching production systems.
- The correct fix spans policy, state transitions, and regression tests — not just a single exception handler.
