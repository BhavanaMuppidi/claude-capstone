# Delegation Plan

Tasks the assistant does for one question, from reading the question to giving the answer.

| Task | Who | Reason |
|------|-----|--------|
| 1. Read the question and understand what is being asked | Assistant alone | It is quick, and the question is short and clear. |
| 2. Find the right passage in the three source files | Assistant alone | Searching files is fast for the assistant and would take the manager time. |
| 3. Check each source's owner, date, and approval status | Assistant alone | This info is written in each file, so no judgment is needed. |
| 4. Decide if the sources really answer the question | Assistant helps a person | The assistant can say "supported" or "not supported", but the manager should check when the answer is unclear. |
| 5. Write the answer in simple words, using only facts from the sources | Assistant alone | This is the assistant's main job, and the facts are right there in the files. |
| 6. Show which file the answer came from | Assistant alone | It lets the manager check the facts and trust the answer. |
| 7. Warn about weak sources (for example, "design log is still in review") | Assistant alone | The status is written in the file, so the assistant can warn without guessing. |
| 8. Say "I can't confirm this" when the answer is missing (for example, the sign-off date) | Assistant alone | Guessing could mislead the manager, so it is safer to say it plainly. |
| 9. Get the missing information (for example, ask the designer for the sign-off date) | Designer (a person) | Only the designer knows the sign-off date, and the assistant should not interrupt people or guess. |
| 10. Decide if the sprint is on track and what to do next (for example, move the code freeze or change the plan) | Project manager (a person) | This is a business decision with risks, and the project manager is responsible for it. |
