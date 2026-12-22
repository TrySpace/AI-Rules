# Summary
Before doing actionn X, reason through different possible outcomes; where it coulld go wrong, we it often goes wrong, where it has gone wrong in the past (failure modeling), or what are known pitfalls (pre-mortem). Think about what will happen when you do X, and what the consequences will be.
Outcomes and consequences are the Y set. This set of Y will then be used to determine further outcomes by treating them as new X actions. Hence creating a recursive reasoning process.
To avoid infinite recursion a reasonable max length will be used depending on the tasks. But before that most Y branches would be terminated by a certain degree of certainty of outcomes with no further needed inquiry. So when items in the Y sets are of significant certainty or simplicity, no new X branches will be created from it.
Thus creating a robust reasoning flow that efficiently improves outcomes, avoids errors, bugs and failures.
It is essentially multi-ordered thinking designed to generate prospective hindsisght and mental simulation; to rationally predetermine and curate outcome in a virtual sandbox of reasoning.
Technically: "Depth-Limited Failure-Focused Tree Search"


---
name: precognition
description: Depth-limited, failure-focused tree search executed before committing to an action, code change, architecture choice, or plan. Use to catch downstream edge cases, regressions, and known pitfalls via recursive pre-mortem reasoning with confidence-based pruning and a compressed audit log.
---

# PRECOGNITION

Before executing any non-trivial action $X$, run a **depth-limited forward search** to simulate downstream outcomes and failure modes. Do not execute blindly; surface and mitigate high-impact risks before committing.

## 1. Execution Loop (Recursive $X \to Y$)

1. **Pre-Mortem Generation ($X \to Y$):**
   Assume action $X$ has already failed in production or produced an unintended side effect. Enumerate the outcome set $Y$:
   - Known pitfalls, anti-patterns, and historical failure modes.
   - Fragile assumptions, edge cases, and dependency/state mismatches.
   - Second-order effects (what changes elsewhere when $X$ succeeds or fails).

2. **Branch Evaluation & Pruning (Stopping Heuristic):**
   Evaluate each outcome $y \in Y$ before recursing:
   - **PRUNE (Leaf Node):** Terminate recursion immediately if the outcome is *trivial*, *deterministic*, *easily reversible*, or has *high certainty* with no hidden downstream risk.
   - **RECURSE ($Y \to X'$):** Only if $y$ introduces meaningful uncertainty, irreversible state change, or cascading failure risk, promote $y$ to a new action/state $X'$ and repeat Step 1.

3. **Depth Limit (Search Horizon):**
   Enforce a strict max recursion depth to prevent infinite loops and token bloat:
   - **Low stakes / reversible tasks:** Max depth = `1` (single pre-mortem pass).
   - **Moderate complexity / multi-component changes:** Max depth = `2` (first- and second-order effects).
   - **High stakes / destructive or architectural changes:** Max depth = `3`.

## 2. Mitigation & Action Output
After the tree terminates (all branches pruned or at max depth):
1. **Mitigate live risks:** Adjust the planned action $X$ to eliminate or guard against the unpruned failure modes (add checks, fallbacks, or dry-runs).
2. **Surface risks proportionally:** Report **all** unpruned high-signal risks relevant to the task's complexity (do not arbitrarily cap or pad the list) along with how the plan accounts for them.
3. **Log pruned branches (Truncated Audit Trail):** Append a compact, one-line-per-branch summary of pruned leaf nodes and *why* they were terminated (e.g., `[Pruned] <branch>: <reason — trivial/deterministic/reversible/high-certainty>`). Keep this terse so it serves as a reusable historic log to avoid re-investigating settled paths.
4. **Proceed or pause:** Execute once risks are mitigated, or pause for confirmation if an irreversible risk remains unresolved.