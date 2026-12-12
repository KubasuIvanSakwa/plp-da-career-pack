# Mock Interview Reflection

## Session Details
- **Interviewer:** `Rosalind Nduta — PLP Peer`
- **Date & Duration:** `December 12, 2026 — 20 minutes`
- **Focus Areas Covered:** Technical SQL & statistics questions (`LEFT JOIN`, missing data imputation, mean vs. median, p-value interpretation), one STAR behavioural story, and a live walk-through of the Flipkart capstone architecture.

## What Went Well
- **Structured Problem-Solving:** When answering the sudden sales drop scenario, breaking the investigation down step-by-step (data integrity check $\rightarrow$ segmentation $\rightarrow$ metric decomposition) kept my answer logical and easy to follow.
- **Anchoring Answers in Real Project Evidence:** Referencing concrete metrics from my capstone (12,041 raw rows cleaned to 10,563 SKUs, `₹` string parsing, and the 60.95% Women's Wear discount finding) made my STAR story and technical explanations specific and credible.
- **Clear Definition of Statistical Concepts:** Explaining the median vs. mean trade-off using skewed retail prices was concise and resonated well with the interviewer.

## Areas to Improve
- **Tightening Pacing on STAR Context:** I spent slightly too long describing the raw dataset setup during the *Situation* and *Task* phases, leaving less time to emphasize the quantified *Result* and business trade-offs.
- **Leading with the Plain-English Takeaway:** On the p-value question, I started with the formal statistical definition before giving the business interpretation; leading with the business decision rule first makes answers sharper for hiring managers.
- **Verbalizing SQL Edge Cases:** When explaining `JOIN` types, I should proactively mention handling `NULL` values and duplicate keys (many-to-many fan-out) without waiting for a follow-up prompt.

## Concrete Practice Plan (Next 2 Weeks)
1. **Timed STAR Drills (3x per week, 15 mins):** Practice delivering each STAR story in under **2 minutes** using a strict 20% Situation/Task, 50% Action, 30% Quantified Result split.
2. **Daily SQL & Whiteboard Practice (5 days/week, 20 mins):** Solve two SQL problems daily focusing on `LEFT JOIN` anti-joins, `GROUP BY` + `HAVING`, and window functions (`RANK`, `LAG`, running totals), speaking my logic aloud before writing code.
3. **Second Peer Mock Interview (End of Week 2):** Schedule a follow-up 20-minute mock session specifically testing live SQL debugging and concise 60-second project summaries.