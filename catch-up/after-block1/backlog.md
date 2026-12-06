# User Story Backlog: Meridian Complaint Management System

Catch-up version after Block 1. Every story has a source and says whether it's stated in the
brief or inferred. Gaps that aren't stories yet are listed at the bottom.

---

## Epic 1: Intake and acknowledgement

### US-01: Submit a complaint
As a customer, I want to submit a complaint by phone, email or the web, so that Meridian
handles it no matter how I reach them.

- Source: Sarah, Document 1: "A customer submits a complaint (phone, email, web), it gets logged"
- Stated

```
Given a customer contacts Meridian by phone, email or the web with a complaint
When the complaint is registered
Then the system logs it with the date and time of receipt and the channel it came in on
And it gets one of these categories: billing, supply interruption, contract dispute,
    general service
```

### US-02: Find the customer in Salesforce
As a complaints handler, I want the system to look up the customer in Salesforce, so that we
don't keep a second customer database.

- Source: IT constraints, Tom: "The CMS must look customers up there, not keep a second customer database."
- Stated

```
Given a complaint is being registered
When the handler enters the customer's details
Then the system finds the customer in Salesforce
And no customer data is stored in the CMS outside the complaint itself
```

### US-03: Acknowledge within 2 working days
As a customer, I want an acknowledgement of my complaint within 2 working days, so that I
know it was received.

- Source: Marc, Document 2: "The two-working-day acknowledgement is a regulatory requirement, not just our policy."
- Stated

```
Given a complaint was received on a working day
When 2 working days have passed and no acknowledgement has been sent
Then the system flags the complaint to the handler and the team leader
```

---

## Epic 2: Handling and resolution

### US-04: Reassign a complaint
As a team leader, I want to reassign a complaint to another handler, so that the work is
spread over the team.

- Source: Sarah, Document 1: "Team leaders oversee the handlers and can reassign complaints between them."
- Stated

```
Given a complaint is assigned to handler A
When the team leader reassigns it to handler B
Then handler B sees it in their queue and handler A no longer does
And the reassignment is recorded with the date, time and the team leader's name
```

### US-05: Reminders before the deadline
The system sends reminders to handlers when a complaint gets close to the 5-working-day
target.

- Source: Sarah, Document 1: "reminders to handlers when they approach the deadline"
- Stated

```
Given a complaint has been open for 4 working days and is not resolved
When the next working day starts
Then the assigned handler gets a reminder
```

### US-06: Missed 5-day target goes to the team leader
As a team leader, I want to know when a complaint misses the 5-working-day target, so that I
can step in.

- Source: Sarah, Document 1: "escalation to the team leader if they miss it"
- Stated

```
Given a complaint has been open for 5 working days
When it is still not resolved
Then the team leader is notified
```

### US-07: Ask another department
As a complaints agent, I want to send an internal request to billing or network, so that I
get the information I need to resolve the complaint.

- Source: Marc, Document 2: "If we need another department, billing or network, we send them an internal request and wait."
- Stated

```
Given a complaint needs input from billing or network
When the agent sends an internal request
Then the request is linked to the complaint and the complaint shows it is waiting
```

### US-08: Resolve and close
As a complaints handler, I want to record the resolution and close the complaint, so that the
customer knows the outcome.

- Source: Marc, Document 2: "Then we write up the resolution and close it."
- Stated

```
Given a complaint has been investigated
When the handler records the resolution
Then the complaint is closed promptly and the customer is informed
```

### US-09: Letter after 8 weeks
As a customer, I want a letter if my complaint isn't resolved within 8 weeks, so that I know
why and what my options are.

- Source: Priya, Document 3: "If we can't, we must write to the customer explaining why and what their options are, including going to the ombudsman."
- Stated

```
Given a complaint was received 8 weeks ago
When it is still not resolved
Then the system prompts the handler to send the customer a letter
And the letter explains why it isn't resolved and what the customer's options are,
    including the energy ombudsman
```

---

## Epic 3: Customer visibility and reporting

### US-10: See where my complaint is
As a customer, I want to see the status of my complaint, so that I don't have to call to ask.

- Source: Sarah, Document 1: "customers should be able to see where their complaint is"
- Stated

```
Given a customer has an open complaint
When they look it up
Then they see its current status and the date of the last change
```

Note: IT says the customer portal is replaced in about 14 months. This can't be built on the
current portal.

### US-11: Dashboards for management
As a manager, I want a dashboard of complaint handling, so that I can follow up on the team.

- Source: Sarah, Document 1: "management wants dashboards"
- Stated. Which figures go on it is an open question (OQ-5)

### US-12: Satisfaction survey
As a customer, I want a short survey after my complaint is resolved, so that I can say whether
it was resolved.

- Source: Sarah, Document 1: "did we resolve your complaint, yes or no, any comments"
- Stated. The content of the survey is out of scope for today

### US-13: Complaint history
As a complaints handler, I want to see all earlier complaints of a customer, so that I have
the full picture.

- Inferred

---

## Epic 4: Records

### US-14: Keep complaint records
As a compliance officer, I want every complaint record to be kept, so that we can prove how
a complaint was handled.

- Source: Priya, Document 3: "Every complaint record must be kept for five years: every communication, every internal note, every status change."
- Stated

```
Given a complaint record exists
When someone tries to delete it within 5 years
Then the system refuses
```

---

## Gaps: not stories yet

- **Regulatory complaints.** Marc and Priya both say these are handled differently and go to
  compliance within 2 working days. No story yet.
- **Extensions.** Marc says about thirty percent of cases need more time, approved by the team
  leader with a reason. No story yet.
- **Customer non-response.** Sarah wants auto-close after 7 days, Marc and Priya reject it.
  See OQ-1, no story until that's settled.
- **Business customers.** See OQ-2.
