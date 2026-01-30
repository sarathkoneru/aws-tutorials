# Lambda Durable Functions - Project Analysis

## Overview

This project is a **Proof of Concept (PoC)** demonstrating the **"Durable Functions" pattern** using AWS Lambda. It solves a fundamental limitation of AWS Lambda: the 15-minute maximum execution timeout.

The project implements a **Human Approval Workflow** where an expense report can wait for manager approval for **days or weeks** without any Lambda function running (and therefore at virtually zero cost).

---

## The Problem It Solves

### Standard Lambda Limitations
- Maximum timeout: **15 minutes**
- You pay while Lambda is running
- Cannot "pause" and wait for external events (like human decisions)

### Durable Functions Solution
- Workflows can pause for **days/weeks**
- No Lambda running during suspension = **no cost**
- Resume exactly where you left off via **callbacks**

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         PHASE 1: SUBMISSION                              │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
    Employee Submits Expense        │
    POST /submit                    ▼
                         ┌──────────────────────┐
                         │ ExpenseSubmission    │
                         │ Handler (Lambda)     │
                         │                      │
                         │ 1. Parse request     │
                         │ 2. Generate IDs      │
                         │ 3. Save checkpoint   │───────▶  DynamoDB
                         │ 4. Send email        │───────▶  SES → Manager
                         │ 5. Mark SUSPENDED    │
                         └──────────────────────┘
                                    │
                                    ▼
                            Lambda EXITS
                         (No cost during wait!)

┌─────────────────────────────────────────────────────────────────────────┐
│                    PHASE 2: WAITING (SUSPENSION)                         │
└─────────────────────────────────────────────────────────────────────────┘

    ⏰ Minutes, hours, or DAYS pass...
    📧 Manager sees email with APPROVE/REJECT buttons
    💰 No Lambda running = No cost!
    📝 State safely persisted in DynamoDB

┌─────────────────────────────────────────────────────────────────────────┐
│                    PHASE 3: APPROVAL (RESUMPTION)                        │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
    Manager clicks approve/reject   │
    GET /approval?action=approve    ▼
                         ┌──────────────────────┐
                         │ ApprovalCallback     │
                         │ Handler (Lambda)     │
                         │                      │
                         │ 1. Validate token    │
                         │ 2. Load checkpoint   │◀───────  DynamoDB
                         │ 3. Calculate wait    │
                         │ 4. Process decision  │
                         │ 5. Notify employee   │───────▶  SES
                         │ 6. Complete workflow │
                         └──────────────────────┘
                                    │
                                    ▼
                            Workflow Complete!
```

---

## Key Components

### 1. AWS Resources (template.yaml)

| Resource | Purpose |
|----------|---------|
| **DynamoDB Table** | Stores workflow checkpoints (state persistence) |
| **ExpenseSubmissionFunction** | Lambda that initiates and suspends workflows |
| **ApprovalCallbackFunction** | Lambda that resumes workflows on callback |
| **API Gateway** | REST endpoints for submission and callbacks |
| **SES** | Sends approval request and notification emails |

### 2. Java Components

| Component | Location | Purpose |
|-----------|----------|---------|
| `ExpenseSubmissionHandler` | `handler/` | Handles POST /submit - creates workflow, saves checkpoint, sends email, suspends |
| `ApprovalCallbackHandler` | `handler/` | Handles GET /approval - validates token, loads checkpoint, resumes, completes |
| `StateManager` | `service/` | DynamoDB operations for checkpointing (save/load/update workflow state) |
| `EmailService` | `service/` | SES operations for sending approval/notification emails |
| `WorkflowState` | `model/` | Workflow checkpoint data (status, timestamps, token, expense report) |
| `ExpenseReport` | `model/` | Expense report data (employee, amount, category, description) |

---

## Three Core Patterns Demonstrated

### 1. CHECKPOINTING
Persisting workflow state to DynamoDB so execution can resume later.

```java
// Save checkpoint
WorkflowState workflowState = new WorkflowState(workflowId, reportId, expenseReport);
stateManager.saveWorkflowState(workflowState);

// Load checkpoint (later, in callback)
WorkflowState state = stateManager.getWorkflowState(workflowId);
```

### 2. SUSPENSION
Marking the workflow as "waiting" and exiting Lambda (no running Lambda = no cost).

```java
// Suspend workflow - Lambda exits after this
stateManager.suspendWorkflow(workflowId);
// Lambda function returns, but workflow state is preserved!
```

### 3. CALLBACK
Resuming the workflow when the manager responds via email link.

```java
// URL in email: /approval?workflowId=xxx&token=yyy&action=approve

// In callback handler:
if (!stateManager.validateApprovalToken(workflowId, token)) {
    return error("Invalid approval link");
}
WorkflowState state = stateManager.getWorkflowState(workflowId);
// Continue from where we left off!
```

---

## Workflow State Machine

```
SUBMITTED ──▶ PENDING_APPROVAL ──┬──▶ APPROVED ──▶ PAYMENT_PROCESSED
                                 │
                                 └──▶ REJECTED
```

| Status | Description |
|--------|-------------|
| `SUBMITTED` | Initial state when expense report is created |
| `PENDING_APPROVAL` | **SUSPENDED** - waiting for manager (can be days!) |
| `APPROVED` | Manager approved, processing payment |
| `REJECTED` | Manager rejected |
| `PAYMENT_PROCESSED` | Final state, payment completed |

---

## Cost Analysis

### Traditional Polling Approach
```
30 days × 24 hours × 120 checks/hour = 86,400 Lambda invocations
Cost: ~$15-20 per workflow
```

### Durable Function Approach
```
2 Lambda invocations total (submit + callback)
Cost: ~$0.0002 per workflow
```

**Savings: 99.999%**

---

## Security Features

1. **Approval Token**: UUID token generated per workflow, stored in DynamoDB
2. **Token Validation**: Callback must provide valid token to resume workflow
3. **Idempotency**: Same link clicked twice returns "already processed"
4. **Status Check**: Workflow must be in `PENDING_APPROVAL` to be approved/rejected

---

## How to Use

### Deploy
```bash
cd human-approval-workflow
mvn clean package -f ApprovalFunction/pom.xml
sam deploy --guided
```

### Test
```bash
# Submit expense
curl -X POST https://YOUR_API/submit \
  -H "Content-Type: application/json" \
  -d '{
    "employeeId": "emp-001",
    "employeeName": "John Doe",
    "employeeEmail": "john@example.com",
    "managerEmail": "manager@example.com",
    "amount": 150.00,
    "category": "Travel",
    "description": "Client meeting"
  }'

# Manager clicks link in email to approve/reject
# Workflow resumes and completes!
```

---

## Real-World Applications

This pattern is ideal for:

1. **Human-in-the-Loop Workflows** - Approvals, reviews, manual verification
2. **Long-Running Processes** - Document processing, video encoding queues
3. **Scheduled Follow-ups** - Reminders days/weeks later
4. **External Integration** - Waiting for third-party webhooks
5. **Multi-Stage Approvals** - Sequential approval chains

---

## Comparison with AWS Step Functions

| Feature | This PoC | AWS Step Functions |
|---------|----------|-------------------|
| Checkpointing | Manual (DynamoDB) | Built-in |
| Suspension | Manual (email callback) | Built-in (`.waitForTaskToken`) |
| Cost | Lambda + DynamoDB | State transitions |
| Flexibility | Full control | Opinionated workflow |
| Learning Curve | Shows underlying concepts | Abstracts complexity |

**Value of this PoC**: Understanding these patterns helps you use Step Functions more effectively and handle custom scenarios that Step Functions don't cover.

---

## Summary

This project demonstrates that "impossible" Lambda behavior is achievable through:

- **Checkpointing** → State persists in DynamoDB
- **Suspension** → Lambda exits, no cost during wait
- **Callbacks** → Resume workflow via API calls

The expense approval workflow is just one example. The same patterns apply to any long-running, human-in-the-loop, or event-driven workflow that needs to pause indefinitely and resume when triggered.
