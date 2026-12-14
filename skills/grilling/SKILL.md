---
name: grilling
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round: number each question and give your recommended answer. Then wait for the user's answers before the next round.

Use OMP's `ask` once per round for the whole frontier. If every question is yes/no, use a `<booldeck>` with one card per question. Otherwise use one regular form: radio buttons for choices (including yes/no), checkboxes for multiple selections, and a `<textarea>` for open questions. Show the recommendation with each question. Leave skipped or unanswered decisions open.

When `ask` is unavailable, format the round in chat like so:

```
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>
```

Word each question so "yes" accepts your recommended answer.

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's. Check the environment directly first. Delegate only substantial, independent investigations in parallel under OMP's delegation rules. While research runs, defer only the questions that depend on it; ask the rest of the frontier now. The _decisions_ are the user's: put each to them and wait.

## Close the interview

Once every branch is settled and no research is pending, summarize the goal, scope and exclusions, key decisions and reasons, constraints, and acceptance criteria. Omit what doesn't apply. Keep the summary in the conversation or plan, not a separate file. Leave glossary and ADR work to `grill-with-docs` under the active mode's permissions.

If OMP Plan Mode is active, include the summary in the plan and use native plan review as the sole approval step. Let OMP handle refinement and execution.

Otherwise, present the summary and one final `ask` radio group (in chat if unavailable). Offer these choices in the user's language:

- **Summary only** (default): leave the conclusions in chat and stop.
- **Continue discussing**: ask what to revisit if unclear, reopen affected decisions and their dependents, then resume rounds.
- **Confirm and implement**: start the agreed work using OMP's normal Todo and verification rules.

Only an explicit choice to implement authorizes execution here. A skipped, cancelled, or timed-out prompt is not approval.
