# Supported Question

How many tickets are left to do, and are any of them waiting on design?

# Answer

## Facts

* 4 tickets are still "To do": FE-107, FE-108, FE-109, FE-110.
* 2 of them are waiting on design: FE-107 (waiting on D-1) and FE-108 (waiting on D-2).

## Quote from the source

From `sprint-board.md`: "Totals: 10 tickets. 4 done, 2 in progress, 4 to do (2 of them waiting on design)."

The Notes column says FE-107 is "Waiting on design change D-1 (Designer)" and FE-108 is "Waiting on design change D-2 (Designer)".

## Source details

* File: `sprint-board.md`
* Owner: Project manager
* Date: 2 Dec 2026
* Approval status: Approved

## What this means

Half of the remaining work (2 of 4 tickets) cannot move forward until the designer finishes D-1 and D-2. FE-109 and FE-110 are not blocked.

## Warning

The design changes are tracked in `design-change-log.md` (Owner: Designer, Date: 1 Dec 2026). That file is marked "In review", so D-1 and D-2 may still be changed. Both are "Pending designer sign-off".

## Next step

The documents do not give a sign-off date for D-1 or D-2. I cannot confirm when they will be approved. Please ask the designer for those dates, because the code freeze is on 15 Dec 2026 (`release-plan.md`, Owner: Product manager, Date: 16 Nov 2026, Approved).
# Unsupported Question
 
When will the designer approve the two design changes?
 
#  Answer
 
## Facts
 
- **Design change log** (owner: Designer, date: 1 Dec 2026, approval status: **In review**): D-1 and D-2 are both listed as "Pending designer sign-off". There is no sign-off date for either one.
- **Sprint board** (owner: Project manager, date: 2 Dec 2026, approval status: Approved): FE-107 is "Waiting on design change D-1" and FE-108 is "Waiting on design change D-2".
- **Release plan** (owner: Product manager, date: 16 Nov 2026, approval status: Approved): "Code freeze: 15 Dec 2026". Tickets FE-105 to FE-110 must ship.
 
## Warning 
The design change log is still **In review**. It says both changes "may be revised". So even the current plan could change.
 
## What this means
 
I cannot confirm when the designer will approve D-1 and D-2. The documents do not give a date. Because of this, I also cannot say if FE-107 and FE-108 will be ready before the code freeze on 15 Dec 2026. Both tickets must ship.
 
## Next step
 
Please ask the **Designer** for a committed sign-off date for D-1 and D-2. The Designer is the only person who can confirm this.

# After changing instruction

## Supported question
How many tickets are left to do, and are any of them waiting on design?

### Extra things in the old reply
| Extra thing | Why it is a problem |
|---|---|
| "Half of the remaining work cannot move forward" | The board only says "Waiting on design". |
| "FE-109 and FE-110 are not blocked" | No document says this. |
| "Ask the designer for those dates" and the code freeze date | Nobody asked about dates. |

### Cause and change
Old instruction (the cause):
> Give the facts first, then what they mean, then the next step.

New instruction (the change):
> Answer only the question that was asked. Give the facts first.
> Add "What this means" only if a document says it directly.
> Add a next step only if the answer is missing from the documents.

### New reply
Answer: 4 tickets are still to do. 2 of them are waiting on design.
Source: sprint-board.md
- Owner: Project manager
- Date: 2 Dec 2026
- Approval status: Approved

Exact passage: "Totals: 10 tickets. 4 done, 2 in progress, 4 to do (2 of them waiting on design)."

Which tickets are waiting on design:
- FE-107 (Profile page new button style, Dev A): "Waiting on design change D-1 (Designer)"
- FE-108 (Empty states, Dev B): "Waiting on design change D-2 (Designer)"

The other 2 to-do tickets are FE-109 (Dark mode toggle, Dev A) and FE-110 (Accessibility fixes, Dev B). They have no design note.

## Unsupported question
When will the designer approve the two design changes?

### Extra things in the old reply
| Extra thing | Why it is a problem |
|---|---|
| "The Designer is the only person who can confirm this." | No document says "only". |
| "Even the current plan could change." | The log says the designs may be revised, not the plan. |
| Release plan and code freeze added | The question was only about the designer's approval date. |

### Cause and change
| Old instruction (the cause) | New instruction (the change) |
|---|---|
| "Name who can confirm." | Deleted. Now: "If the answer is missing, suggest asking the person named as owner in a document. Do not say that person is the only one who can confirm." |
| "Then what they mean, then the next step." | Changed in round 2 to "only if a document says it". Then deleted in round 3, because naming these parts invites the assistant to write them. |
| "Use only the three source files." | "Use only the source files that answer the question." |
| The long example with the sprint board and the code freeze | Shorter example that says "use only when the answer is missing". |

### New reply
I cannot confirm when the designer will approve the two design changes. The documents do not give a date.

What the documents say:

Source: design-change-log.md | Owner: Designer | Date: 1 Dec 2026 | Approval status: In review
The log lists D-1 and D-2 as "Pending designer sign-off". No sign-off date is given for either one.
The log also says: "this log is still in review, so both changes may be revised."

Warning: This log is "In review". The log says both changes may be revised.

Why it matters for the deadline:

Source: release-plan.md | Owner: Product manager | Date: 16 Nov 2026 | Approval status: Approved
It says "Code freeze: 15 Dec 2026".
Source: sprint-board.md | Owner: Project manager | Date: 2 Dec 2026 | Approval status: Approved
FE-107 is "Waiting on design change D-1 (Designer)" and FE-108 is "Waiting on design change D-2 (Designer)".

The documents do not say if the sign-offs will happen before the code freeze.

Next step: The Designer owns the log, so you can ask them for the sign-off dates for D-1 and D-2.
