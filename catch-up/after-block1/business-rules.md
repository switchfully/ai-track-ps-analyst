# Business Rules: Meridian Complaint Management System

Catch-up version after Block 1. One rule per entry: the rule, the source and who said it, and
any conflict. Conflicts are flagged here, not resolved.

---

| ID | Rule | Source | Conflict |
|---|---|---|---|
| BR-01 | Every complaint is acknowledged within 2 working days | Marc: "send the customer an acknowledgement within two working days"; Priya: "We must acknowledge within two working days" | None |
| BR-02 | Complaints have an internal resolution target of 5 working days | Sarah: "the 5-working-day resolution target" | Marc says five days is not realistic when another department is involved |
| BR-03 | Reasonable efforts must be made to resolve a complaint within 8 weeks | Priya: "reasonable efforts to resolve within eight weeks" | Not a conflict with BR-02, a separate obligation |
| BR-04 | A complaint not resolved within 8 weeks gets a letter explaining why and what the customer's options are, including the ombudsman | Priya | None |
| BR-05 | A handler can ask for an extension with a reason, and the team leader approves it | Marc | None, but the details are open (OQ-3) |
| BR-06 | A missed 5-day target goes to the team leader | Sarah: "escalation to the team leader if they miss it" | Does it still escalate when an extension was approved? Not in the brief |
| BR-07 | A complaint that mentions the ombudsman or a regulator is a regulatory complaint and goes to compliance within 2 working days | Priya: "must be escalated to my team within two working days. Not five." | None |
| BR-08 | Complaints close automatically when the customer doesn't respond within 7 days | Sarah | **Conflict** with BR-09. See OQ-1 |
| BR-09 | Complaints are never closed automatically. Two reminders, a letter announcing closure in 14 days, then a manual sign-off | Marc; Priya agrees: "Auto-closing is not acceptable" | **Conflict** with BR-08. See OQ-1 |
| BR-10 | Every complaint record is kept for 5 years: every communication, every internal note, every status change | Priya | None |
| BR-11 | Customer data is looked up in Salesforce, not stored a second time | Tom | None |
| BR-12 | Customer-facing features must not depend on the current portal | Tom: "Don't build customer-facing functionality on the current portal" | None |

Timeframes in the brief: 2 working days (acknowledgement), 5 working days (internal target),
8 weeks (regulation), 2 working days (regulatory escalation), 7 days (Sarah's auto-close),
14 days (Marc's closure letter), 5 years (retention), about 14 months (new portal).
