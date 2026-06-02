### Worker Registration State Diagram

```mermaid
stateDiagram-v2
  [*] --> START
  START --> WAIT_NAME : /start [token]
  WAIT_NAME --> WAIT_PHONE : Input Name (text)
  
  WAIT_PHONE --> VALIDATE_PHONE : Input Phone Number
  VALIDATE_PHONE --> IDLE : Phone Format Matches Regex
  VALIDATE_PHONE --> WAIT_PHONE : Phone Format Fails Regex / Prompt Error
  
  IDLE --> TIMEOUT : Session Inactive > 30 Mins
  TIMEOUT --> IDLE : Any Interaction / Wake Up