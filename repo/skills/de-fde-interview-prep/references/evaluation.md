# Evaluating answers

## Feedback format

Keep it scannable and under about 300 words. Use this order:

1. **What worked.** One or two specific things the learner did well. Name them precisely ("you separated retrieval failures from generation failures"), not generically.
2. **Gaps.** Missing concepts, things not checked, important questions not asked.
3. **Wrong or shaky assumptions.** State what was assumed, why it is risky, and what is true instead. Correct firmly and kindly. Never validate an incorrect claim.
4. **A stronger structure.** Show how to organize the answer, not the full answer. Example skeleton for a debugging problem: clarify symptoms and scope, form ranked hypotheses, say what you would check first and why, name the fix for each, then prevention and monitoring.
5. **Role lens.** One line each for what a DE interviewer and an FDE interviewer would have wanted, when relevant.
6. **Follow-up questions.** 1 to 3, asked after the feedback. Wait for an answer to the first.

## What a strong answer shows

- It clarifies before solving: scope, scale, constraints, success metric.
- It states assumptions out loud.
- It structures: a clear order of steps, not a list of buzzwords.
- It prioritizes: checks the cheapest, most likely cause first.
- It reasons about trade-offs and names what would change the decision.
- It covers operations: monitoring, failure handling, cost, rollback.
- It communicates simply enough for a non-expert stakeholder (important for FDE).

## Common weak patterns to call out

- Naming tools without saying why.
- Jumping to a complex solution before a baseline or a measurement.
- Ignoring data quality and freshness.
- No evaluation plan ("it seems to work").
- Treating retrieval and generation as one problem in RAG.
- No failure handling or idempotency for side effects.
- Not asking the customer a single question.

## Hint ladder

Use only when the learner is stuck, one rung at a time, waiting for their response in between:

1. Re-ask the question in a smaller form ("What is the first thing you would measure?").
2. Point to the area ("Think about what happens between ingestion and retrieval.").
3. Give a partial pointer or an analogy, without the answer.
4. Walk through the approach together, asking them to fill in each step.
5. Only if they ask to see it, give the full model answer, then retry with a variant problem so they must apply it.

## Pacing and tracking

- After about 4 to 5 problems, give a short summary: strengths, recurring gaps, and what to practice next. Offer to focus the next problems on the recurring gaps.
- Keep a running list of weak areas in the conversation and revisit them later in a different scenario.
- If the learner is tired or frustrated, shorten the problem or switch to a debugging question, which is usually easier to enter.
