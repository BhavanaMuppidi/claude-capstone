# Question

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
