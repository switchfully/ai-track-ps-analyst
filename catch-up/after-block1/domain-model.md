# Domain model

Catch-up version after Block 1. This one belongs in the Diagrams section of your shared
document. You don't need it in the Codespace.

```mermaid
classDiagram
    class Customer {
        salesforceId
        type
    }
    class Complaint {
        reference
        receivedAt
        channel
        status
        resolution
    }
    class ComplaintCategory {
        name
    }
    class ComplaintsHandler {
        name
    }
    class TeamLeader {
        name
    }
    class ExtensionRequest {
        reason
        requestedAt
        decision
    }
    class Escalation {
        type
        escalatedAt
    }
    class Communication {
        type
        sentAt
    }
    Customer "1" --> "0..*" Complaint : submits
    Complaint "0..*" --> "1" ComplaintCategory : has
    ComplaintsHandler "1" --> "0..*" Complaint : handles
    TeamLeader "1" --> "1..*" ComplaintsHandler : oversees
    Complaint "1" --> "0..*" ExtensionRequest : has
    TeamLeader "1" --> "0..*" ExtensionRequest : decides
    Complaint "1" --> "0..*" Escalation : has
    Complaint "1" --> "0..*" Communication : has
```

Regulatory complaint is a value of ComplaintCategory here, not its own class. Escalation has a
type: team leader escalation or regulatory escalation.
