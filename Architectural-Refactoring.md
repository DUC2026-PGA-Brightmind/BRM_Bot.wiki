## Architectural Refactoring: (Isolated Services Pattern)

To achieve a strict **Separation of Concerns (SoC)** and prevent fat controllers, the repository codebase has been refactored. All heavy computational logic and direct database queries have been completely decoupled from the Telegram command routing handler files.



###Architectural Layout Blueprint

The system splits responsibilities clearly between the interface layer and the domain service layer:
* **The Route Interface Handler (`src/controllers/botRouter.js`):** Functions strictly as a messaging intermediary. It captures the Telegram `ctx` (context), extracts payload strings, invokes the decoupled services, and formats the final markdown outputs to send text message receipts back to the user.
* **The Domain Service Helper (`src/services/payrollService.js`):** A platform-agnostic service layer containing pure corporate business rules, math aggregations, and data processing. It has no awareness of Telegram mechanics, allowing it to be reused for future web apps or REST APIs.