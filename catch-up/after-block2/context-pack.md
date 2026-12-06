# Context pack: Meridian Complaint Management System

Catch-up version after Block 2: the merged backlog of both pairs, and the open questions.
19 stories in the backlog.

---

## Backlog

### Epic 1: Intake and acknowledgement

**US-01: Submit a complaint**
As a customer, I want to submit a complaint by phone, email or the web, so that Meridian
handles it no matter how I reach them.
- Source: Sarah, Document 1: "A customer submits a complaint (phone, email, web), it gets logged". Stated
- Diagram: diagrams/main-flow.md

```
Given a customer contacts Meridian by phone, email or the web with a complaint
When the complaint is registered
Then the system logs it with the date and time of receipt and the channel it came in on
And it gets one of these categories: billing, supply interruption, contract dispute,
    general service, regulatory
```

**US-02: Find the customer in Salesforce**
As a complaints handler, I want the system to look up the customer in Salesforce, so that we
don't keep a second customer database.
- Source: Tom, IT constraints: "The CMS must look customers up there, not keep a second customer database." Stated

```
Given a complaint is being registered
When the handler enters the customer's details
Then the system finds the customer in Salesforce
And no customer data is stored in the CMS outside the complaint itself
```

**US-03: Acknowledge within 2 working days**
As a customer, I want an acknowledgement of my complaint within 2 working days, so that I
know it was received.
- Source: Marc, Document 2: "The two-working-day acknowledgement is a regulatory requirement, not just our policy." Stated
- Diagram: diagrams/main-flow.md

```
Given a complaint was received on a working day
When 2 working days have passed and no acknowledgement has been sent
Then the system flags the complaint to the complaints handler and the team leader
```

### Epic 2: Handling and resolution

**US-04: Reassign a complaint**
As a team leader, I want to reassign a complaint to another complaints handler, so that the
work is spread over the team.
- Source: Sarah, Document 1: "Team leaders oversee the handlers and can reassign complaints between them." Stated

```
Given a complaint is assigned to complaints handler A
When the team leader reassigns it to complaints handler B
Then handler B sees it in their queue and handler A no longer does
And the reassignment is recorded with the date, time and the team leader's name
```

**US-05: Reminder before the 5-day target**
As a complaints handler, I want a reminder when a complaint gets close to the 5-working-day
target, so that I can act before I miss it.
- Source: Sarah, Document 1: "reminders to handlers when they approach the deadline". Stated

```
Given a complaint has been open for 4 working days, is not resolved and has no approved extension
When the next working day starts
Then the assigned complaints handler gets a reminder
```

**US-06: Missed 5-day target without an extension**
As a team leader, I want a team leader escalation when a complaint misses the 5-working-day
target without an approved extension, so that I can step in.
- Source: Sarah, Document 1: "escalation to the team leader if they miss it". Stated
- Diagram: diagrams/main-flow.md

```
Given a complaint has been open for 5 working days
And it is not resolved
And it has no approved extension
When the 5th working day ends
Then the team leader gets a team leader escalation for this complaint
And the customer gets no letter: a missed 5-day target is an internal service miss
```

**US-07: Ask another department**
As a complaints handler, I want to send an internal request to billing or network, so that I
get the information I need to resolve the complaint.
- Source: Marc, Document 2: "If we need another department, billing or network, we send them an internal request and wait." Stated

```
Given a complaint needs input from billing or network
When the complaints handler sends an internal request
Then the request is linked to the complaint and the complaint status shows it is waiting
```

**US-08: Resolve and close**
As a complaints handler, I want to record the resolution and close the complaint, so that the
customer knows the outcome.
- Source: Marc, Document 2: "Then we write up the resolution and close it." Stated
- Diagram: diagrams/main-flow.md

```
Given a complaint has been investigated
When the complaints handler records the resolution and closes the complaint
Then the status changes to "closed" with the date and time
And the customer receives the resolution
```

**US-09: Letter after 8 weeks**
As a customer, I want a letter if my complaint isn't resolved within 8 weeks, so that I know
why and what my options are.
- Source: Priya, Document 3: "If we can't, we must write to the customer explaining why and what their options are, including going to the ombudsman." Stated
- Diagram: diagrams/main-flow.md

```
Given a complaint was received 8 weeks ago
When it is still not resolved
Then the system prompts the complaints handler to send the customer a letter
And the letter explains why it isn't resolved and what the customer's options are,
    including the energy ombudsman
```

### Epic 3: Extensions

**US-17: Ask for an extension**
As a complaints handler, I want to ask the team leader for more time with a reason, so that
complaints that need another department don't count as a missed target.
- Source: Marc, Document 2: "We ask the team leader for an extension, with a reason, and they approve it." Stated
- Diagram: diagrams/extension-flow.md

```
Given a complaint is open and not yet past the 5-working-day target
When the complaints handler asks for an extension
Then the request can only be sent with a reason
And the team leader of that handler gets the request
```

**US-18: Decide on an extension**
As a team leader, I want to approve or reject an extension request, so that extra time is
always a decision someone made.
- Source: Marc, Document 2: "We ask the team leader for an extension, with a reason, and they approve it." Stated
- Diagram: diagrams/extension-flow.md

```
Given a complaints handler sent an extension request with a reason
When the team leader approves it
Then the complaint gets the extra time and no team leader escalation at 5 working days
And the approval and the reason are saved with the complaint

Given a complaints handler sent an extension request with a reason
When the team leader rejects it
Then the 5-working-day target stays as it was
```

### Epic 4: Regulatory complaints

**US-15: Recognise a regulatory complaint**
As a complaints handler, I want a complaint that mentions the energy ombudsman or a regulator
to be marked as a regulatory complaint, so that it follows the regulatory rules.
- Source: Priya, Document 3: "If a customer mentions the energy ombudsman or a regulator, the complaint is a regulatory complaint". Stated
- Diagram: diagrams/main-flow.md

```
Given a complaint is open
When the complaints handler records that the customer mentions the energy ombudsman
    or a regulator
Then the category changes to "regulatory"
And the date and time of that change are saved
```

**US-16: Regulatory escalation within 2 working days**
As a compliance officer, I want every regulatory complaint on my team's list within 2 working
days, so that we meet the regulation.
- Source: Priya, Document 3: "must be escalated to my team within two working days. Not five." Stated
- Diagram: diagrams/main-flow.md

```
Given a complaint became a regulatory complaint on working day D
When it has not reached the compliance team by the end of working day D+2
Then the system flags it to the compliance team and the team leader
And the regulatory escalation is recorded with date and time
```

### Epic 5: Customer non-response

**US-19: Customer doesn't respond to a request for information**
As a complaints handler, I want a fixed procedure when a customer doesn't respond, so that no
complaint is ever closed without a person deciding it.
- Source: Marc, Document 2: "we send a reminder, then a second reminder, then a letter saying we will close in 14 days unless we hear from them. Only then can we close, and even then it is a manual sign-off." Priya agrees: "Auto-closing is not acceptable from a compliance standpoint." Stated
- Diagram: diagrams/main-flow.md
- See OQ-1: Sarah still has to confirm

```
Given the customer did not respond to a request for information
When the complaints handler follows up
Then the customer gets a first reminder, then a second reminder,
    then a letter saying the complaint will be closed in 14 days unless they respond
And after those 14 days the complaint is only closed when a complaints handler or
    team leader signs off on it manually
And the system never closes a complaint by itself
```

### Epic 6: Customer visibility and reporting

**US-10: See where my complaint is**
As a customer, I want to see the status of my complaint, so that I don't have to call to ask.
- Source: Sarah, Document 1: "customers should be able to see where their complaint is". Stated
- Constraint: not on the current portal, it's replaced in about 14 months (Tom)

```
Given a customer has an open complaint
When they look it up
Then they see its current status and the date of the last change
```

**US-11: Dashboards for management**
As a manager, I want a dashboard of complaint handling, so that I can follow up on the team.
- Source: Sarah, Document 1: "management wants dashboards". Stated
- Which figures go on it: OQ-5

**US-12: Satisfaction survey**
As a customer, I want a short survey after my complaint is resolved, so that I can say whether
it was resolved.
- Source: Sarah, Document 1: "did we resolve your complaint, yes or no, any comments". Stated
- The content of the survey is out of scope for today

**US-13: Complaint history**
As a complaints handler, I want to see all earlier complaints of a customer, so that I have
the full picture.
- Source: none found in the brief. INFERRED, flagged: remove unless the client confirms it

### Epic 7: Records

**US-14: Keep complaint records for 5 years**
As a compliance officer, I want every complaint record kept for 5 years, so that we can prove
how a complaint was handled.
- Source: Priya, Document 3: "Every complaint record must be kept for five years: every communication, every internal note, every status change." Stated

```
Given a complaint record exists
When someone tries to delete a communication, an internal note or a status change
    within 5 years
Then the system refuses
```

### Corrected criteria

These three came from a previous session, each with an error. Corrected against the brief.

**AC-014: Resolution timeframe.** The old version flagged a complaint as overdue at 5 working
days and escalated it automatically. It mixed up the internal target and the regulation, and
ignored extensions. Corrected:

```
Given a complaint has been open for more than 5 working days
And it has no approved extension
When a complaints handler views the complaint
Then the system shows it missed the internal 5-day target
And the team leader gets a team leader escalation (see US-06)
And no letter goes to the customer: that only happens at 8 weeks (see US-09)
```
- Source: Priya, Document 3: "The five-day target is internal. The regulation is different." Marc, Document 2, on extensions.

**AC-027: Customer non-response.** The old version closed the complaint automatically after 7
days. Marc and Priya both reject that. Replaced by US-19.
- Source: Marc, Document 2: "We cannot auto-close complaints. Full stop."

**AC-041: Business customer complaints.** The old version sent business customers through the
standard residential workflow. Nobody decided that. Corrected:

```
Given a business customer submits a complaint
When the complaint is registered
Then it is marked as a business customer complaint
And it is not silently handled as a residential complaint
```
- Source: Priya, Document 3: "Business customers above a certain contract value have their own escalation path." The path itself is open: OQ-2.

---

## Open questions

**OQ-1: What happens when a customer doesn't respond?** Sarah wants auto-close after 7 days.
Marc and Priya reject it, and US-19 follows them. Sarah has to confirm she accepts that.
Who: Sarah, together with Priya.

**OQ-2: Business customers.** Sarah: "probably out of scope for now". Priya: "it is not out
of scope". The contract value threshold and the account manager process are unknown.
Who: the commercial team, Sarah and Priya.

**OQ-3: Extensions.** How long can an extension be, can there be more than one, and what
happens when the team leader doesn't answer the request? Who: Marc and Sarah.

**OQ-4: Satisfaction survey.** Who gets it, and when? Who: Sarah.

**OQ-5: Dashboards.** Which figures, for which decisions? Who: Sarah.

**OQ-6: Status for customers.** Where do customers see their status until the new portal is
there? Who: Tom and Sarah.

---

## Prompt log

Use your own team's prompt log here. You don't have one? Leave this part out, and use the
example prompts when you're stuck.
