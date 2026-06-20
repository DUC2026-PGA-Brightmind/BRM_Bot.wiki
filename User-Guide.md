# HR-List (Sertciaval) Telegram Bot User Guide

## Overview

This guide details how users interact with the **HR-List (Sertciaval) Telegram Bot** interface. To maximize operational velocity and eliminate data-entry mistakes, the system utilizes an interactive menu framework driven entirely by inline keyboards. No manual text typing is required for standard procedures.

---

# 1. Interactive Core Navigation Workflows

The bot operates as a visual state machine. Users move through multi-layered menus using context-aware buttons that provide immediate background updates.

## 1.1 Material Catalog Directory (`/materials`)

### Step 1
Issue the `/materials` command to instantly pull active resource rows directly from the relational database schema.

### Step 2
The bot renders a dynamic grid layout listing material names along with their units.

**Example:**

- 📦 Cement PC40 (Bags)
- 📦 Deformed Bar 12mm (Tons)
- 📦 Ready-Mix Concrete (m³)

### Step 3
Selecting a material button instantly extracts its internal ID metadata token without revealing raw text arguments, transitioning the view into granular logistical options.

---

## 1.2 Automated Payroll Processing (`/payroll`)

### Step 1
Triggering the command automatically extracts the worker's integrated user session constraints.

### Step 2
The dashboard renders an aesthetic breakdown statement calculating:

- Base salaries
- Custom deduction lines
- Net salary values

### Step 3
The user clicks localized functional buttons such as:

- **[Verify Funds]**
- **[Export Receipt]**

These actions process real-time state mutations directly within the system.

---

# 2. Conversational UI Layout Diagrams

The structural wireframe below maps the sequential button interfaces and exact interaction loops utilized across the platform.

```text
======================================================
[1] MAIN MENU VIEW (Material Logs / Payroll Ingress)
======================================================

📋 Sertciaval HR-List Bot Matrix
Select an administrative option below to begin.

[ 📦 View Material Catalog ]   [ 📊 Check Monthly Payroll ]

======================================================
                       │
                       ▼ (User Clicks Button)
======================================================

[2.A] MATERIAL DIRECTORY GRID     [2.B] PAYROLL SUMMARY PROFILE

======================================================

📋 Live Material Catalog          📊 Payroll Statement: 2026-06
Select a tracked inventory item:  ID: 001 | Status: Released

[ 📦 Cement PC40 (Bags) ]         Gross Pay:         $400.00 USD
[ 📦 Deformed Bar 12mm (Tons) ]   Total Deductions:  $50.00 USD
[ 📦 Ready-Mix Concrete (m³) ]    ------------------------------
                                  Net Salary:        $350.00 USD

[ ↩️ Return to Main Menu ]        Exchange Rate:     4100 KHR

                                  [ 🧾 Approve ] [ ❌ Dispute ]

======================================================
```

---

# 3. Behind-The-Scenes: Callback Data Payload Tokenization

Every inline button securely caches an invisible, colon-separated metadata string payload.

When clicked, the backend:

1. Captures the callback token.
2. Splits the structural parameters.
3. Evaluates business-processing logic.
4. Executes state validation and locking checks.
5. Instantly dismisses the Telegram client loading spinner to maintain smooth operation.

## Callback Structure

```text
action:reference_id
```

### Example

```text
Button Layout Interface              Tokenized Backend Payload Passed

┌───────────────────────────┐        ┌──────────────────────────────┐
│  [ 🧾 Approve Payroll ]   │ ────>  │   "approve_payroll:001"      │
└───────────────────────────┘        └──────────────────────────────┘
                                                    │
                                                    ▼ (String Unpacking)

                                     Action:       "approve_payroll"
                                     Reference ID: "001"
```

## Processing Flow

```text
User Clicks Button
        │
        ▼
Callback Query Received
        │
        ▼
Split Payload by ":"
        │
        ├── Action = approve_payroll
        └── ID = 001
        │
        ▼
Validate Record State
        │
        ▼
Apply Processing Lock
        │
        ▼
Execute Business Logic
        │
        ▼
Acknowledge Callback
        │
        ▼
Update UI Response
```

---

# 4. State Concurrency Protection

To prevent duplicate execution caused by rapid repeated button presses, the platform implements defensive state-control mechanisms.

## Protection Methods

### Record Status Flagging

```text
PENDING → PROCESSING → PROCESSED
```

Duplicate requests targeting records already marked as **PROCESSED** are automatically discarded.

### In-Memory Execution Locks

Temporary runtime locks are applied to active transactions.

**Example:**

```text
Lock Key:
approve_payroll:001
```

Any identical request received while the lock is active is ignored.

---

# 5. Loading Spinner Lifecycle Management

Telegram displays a loading spinner whenever a user presses an inline button.

To ensure a responsive experience, every callback handler must issue an acknowledgment.

### Example

```python
await query.answer()
```

This action:

- Stops the Telegram loading animation.
- Confirms receipt of the interaction.
- Prevents indefinite waiting states.
- Improves perceived application responsiveness.

---

# Summary

The HR-List (Sertciaval) Telegram Bot is designed around a fully interactive inline keyboard architecture that:

- Eliminates manual data entry.
- Uses structured callback payloads.
- Supports multi-step workflow navigation.
- Protects against race conditions and duplicate execution.
- Maintains responsive UI behavior through callback acknowledgments.
- Provides a scalable framework for payroll and inventory management operations.