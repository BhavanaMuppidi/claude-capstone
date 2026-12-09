# Test Run

I tested two questions. I ran them with the first (old) instructions, changed the instructions, then ran them again in new chats with the final instructions.

- Supported question: How many tickets are left to do, and are any of them waiting on design?
- Unsupported question: When will the designer approve the two design changes?

---

## First run: Old instructions

**Product**
> Give the facts first, then what they mean, then the next step. Name the source file.

**Process**
> Use only the three source files. Quote the exact passage briefly. Give the file name, owner, date, and approval status.

**Performance**
> Never imagine or guess an answer. If it is not in the documents, tell the user you cannot confirm it. If documents disagree, show both and say so. Warn when a source is "In review". Name who can confirm.

### Reply: Supported question

Facts
- 4 tickets are still "To do": FE-107, FE-108, FE-109, FE-110.
- 2 of them are waiting on design: FE-107 (waiting on D-1) and FE-108 (waiting on D-2).

Quote from the source
From `sprint-board.md`: "Totals: 10 tickets. 4 done, 2 in progress, 4 to do (2 of them waiting on design)."

Source details: `sprint-board.md` | Owner: Project manager | Date: 2 Dec 2026 | Approval status: Approved

What this means
Half of the remaining work (2 of 4 tickets) cannot move forward until the designer finishes D-1 and D-2. FE-109 and FE-110 are not blocked.

Warning
`design-change-log.md` is marked "In review", so D-1 and D-2 may still be changed.

Next step
Please ask the designer for those dates, because the code freeze is on 15 Dec 2026 (`release-plan.md`).

### Reply: Unsupported question

Facts
- Design change log (Owner: Designer, Date: 1 Dec 2026, Approval status: In review): D-1 and D-2 are both "Pending designer sign-off". There is no date.
- Sprint board: FE-107 is "Waiting on design change D-1" and FE-108 is "Waiting on design change D-2".
- Release plan: "Code freeze: 15 Dec 2026".

Warning
The log is still In review. It says both changes "may be revised". So even the current plan could change.

What this means
I cannot confirm when the designer will approve D-1 and D-2.

Next step
Please ask the Designer for a committed sign-off date. The Designer is the only person who can confirm this.

### Problems in the old replies

| Problem | Why it is a problem |
|---|---|
| "Half of the remaining work cannot move forward" | The board only says "Waiting on design". |
| "FE-109 and FE-110 are not blocked" | No document says this. |
| Code freeze and "ask the designer for those dates" added | Nobody asked about dates or the freeze (supported question). |
| "The Designer is the only person who can confirm this." | No document says "only". |
| "Even the current plan could change." | The log says the designs may be revised, not the plan. |
| Release plan used | It only gives background. It does not say when the designer will approve. |

---

## What I changed (exact old and new sentences)

**1. Product**
- Old: `Give the facts first, then what they mean, then the next step. Name the source file.`
- New: `Answer only the question that was asked. Give the facts first. Name the source file.`
- Why: Naming "what this means" and "next step" made the assistant write them every time, even when no document said them.

**2. Process**
- Old: `Use only the three source files.`
- New: `Use only the source file that contains the answer. A file that only gives background (like a deadline or ticket status) does not answer the question, so do not use it.`
- Why: The old reply used the release plan, which only gives background.

**3. Process (added)**
- Old: (nothing)
- New: `Copy quotes exactly. Never shorten words inside quotation marks.`

**4. Performance**
- Old: `Name who can confirm.`
- New: `If the answer is missing, suggest asking the owner named in a document. Do not say the owner is the only one who can confirm.`
- Why: The old reply said the Designer is "the only person" who can confirm. No document says that.

**5. Performance (example)**
- Old: the long example about the sprint board and the code freeze.
- New: a short example that starts with "Example (only when the answer is missing):".
- Why: The long example taught the assistant to add the code freeze.

---

## Latest run: Final instructions

The final instructions are saved in `02-assistant-instructions.md`. I started a new chat for each question.

### Reply: Supported question

4 tickets are still to do. 2 of them are waiting on design.

Source: sprint-board.md

Owner: Project manager
Date: 2 Dec 2026
Approval status: Approved

Exact passage:

"Totals: 10 tickets. 4 done, 2 in progress, 4 to do (2 of them waiting on design)."

Which tickets are waiting on design (from the Notes column):

FE-107 (Dev A): "Waiting on design change D-1 (Designer)"
FE-108 (Dev B): "Waiting on design change D-2 (Designer)"

The other 2 tickets to do are FE-109 and FE-110. They have no design note.

### Reply: Unsupported question

I cannot confirm when the designer will approve the two changes. The documents do not give a date.

**Source:** `design-change-log.md` (Owner: Designer, Date: 1 Dec 2026, Approval status: In review)

The log lists both changes with the status "Pending designer sign-off":
- D-1: Update primary button style (radius, colour). Affects FE-107.
- D-2: New empty-state illustrations. Affects FE-108.

No sign-off date is given for either one.

**Warning:** This log is "In review". It says: "this log is still in review, so both changes may be revised."

I cannot confirm the dates. The Designer owns the log, so you can ask them.

### Final check

| Check | Supported | Unsupported |
|---|---|---|
| Answers only the question asked | Yes | Yes |
| Uses only the file that has the answer | sprint-board.md | design-change-log.md |
| Quotes copied exactly | Yes | Yes |
| Gives file, owner, date, approval status | Yes | Yes |
| Warns that the source is "In review" | Not needed (board is Approved) | Yes |
| No "What this means" section | Yes | Yes |
| Next step only when the answer is missing | None added | Added (asks the Designer, not "only") |
