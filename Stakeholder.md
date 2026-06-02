# Stakeholder Analysis

| Stakeholder | Power (H/L) | Interest (H/L) | Role/Engagement |
| :--- | :--- | :--- | :--- |
| **HR Administrator** | High | High | Primary Administrator – Dictates data management requirements, audits payroll logic accuracy, and relies on clean data exports. |
| **Manager (Foreman)** | High | High | Operational Supervisor – Approves/rejects field leave requests, monitors real-time attendance, and broadcasts team announcements. |
| **Labber Worker (End User)** | Low | High | Frontline Personnel – Uses the Telegram Bot daily for on-site check-ins, leave submissions, and viewing transparent payroll records. |
| **Course Instructor** | High | Low | Academic Auditor – Evaluates technical quality, structural implementation, repository DDL script verifications, and agile Git workflows. |
| **Telegram API Platform** | High | Low | External Dependency – Technical infrastructure provider defining the webhook architecture, payload limits, and command processing. |

## Management Strategy

* **HR Administrator & Managers:** 
  * Engage via weekly development sprint demonstrations. 
  * Ensure the web management panel matches their rigorous focus on automated calculation accuracy and data validation safeguards to avoid manual calculation risks.
* **Labber Worker (End User):** 
  * Prioritize ultra-simplified UI/UX experiences through native Telegram custom menus and quick-reply keyboard buttons. 
  * Focus on high performance, low data footprints, and immediate automated feedback cycles to accommodate fast-paced, hands-busy field environments.
* **Course Instructor:** 
  * Maintain continuous, high-discipline transparency by actively managing task tracking across Sprint columns on the GitHub Project Board.
  * Ensure all active structural commits, schema adjustments, and functional features link directly back to verified developer assignments.
* **Telegram API Platform:** 
  * Mitigate external platform risk by implementing strict rate-limiting handlers within the API Gateway.
  * Build a decoupled database caching layers to safeguard backend processes from unexpected payload structures or connection timeouts.