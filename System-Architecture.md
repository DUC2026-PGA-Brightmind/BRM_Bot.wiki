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
## 8. Architectural Refactoring: (Isolated Services & Command Logical Pattern)

To achieve a strict **Separation of Concerns (SoC)** and prevent fat monolithic entry points, the repository codebase has been fully refactored into a layered architecture using Python. All heavy computational logic, multi-table database queries, and third-party API configurations are completely decoupled from the main interface runtime.

### 8.1 Architectural Layout Blueprint

The system divides operational workflows into three distinct architectural layers to maximize modifiability and prevent system deadlocks:

* **The Command Logical Layer (`src/handlers/bot_handler.py`):** Acts as the clean interface intermediary. It handles user command input mapping, parses raw payload arguments, enforces data-type parsing validation, catches early runtime execution errors, and transforms calculated raw logic data into presentation-grade Markdown text formatting for the user interface.
* **The Domain Service Layer (`src/services/payroll_service.py`):** A platform-agnostic service layer containing core corporate business rules, math aggregations, and secure relational query transactions. It operates independently of the Telegram API platform, making it fully reusable for future web administration dashboards or REST frameworks.
* **The Integration Gateway Layer (`src/services/external_service.py`):** Manages all asynchronous input/output (Async I/O) handshake pipelines with external third-party microservices and features isolated crash-protection fallback networks.

---

### Layered System Processing Flow

The table below demonstrates the strict data-flow traceability and layer isolation enforced across the platform:

| Step | Processing Component | Layer Responsibility | Architectural Boundary Verification |
| :--- | :--- | :--- | :--- |
| **1. Ingress** | `src/main.py` | Master Process Router | Listens to specific text commands (`/payroll`, `/materials`) and routes contexts directly into safe interface handlers. |
| **2. Parse & Check** | `src/handlers/bot_handler.py` | Command Logical Layer | Extracts parameter arguments, validates text strings into target data types (e.g., Integer mapping), and flags immediate input syntax validation errors. |
| **3. Core Logic** | `src/services/payroll_service.py` | Domain Service Layer | Interacts directly with database connection pools, computes itemized math aggregations, and fires manual database transaction rollbacks upon structural entity failure. |
| **4. Integration** | `src/services/external_service.py` | Integration Gateway Layer | Executes non-blocking asynchronous calls out to external networks with active try-catch wrappers to isolate connection drop failures. |
| **5. Egress View** | `src/handlers/bot_handler.py` | Command Logical Layer | Receives safe domain result states, formats aesthetic Markdown UI views, and dispatches the visual payload to the active worker. |

---

### Runtime Integrity & Exception Verification

To pass the Week 7 and Week 9 Milestone audits, the **Command Logical Layer** and **Integration Gateway Layer** implement specialized protection blocks to prevent central master server crashes:

#### 1. Command Parameter Validation & Structural Rollbacks
Inside the Command Logical Layer, any empty parameter call or string type violation (e.g., passing alphanumeric text like `/payroll abc` instead of a proper integer employee ID) is trapped instantly using explicit try-except code frames. This intercepts structural engine data-type errors and halts execution gracefully before faulty data values reach the primary relational query blocks, ensuring consistent **Runtime Integrity**.

#### 2. Live Third-Party Mockup & Async Exception Fallback Mode
To simulate external financial integrations without introducing unnecessary runtime dependencies or overhead, the platform utilizes asynchronous I/O loops via Python's `asyncio` framework:
* **National Bank of Cambodia - Bakong System Simulator:** Simulates secure distributed ledger settlement hooks, latency, and request-response transaction ID receipts.
* **Live Exchange Rate / Mapping Drops:** Connects out to active endpoints to pull real-time conversion rates or tracking parameters. 
* **Graceful Degradation Guard:** If an external connection drops or times out (such as during an intentional instructor network drop simulation), the integration service traps the network exception gracefully, drops into **Fallback Mode**, and feeds the system a localized, predetermined baseline dataset (e.g., caching a safe rate of `1 USD = 4100 KHR`). The bot remains fully interactive, reports the incident transparently to the user, and **guarantees the core master server process never experiences a critical crash.**