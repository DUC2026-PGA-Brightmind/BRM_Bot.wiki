# Project Charter 

## 1. Problem Statement
Small-to-medium enterprises (SMEs) managing field-based personnel, such as frontline laborers (Labber Workers) and mobile foremen, suffer from severe operational overhead due to fragmented, manual, paper-based administrative workflows. Frontline personnel often do not have access to steady desktop computers or dedicated high-bandwidth applications, causing extreme friction when tracking on-site check-ins, monitoring shifting material stock updates, and submitting immediate leave requests. 

Furthermore, human resource personnel must manually reconcile these scattered data logs, increasing human-error risks during monthly multi-departmental payroll processing and line-item deduction audits. Deploying a localized website or complex mobile app introduces friction due to high download sizes, login barriers, and data costs. A Telegram Bot completely eliminates this friction by leveraging an interface workers are already using daily, offering an instant, lightweight, zero-footprint entry point for real-time reporting.

## 2. Project Objectives (SMART)
* **Specific:** The bot will serve as an automated mobile gateway for Labber Workers to log GPS-verified daily attendance, track shifting field material levels, and request leaves, while syncing instantly to a dashboard for manager approvals and HR payroll calculating tools.
* **Measurable:** The system will successfully handle at least 20 concurrent bot connection sessions without crashes, calculate multi-departmental net salaries automatically without manual database overrides, and output clean, audit-ready PDF sheets on demand.
* **Achievable:** Utilizing Node.js with an optimized, decoupled database architecture (MySQL for persistence, Redis for session workflows) allows the development team to launch core functionalities comfortably within the 7 remaining development weeks.
* **Relevant:** The platform addresses the exact operational bottlenecks raised by managers, HR personnel, and field workers regarding transparency in payroll calculations, material inventory gaps, and leave response backlogs.
* **Time-bound:** Complete structural code deployment, milestone validation checks, and live instructor checkpoint reviews must be successfully concluded by Week 12.

## 3. Scope Boundaries
### In-Scope (Features we WILL build)
* **SEC-01: Automated Field Registration & Verification:** A conversational state machine onboarding workflow protecting system barriers via user token parsing and regex validation.
* **SEC-02: Self-Service Mobile Attendance & Tracking:** Direct bot actions for real-time, GPS-logged location pinning during on-site check-in and check-out events.
* **SEC-03: On-the-Go Leave Request Management:** Interactive submission prompts for workers to request leave across distinct classes (sick, casual, unpaid) matched to an instant review portal for field managers.
* **SEC-04: Transparent Payroll & Deduction Reporting:** Secure commands allowing employees to review a breakdown view of monthly salaries, including distinct calculation deduction reasons.
* **SEC-05: Real-time Material Tracking Sync:** Quick-reply buttons allowing field handlers to log raw materials (received, processed, waste) and match active tracking metrics instantly.
* **SEC-06: HR Master Panel & PDF Export Engine:** A web administration dashboard for cross-referencing records, processing monthly cycles, and downloading printable, audit-ready PDF report files.

### Out-of-Scope (Features we will NOT build)
* **NON-01: Full-Scale Inventory ERP Systems:** No comprehensive automated supply-chain lifecycle, shipping manifests, or vendor invoicing integrations.
* **NON-02: Advanced Biometric & Face Recognition:** Reliance remains strictly on Telegram's verified session hooks and user-shared location strings rather than native video or biometric mapping.
* **NON-03: Multi-Language Conversational NLP Engine:** Interactions will remain strictly deterministic via standard Telegram custom menus, keyboard shortcuts, and predefined text scripts rather than AI-driven free-text processing.

## 4. Technical Constraints
* **Budget:** Free or open-source tiers matching localized development stacks (Zero initial infrastructure financial overhead, under $5,000 threshold).
* **Platform:** Telegram Bot API architecture executing webhooks over secure HTTPS channels.
* **Database:** Structured MySQL database tier ensuring strict relational referential integrity, backed by Redis for fast caching and ephemeral session state tracking.