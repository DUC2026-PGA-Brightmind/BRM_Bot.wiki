### Architecture Design Diagram

```mermaid
graph TD

    %% Client Tier
    subgraph Client_Tier["Client Presentation Layer"]
        A[Labour Workers] -->|Interact via UI| B[Telegram App]
        C[Managers / Supervisors] -->|Web Application| D[Manager Web Dashboard]
        E[HR Administrators] -->|Web Application| F[HR Admin Web Portal]
    end

    %% Edge Tier
    subgraph Edge_Tier["API Gateway & Ingress Layer"]
        B -->|Webhooks via HTTPS/SSL| G[API Gateway / Reverse Proxy]
        D -->|RESTful API / JSON| G
        F -->|RESTful API / JSON| G
    end

    %% Application Tier
    subgraph Application_Tier["Application & Compute Layer"]
        G -->|Route Traffic| H{Load Balancer}

        H -->|Field Actions| I[Telegram Bot Worker Service]
        H -->|Admin Management Actions| J[Core HR REST API Engine]

        I -->|Publish Event| K((Redis Event Queue))
        J -->|Subscribe / Broadcast| K
        K -->|Push Notification Event| I
    end

    %% Data Tier
    subgraph Data_Tier["Data Storage Layer"]
        I -->|Read / Write Session State| L[(Redis Cache / Session Store)]
        J -->|Relational Queries & Reporting| M[(MySQL Production Database)]
        I -->|Log Check-ins & Inventory Data| M
    end

    %% External Services
    subgraph External_Services["Third-Party Integrations"]
        I <-->|Telegram Bot API| N[Official Telegram Servers]
    end
```

## Database Schema

```mermaid
erDiagram

    DEPARTMENTS ||--o{ EMPLOYEES : contains
    ROLES ||--o{ EMPLOYEES : assigns

    EMPLOYEES ||--|| TELEGRAM_SESSIONS : owns
    EMPLOYEES ||--o{ ATTENDANCE_LOGS : records
    EMPLOYEES ||--o{ LEAVE_REQUESTS : submits
    EMPLOYEES ||--o{ PAYROLL_RECORDS : receives
    EMPLOYEES ||--o{ MATERIAL_LOGS : logs

    EMPLOYEES ||--o{ LEAVE_REQUESTS : approves
    EMPLOYEES ||--o{ PAYROLL_RECORDS : processes

    PAYROLL_RECORDS ||--o{ PAYROLL_DEDUCTIONS : contains

    DEPARTMENTS {
        INT id PK
        VARCHAR name
        TEXT description
        DATETIME created_at
    }

    ROLES {
        INT id PK
        VARCHAR title
        ENUM permissions
        DATETIME created_at
    }

    EMPLOYEES {
        INT id PK
        INT department_id FK
        INT role_id FK
        VARCHAR first_name
        VARCHAR last_name
        VARCHAR phone_number
        VARCHAR email
        DECIMAL base_salary
        ENUM status
        DATETIME hired_at
    }

    TELEGRAM_SESSIONS {
        BIGINT telegram_chat_id PK
        INT employee_id FK
        VARCHAR current_state
        VARCHAR registration_token
        DATETIME updated_at
    }

    ATTENDANCE_LOGS {
        BIGINT id PK
        INT employee_id FK
        DATE work_date
        DATETIME check_in
        DATETIME check_out
        VARCHAR location_gps
        ENUM status
    }

    LEAVE_REQUESTS {
        BIGINT id PK
        INT employee_id FK
        INT approved_by_manager_id FK
        DATE start_date
        DATE end_date
        ENUM leave_type
        ENUM status
        DATETIME requested_at
    }

    PAYROLL_RECORDS {
        BIGINT id PK
        INT employee_id FK
        INT processed_by_hr_id FK
        VARCHAR pay_period_month
        INT total_days_worked
        DECIMAL gross_pay
        DECIMAL total_deductions
        DECIMAL net_pay
        ENUM status
    }

    PAYROLL_DEDUCTIONS {
        BIGINT id PK
        BIGINT payroll_record_id FK
        ENUM type
        DECIMAL amount
        VARCHAR description
    }

    MATERIAL_LOGS {
        BIGINT id PK
        INT employee_id FK
        VARCHAR material_name
        DECIMAL quantity_adjusted
        ENUM unit
        ENUM transaction_type
        DATETIME logged_at
    }
```

# Project Structure
```text
src/
├── config/
│   └── database.py
│       # MySQL Connection Pool Management
│
├── controllers/
│   └── bot_router.py
│       # Telegram Update Router & Message Dispatcher
│
├── services/
│   ├── payroll_service.py
│   │   # Payroll Calculation Business Logic
│   │
│   └── external_service.py
│       # Async Integration Gateway (Bakong API)
│
└── models/
    └── schema.sql
        # MySQL Database Schema
```
## Architectural Refactoring: (Isolated Services Pattern)

To achieve a strict **Separation of Concerns (SoC)** and prevent fat controllers, the repository codebase has been refactored. All heavy computational logic and direct database queries have been completely decoupled from the Telegram command routing handler files.



###Architectural Layout Blueprint

The system splits responsibilities clearly between the interface layer and the domain service layer:
* **The Route Interface Handler (`src/controllers/botRouter.js`):** Functions strictly as a messaging intermediary. It captures the Telegram `ctx` (context), extracts payload strings, invokes the decoupled services, and formats the final markdown outputs to send text message receipts back to the user.
* **The Domain Service Helper (`src/services/payrollService.js`):** A platform-agnostic service layer containing pure corporate business rules, math aggregations, and data processing. It has no awareness of Telegram mechanics, allowing it to be reused for future web apps or REST APIs.

### Integration Verification (Asynchronous External Gateway)

To reflect real-world ecosystem dependencies without adding unnecessary financial overhead to the development phase, the platform implements decoupled asynchronous communication hooks inside `src/services/externalService.js`:

1. **Bakong Core Integration Simulator:** Uses JavaScript Promise abstractions and `setTimeout` delays to simulate secure ledger handshakes, network latency, and payload transaction ID mapping for worker salary distribution records.
2. **Geofencing / Reverse-Geocoding Check:** Asynchronously routes location string variables during Telegram check-ins to handle verification before updating the main relational database logs.