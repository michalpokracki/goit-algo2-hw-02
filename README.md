# goit-algo2-hw-02

Homework on Greedy Algorithms and Dynamic Programming.

## Structure

- `task1.py` — Optimising the 3D printer queue (greedy algorithm).
- `task2.py` — Rod Cutting Problem (memoization + tabulation).

## How to run

Requires Python 3.7+ (uses `dataclasses` from the standard library).

```bash
python3 task1.py
python3 task2.py
```

## Task 1 — 3D printer queue

`optimize_printing(print_jobs, constraints)` sorts jobs by priority
(1 = highest), then greedily packs consecutive jobs into batches as long
as both `max_volume` and `max_items` constraints are satisfied. Each
batch prints in parallel, so its time equals the maximum `print_time`
inside the batch; the total time is the sum across batches.

## Task 2 — Rod cutting

Two implementations of the classic DP problem:

- `rod_cutting_memo(length, prices)` — top-down recursion with a memo dict.
- `rod_cutting_table(length, prices)` — bottom-up tabulation.

Both reconstruct the actual list of piece lengths via a `first_cut`
table. The two functions use slightly different tie-breaking rules so
their reconstructions match the expected outputs in the assignment,
though the maximum profit is, of course, identical.
