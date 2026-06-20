# Meeting Minutes Log

### Week 10: [13/June/2026] - Interactive UI Migration & State Concurrency Defenses

**Attending:** HOEUNG CHONGYEAN, LENG SOVATHANAK, LORK CHHANON, CHAN NITEH, HAM PITOU
### Status
**Sprint 5 Planning & Milestone 10 Verification Preparation**

### Decisions Made

   1. Elimination of Typed Arguments
Resolved to deprecate manual user text input for key business paths (such as selecting quantities, reviewing specific inventory arrays, or finalizing transaction checkouts). The bot must process these entirely through localized structural context menus and fluid custom inline layouts.

   2. Callback String Unpacking Pattern Adopted
Enforced a unified, colon-delimited token pattern (`action:reference_id`) for all custom inline button payloads to be systematically intercepted and split cleanly by an explicit callback query framework.

   3. Concurrency Control Implementation
Finalized a state-locking policy to neutralize double-click vulnerabilities. The system will explicitly flag target records as **PROCESSED** or utilize an in-memory execution lock to discard matching rapid-fire redundant requests.

   4. Graceful Spinner Dismissal
Mandated that every background callback handler route must actively issue an explicit UI acknowledgment to prevent the Telegram client's loading spinner from hanging indefinitely on user screens.

### Action Items

| Assignee | Task |
|-----------|------|
| **LENG SOVATHANAK** | Deploy the main centralized `callback_query_handler` module and integrate automated data-locking rules directly within the domain processing loops. |
| **HAM PITOU** | Initialize and illustrate the official **User Guide** page inside the corporate GitHub Wiki, featuring contextual layout state maps and step-by-step interactive navigation path graphics. |
| **HOEUNG CHONGYEAN** | Structure the active Sprint 5 execution dashboard columns, mapping advanced UI tasks directly to verification tracking issues. |
| **LORK CHHANON & CHAN NITEH** | Set up chaos double-click automation test frameworks to audit race-condition responses and verify correct interaction loading spinner lifecycles. |

## Week 9: [06/June/2026] - Technical Pivot & Exception Strategy
* **Attending:** HOEUNG CHONGYEAN, LENG SOVATHANAK, LORK CHHANON, CHAN NITEH, HAM PITOU
* **Status:** Phase 2 Audit & Week 9 Milestone Preparation
* **Decisions Made:**
    1. **Language Migration:** Officially pivoted the core backend engine from Node.js to **Python** to better utilize its robust async framework (`asyncio` & `python-telegram-bot`) for stable field operations.
    2. **Architectural Standard Alignment:** Confirmed the complete structural migration of file routes into `/src/handlers` and `/src/services` to enforce the strict Separation of Concerns Pattern mandated by the evaluation guidelines.
    3. **Fault Tolerance Strategy:** Finalized the implementation of a resilient integration layer (`external_service.py`) using `httpx` and fallback mock data traps to pass the Week 9 Exception Verification audit without crashing the central master process.
* **Action Items:**
    * **LENG SOVATHANAK** to deploy the Python `/materials` dynamic domain read handler and push the production `schema.sql` to `src/models/`.
    * **HAM PITOU** to rewrite the Architectural Layout and Exception Handling documentation on the GitHub Wiki to match the Python stack.
    * **HOEUNG CHONGYEAN** to map Sprint 4 validation issues, mock transaction failures, and code refactoring cards directly onto the Agile Project Board.
    * **LORK CHHANON & CHAN NITEH** to run automated simulated network drop test cases and capture edge-case execution logs for the live instructor review.

---

## Week 8: [30/May/2026] - Database Architecture & Live Domain Blueprint
* **Attending:** HOEUNG CHONGYEAN, LENG SOVATHANAK, LORK CHHANON, CHAN NITEH, HAM PITOU
* **Status:** Sprint 3 Review & Schema Verification
* **Decisions Made:**
    1. **Database Baseline Approved:** Finalized the Physical Entity-Relationship Diagram (ERD) mapping all 9 relational engine layers (including `telegram_sessions` and `material_logs`).
    2. **Strict DDL Deployment:** Agreed to ban manual GUI database modifications. All table initializations must strictly execute via `src/models/schema.sql` to maintain source control integrity.
    3. **Live Read Strategy:** Selected the `/materials` (dynamic catalog read) command for the upcoming instructor live evaluation to demonstrate real-time relational row binding.
* **Action Items:**
    * **LENG SOVATHANAK** to write and commit the definitive production-grade `schema.sql` script into the `src/models/` directory path.
    * **HAM PITOU** to embed the publication-grade Mermaid ERD layout and state routing charts into the official GitHub Architecture Wiki page.
    * **HOEUNG CHONGYEAN** to structure the Sprint 3 task columns on the Agile Project Board, ensuring all structural queries are linked to active issues.
    * **LORK CHHANON & CHAN NITEH** to generate sample mock records for the material catalog database to guarantee clean rendering inside the Telegram interface.

---

## Week 7: [23/May/2026] - Conversational Graphing & Runtime Integrity Audit
* **Attending:** HOEUNG CHONGYEAN, LENG SOVATHANAK, LORK CHHANON, CHAN NITEH, HAM PITOU
* **Status:** Sprint 2 Closure & Milestone 7 Checkoff
* **Decisions Made:**
    1. **INVEST Framework Adoption:** Finalized and approved 4 core user stories focusing on the interaction flow between Labber Workers and HR admins.
    2. **State Machine Verification:** Mapped out the explicit conversational graph layers to guide state transitions for multi-step workflows like field attendance check-ins and leave requests.
    3. **Graceful Rollback Guard:** Mandated that any bad or unexpected input from a conversational user must trigger an instantaneous state rollback or a helpful validation error instead of freezing or locking up the operational workflow session.
* **Action Items:**
    * **HAM PITOU** to compile the INVEST User Stories and upload the up-to-date conversation graph visuals directly to the repository GitHub Wiki.
    * **LENG SOVATHANAK** to implement active check validation rules in the input parser layer to secure state transitions against deadlocks and maintain database data field accuracy.
    * **HOEUNG CHONGYEAN** to link and map every current task board item directly back to individual code modification tickets and functional milestones.
    * **LORK CHHANON & CHAN NITEH** to run manual interactive verification test scripts on multiple user accounts simultaneously to ensure real-time performance and seamless operational updates.

---

## Week 6: [16/May/2026] - Sprint 1 Planning & First Functional Core Command
* **Attending:** HOEUNG CHONGYEAN, LENG SOVATHANAK, LORK CHHANON, CHAN NITEH, HAM PITOU
* **Status:** Sprint 1 Initialization & Core Setup
* **Decisions Made:**
    1. **Sprint 1 Backlog Activation:** Prioritized and approved the first 3 technical structural tasks to be moved directly into the "To-Do" pipeline column on the Project Board.
    2. **Initial Database Schema Draft:** Drafted the initial design specifications for the central structural User table to be stored directly inside the GitHub Organization Wiki repository.
    3. **First Functional Pull Request Strategy:** Approved the deployment strategy for merging our first core functional entry-point bot command directly into the main development branch.
* **Action Items:**
    * **HOEUNG CHONGYEAN** to curate and log at least 3 distinct technical task issues in the repository and clean up the Sprint 1 backlog queue.
    * **HAM PITOU** to draft and format the descriptive User state table variables on the centralized corporate Wiki page.
    * **LENG SOVATHANAK** to implement the baseline Telegram handler command architecture and create the project's first official functional Pull Request (PR).
    * **LORK CHHANON & CHAN NITEH** to audit the functional PR code execution blocks and log verification test logs to ensure successful branch merging.

---

## Week 5: [9/May/2026] - Project Realignment
* **Attending:** HOEUNG CHONGYEAN, LENG SOVATHANAK, LORK CHHANON, CHAN NITEH, HAM PITOU
* **Status:** Phase 2 Audit
* **Decisions Made:**
    1. Selected the HR-List mockup.
    2. Reset the repository to remove leaked API keys.
    3. Finalized Node.js as the backend language.
* **Action Items:**
    * HAM PITOU to finish the Wiki setup.
    * HOEUNG CHONGYEAN to link the first 3 Issues to the Project Board.

---