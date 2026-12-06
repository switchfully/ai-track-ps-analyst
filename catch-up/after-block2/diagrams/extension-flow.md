# Extension flow: a handler needs more time

Catch-up version after Block 2. Stories: US-17, US-18, US-06.

```mermaid
flowchart TD
    A[Handler needs more time<br>than 5 working days] --> B[Handler asks for an extension<br>with a reason]
    B --> C{Team leader decides}
    C -- Approves --> D[Extra time on the 5-day target<br>approval and reason saved]
    C -- Rejects --> E[5-day target stays]
    C -- No answer --> F[Open question: see OQ-3]
    E --> G{Resolved within<br>5 working days?}
    G -- No --> H[Team leader escalation]
    G -- Yes --> I[Resolved]
    D --> I
```
