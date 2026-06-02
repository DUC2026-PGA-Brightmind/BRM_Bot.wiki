# Software Requirements Specification (SRS)
**Project Name:** HR-List  
**Date:** May 23, 2026  
**Document Version:** v1.0  

---

## 1. Target User Personas
This section defines the core user groups identified during the discovery phase.

### 1.1 Persona: Manager
* **Description:** Users responsible for oversight, administrative approvals, and operational management of personnel, departments, and payroll.
* **Key Attributes:** Operational-focused, compliance-driven, mobile/desktop user, high-frequency communicator.
* **Interview Cohort:**
  * **Manager:** *"Yes, regarding the requirements, we have several points. The first point is employee management, meaning that we manage all employees and can search for each individual employee's name. Second is leave management, meaning that when workers need time off, they must request leave through their respective apps. Once requested, it will be loaded to the foreman to approve or reject that leave request. Third is the payroll list, meaning that the foreman will release the payroll to the employees based on their respective departments. Fourth is employee attendance, where the foreman is responsible for managing each employee's attendance to see which days they worked and which days they took off. Fifth is data analytics and reporting, meaning that at the end of the month or the end of the year, we will generate data for the HR department, among others. Sixth is that we can send notifications to all workers, meaning that when we make an announcement once, it will notify all workers through their respective logged-in applications."*

### 1.2 Persona: Labber Worker
* **Description:** Frontline, hands-on workers who handle physical tasks, stock management, and raw material handling. They require ultra-simplified user interfaces because they operate in fast-paced or rugged physical environments.
* **Key Attributes:** Hands-busy, mobile-dependent (Telegram Bot), task-oriented, real-time material counters.
* **Interview Cohort:**
  * **User A:** *"I want to add two features to the Bot. First, attendance, meaning we can track the check-in and check-out of the workers. And the second function is requesting leave, meaning that no matter where the workers are, if they want to request leave, they can do so directly through this Bot."*
  * **User B:** *"Yes! The feature I want in Bright Mind's Telegram Bot is the payroll list. I want to know how much my salary is for that month, and if there are any deductions, how much exactly has been deducted."*
  * **User C:** *"For the next features I want in the Telegram Bot, first is regarding information, where we can view reports on a weekly, monthly, or if possible, yearly basis with proper adjustments. Another feature relates to raw materials, where I can view roles, monitor staff phones, check payroll or other functions, and we can also update and track these raw materials."*

### 1.3 Persona: HR
* **Description:** Back-office administrators responsible for compliance, payroll calculation, data integrity, and generating physical or digital documentation for the company.
* **Key Attributes:** Detail-oriented, data-driven, desktop-first, highly focused on compliance and accuracy.
* **Interview Cohort:**
  * **HR:** *"The first HR feature I want is data management, which means managing leave, payroll, and other employee data. The payroll feature means HR can calculate the salary for each worker, showing how much they earned and how many days of leave they took in that month. The third function is data export, meaning HR can export leave data, payroll data, and other employee information as a PDF or print it out."*

---

## 2. User Interview Insights & Pain Points
*Derived from raw interview data collected on May 23, 2026.*

### 2.1 Manager Insights
* **Operational Overhead:** Managing multiple disconnected operational tasks (attendance, leave approvals, payroll distribution, and announcements) without a centralized system.
* **Communication Silos:** Lack of a unified broadcast tool to push immediate, company-wide updates to all personnel simultaneously.

### 2.2 Labber Worker Insights
* **Friction in Administrative Tasks (User A):** Inability to log attendance or request time off remotely, requiring a solution that meets them where they are geographically.
* **Lack of Financial Transparency (User B):** Misunderstandings or anxiety regarding pay calculations and ambiguous line-item deductions.
* **Information Isolation & Field Silos (User C):** No self-service access to individual performance/work history over time, and difficulty coordinating physical stock data directly from the field.

### 2.3 HR Insights
* **Manual Calculation Risk:** Manually cross-referencing active workdays and fluctuating monthly leave days introduces severe human error into payroll processing.
* **Audit & Physical Compliance:** The critical need for reliable documentation back-ups, requiring clean digital exports (PDFs) for printing, archiving, and financial compliance audits.

---