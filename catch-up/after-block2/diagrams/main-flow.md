# Main flow: from submission to closure

Catch-up version after Block 2. Stories: US-01, US-03, US-06, US-08, US-09, US-15, US-16, US-19.

```mermaid
flowchart TD
    A[Customer submits complaint<br>phone, email or web] --> B[Complaint logged<br>customer looked up in Salesforce]
    B --> C{Acknowledged within<br>2 working days?}
    C -- No --> C1[Flag to handler<br>and team leader]
    C1 --> D
    C -- Yes --> D{Mentions ombudsman<br>or regulator?}
    D -- Yes --> R[Regulatory complaint]
    R --> R1[Regulatory escalation to<br>compliance within 2 working days]
    D -- No --> E[Handler investigates]
    E --> F{Needs info<br>from customer?}
    F -- Yes --> G{Customer responds?}
    G -- Yes --> E
    G -- No --> H[First reminder]
    H --> H2{Customer responds?}
    H2 -- Yes --> E
    H2 -- No --> I[Second reminder]
    I --> I2{Customer responds?}
    I2 -- Yes --> E
    I2 -- No --> J[Letter: complaint closes<br>in 14 days unless customer responds]
    J --> J2{Response within 14 days?}
    J2 -- Yes --> E
    J2 -- No --> K[Handler or team leader<br>reviews and signs off manually]
    K --> Z[Complaint closed]
    F -- No --> L{Resolved within<br>5 working days?}
    L -- No, no extension --> M[Team leader escalation]
    M --> N
    L -- No, extension approved --> N
    L -- Yes --> P[Handler records resolution]
    N{Resolved within 8 weeks?}
    N -- Yes --> P
    N -- No --> O[Letter to customer: why,<br>and options incl. ombudsman]
    O --> P
    P --> Z
```

A complaint is never closed by the system itself. Every path to "Complaint closed" goes
through a person.
