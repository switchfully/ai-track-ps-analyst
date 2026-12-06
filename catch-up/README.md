# Catch-up files: Functional Analyst day

**Coach only.** Hand these out when a team didn't get far enough in a block to carry on in the
next one. They're not the perfect answer. They're a realistic result of a team that did the
block reasonably well, so the next block still has work to do.

The exercises tell participants to ask you for them: Block 2 for the files after Block 1,
Block 3 for the context pack after Block 2.

## After Block 1: `after-block1/`

| File | Goes where |
|---|---|
| `backlog.md`, `glossary.md`, `decisions.md`, `open-questions.md`, `business-rules.md` | The Codespace, same names. The first agent task of Block 2 moves them in |
| `copilot-instructions.md` | `.github/copilot-instructions.md` in the Codespace |
| `domain-model.md` | The Diagrams section of their shared document. Not needed in the Codespace |

A team that only misses one part (the glossary, say) takes just that file. Their own work goes
first.

**What's left in on purpose, so Block 2 still has work:**

* For pair AC: there are no stories for regulatory complaints, extensions or the missed-deadline
  flow. They're listed under "Gaps" at the bottom of the backlog, like most teams do.
* For pair BD, one example of each restructuring problem:
  * US-05 doesn't follow "As a ... I want ... so that ..."
  * US-13 has no source quote, it's inferred
  * US-07 says "complaints agent", the glossary says "complaints handler"
  * US-08 says "closed promptly", which a tester can't verify
* US-06 escalates at 5 working days and ignores extensions. The flawed AC-014 has the same
  problem, so pair AC can see the link.

## After Block 2: `after-block2/`

* `context-pack.md`: the merged backlog (19 stories, both pairs' work), the corrected criteria
  and the open questions. No prompt log: the team uses its own, or leaves it out.
* `diagrams/`: the main flow and the extension flow. Only needed for the showcase, or if pair
  BD didn't get to step 3.

**What's left in on purpose, so Block 3 still finds something.** The backlog only knows the
brief, not the regulation. These come up in the audit (pair AD) and the review (pair BC):

| Clause | What the backlog is missing |
|---|---|
| §1.2 | What the acknowledgement must contain: reference number, next steps, handler's name or role |
| §3.1 | A customer who only *says* they'll escalate externally is also a regulatory complaint. US-15 only covers mentioning the ombudsman or a regulator |
| §3.3 | Compliance owns a regulatory complaint once it's escalated. US-16 escalates it, but doesn't hand over ownership |
| §5.1 | 5 years counts from the date of closure. US-14 just says 5 years |
| §5.2 | Every status change with the identity of who made it, and extension reasons, are part of the record. US-14 doesn't list them |
| §5.3 | No archiving that makes a record inaccessible either, not only no deletion |
| §6.2 | Business customers must not be excluded without a documented decision from Compliance and Commercial. The backlog flags them, but nobody owns that decision yet |
| §7.2 | No answer from the team leader is not an approval, the request escalates further. Only an open question (OQ-3) and a dead end in the extension flow |

Pair BC should also find US-13 (inferred, no source) and check that US-11 and US-12 stay
small. They do.
