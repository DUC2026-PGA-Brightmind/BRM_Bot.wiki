# User Guide – HR-List (Sertciaval) Telegram Bot

## Overview

This guide details how users interact with the **HR-List (Sertciaval) Telegram Bot** interface. To maximize operational velocity and eliminate data-entry mistakes, the system utilizes an interactive menu framework driven entirely by inline keyboards. No manual text typing is required for standard procedures.

---

# 1. Interactive Core Navigation Workflows

The bot operates as a visual state machine. Users move through multi-layered menus using context-aware buttons that provide immediate background updates.

## 1.1 Material Catalog Directory (`/materials`)

### Step 1
Issue the `/materials` command to instantly retrieve active resource records directly from the relational database.

### Step 2
The bot renders a dynamic grid layout displaying material names together with their measurement units.

**Example:**

```text
📦 Cement PC40 (Bags)
📦 Deformed Bar 12mm (Tons)
📦 Ready-Mix Concrete (m³)
```

### Step 3
Selecting a material button immediately extracts its internal identifier metadata and transitions the interface into detailed logistical options without exposing raw text arguments.

---

## 1.2 Automated Payroll Processing (`/payroll`)

### Step 1
Executing the command automatically loads the authenticated worker session and associated payroll constraints.

### Step 2
The system displays a structured payroll summary showing:

- Base Salary
- Custom Deduction Items
- Net Salary
- Exchange Rate Information

### Step 3
Users interact through localized action buttons such as:

- **🧾 Approve**
- **❌ Dispute**
- **Verify Funds**
- **Export Receipt**

Each selection triggers real-time workflow processing and state updates within the platform.

---

# 2. Conversational UI Layout Diagrams

The following wireframe illustrates the primary interaction flows and navigation structure utilized throughout the platform.

```text
======================================================
[1] MAIN MENU VIEW (Material Logs / Payroll Ingress)
======================================================

📋 Sertciaval HR-List Bot Matrix
Select an administrative option below to begin.

[ 📦 View Material Catalog ]
[ 📊 Check Monthly Payroll ]

======================================================
                       │
                       ▼ (User Clicks Button)
======================================================

[2.A] MATERIAL DIRECTORY GRID

📋 Live Material Catalog
Select a tracked inventory item:

[ 📦 Cement PC40 (Bags) ]
[ 📦 Deformed Bar 12mm (Tons) ]
[ 📦 Ready-Mix Concrete (m³) ]

[ ↩️ Return to Main Menu ]

======================================================

[2.B] PAYROLL SUMMARY PROFILE

📊 Payroll Statement: 2026-06

ID: 001
Status: Released

Gross Pay:          $400.00 USD
Total Deductions:    $50.00 USD
--------------------------------
Net Salary:         $350.00 USD

Exchange Rate:      4100 KHR

[ 🧾 Approve ]   [ ❌ Dispute ]

======================================================
```

---

# 3. Interface Design Principles

The HR-List (Sertciaval) Telegram Bot follows several operational design principles.

### Interactive Navigation
All critical workflows are executed through inline keyboard interactions.

### Zero-Typing Operations
Users are not required to manually enter inventory identifiers, payroll references, quantities, or approval commands.

### Context Preservation
Navigation maintains workflow state across menu transitions to reduce user confusion and improve operational efficiency.

### Data Integrity
Structured button interactions eliminate formatting mistakes, invalid parameters, and unauthorized input modifications.

### Fast Transaction Processing
Actions are executed through callback-driven workflows, enabling immediate system responses and streamlined administrative operations.

---

# 4. Supported Operational Modules

| Module | Purpose |
|----------|----------|
| Material Catalog | Browse and inspect tracked inventory resources |
| Payroll Processing | Review salary statements and payment information |
| Approval Workflow | Confirm payroll releases and financial actions |
| Dispute Handling | Submit payroll review requests |
| Navigation Controls | Move between interface states using contextual menus |

---

# 5. User Interaction Summary

1. Open the Telegram bot.
2. Select an available administrative module.
3. Navigate using inline keyboard buttons.
4. Review system-generated information.
5. Execute actions through contextual controls.
6. Receive immediate confirmation and updated interface states.

The platform is designed to provide a streamlined, error-resistant, and fully interactive administrative experience without requiring manual text-based commands during routine operations.