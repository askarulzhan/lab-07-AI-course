# DECOMPOSITION — the task in named parts, before any code

**Task:** get an ordering policy for the shop by three routes (order-up-to sweep, value iteration,
Q-learning), score all three by one rule, change one condition of the shop, and recommend one route.

## 1. The subproblems

| # | Subproblem | What it does |
|---|---|---|
| S1 | Shop and model | Describes the shop: stock 0..10, legal orders, profit of one day. Builds the table P and the rewards R from it. Given. |
| S2 | Scoring rule | Gives one number for any policy: exact expected discounted return from stock 5, endless shop, γ = 0.95. Regret = optimum − score. Given. |
| S3 | Route A: order-up-to sweep | Simulates every level S = 0..10 and keeps the level with the best mean return. Uses simulated days, no model. Given. |
| S4 | Route B: value iteration | Uses P and R. To write: the backup V → Q. The given driver repeats it until V stops changing. |
| S5 | Route C: Q-learning | Learns from days only, no model. To write: the ε-greedy choice and the update of one Q entry. The given driver runs the days. |
| S6 | Checks | Tests S4 and S5 on small cases with known answers, before they are used. |
| S7 | Comparison on one shop | Runs A, B, C on the same shop, same γ, same rule S2, same 10 seeds. Reports score, spread, regret and cost. |
| S8 | Change one condition | (a) regret of the best order-up-to rule for several delivery fees K; (b) choose one K > 0 and repeat S7; (c) give A and C the same number of days, 1,000 to 100,000. |
| S9 | Record | Saves all numbers in results.json. |
| S10 | Decision | Uses only numbers from S7–S9 to choose a route and to say when the choice changes (JUSTIFICATION.md). |

**Complete, no part twice?** Every part of the task sentence has exactly one subproblem:
"three routes" → S3, S4, S5; "one rule" → S2; "change one condition" → S8; "recommend" → S10.
S1 is used by all the others. S6, S7 and S9 make the result checkable. A reader can check this with
the data flow in §2: every output is used later, and every input comes from an earlier step.
Only S2 gives scores; no route scores itself.

**Smaller set?** S6 could go inside S4 and S5, and S9 inside S7–S8. They stay separate because
a check must fail before any comparison runs, and the record must hold the numbers of all experiments.
S2 stays separate from the routes because the sweep has its own noisy measure; if every route
scored itself, the scores could not be compared.

## 2. Inputs, outputs and data flow

| # | Input | Output |
|---|---|---|
| S1 | ShopParams (capacity 10, prices in tenge, demand probabilities, fee K) | P: array (11 actions × 11 states × 11 states); R: array (11 × 11); mask: bool (11 × 11), True where the order fits |
| S2 | shop, policy table (11 × 11), γ | score: float (tenge); regret = optimum − score |
| S3 | shop, γ, episodes per level (int), seed (int) | order-up-to policy, chosen level, days used = 11 × episodes × 100 |
| S4 | P, R, mask, V (11,), γ | backup returns Q (11 × 11): Q[s,a] = R[s,a] + γ Σ P[a,s,s']·V[s']. Driver gives greedy policy, number of sweeps, backups, 0 days |
| S5 | epsilon_greedy(q, state, ε, mask, rng) → legal order (int); q_update(q, s, a, r, s', α, γ, mask) → changes q[s,a] in place | greedy policy from q; days = backups = n_steps |
| S6 | the three written functions | pass, or AssertionError with a hint |
| S7 | shop, γ, functions, 10 seeds, days for Q-learning | table: mean score, sd, min, max, mean regret, days, backups, sec/run |
| S8 | list of fees; chosen K; list of day budgets | (a) regret per fee; (b) S7 table at K; (c) mean / sd / max regret of A and C per budget |
| S9 | outputs of S4, S7, S8 | results.json |
| S10 | results.json and printed tables | JUSTIFICATION.md |

**Data flow:**
1. S1 → P, R, mask → S4 and S2. S1 → environment (simulator) → S3 and S5.
2. S6 tests S4 and S5. Continue only if all checks pass.
3. S4 → policy → S2 → optimum. This is the reference for all regrets.
4. S3, S5 → policies → S2 → scores → regret against step 3.
5. S7 = steps 3–4 on the lecture shop (K = 0). S8 = the same with K > 0 and with equal day budgets.
6. S7, S8 → S9 → S10.

**Can one part be built alone?** Yes. The backup needs only the shapes and the equation above;
it does not need to know how P was built. The two Q-learning functions need only q, mask and the
update equation; they never see P or R.

**When the input is wrong or the result is not usable:**
- S4: wrong shape or a non-finite value on a legal order → the driver stops with an error.
  V not stable after 10,000 sweeps → error. With γ = 0.95 this should not happen.
- S5: only orders with mask = True may be returned. q is −∞ on illegal orders, so they are never
  the best choice and never the max in the target. An illegal order → the shop raises ValueError.
- S2: a policy with weight on an order that does not fit is rejected (ValueError).
- S3: if two levels are close, noise can pick the wrong one. This is not an error; it shows as
  regret and as spread across seeds.
- S8c: the sweep needs at least 2 episodes (2,200 days), so for small budgets it uses more days than
  the budget. This must be reported.

## 3. Constraints, assumptions and the reason for the split

**Constraints**
- One scoring rule (S2) for all routes.
- Same shop, γ = 0.95 and the same 10 seeds for A and C.
- S4 may use P and R; S3 and S5 may not (S3 only simulates, S5 only sees days).
- S5 may choose only legal orders.
- The given harness code is not changed.
- Every number in S10 comes from S7–S9. numpy only, Colab, no GPU.

**Assumptions, and where they matter**
- The morning stock is the full state (no delivery delay), so the shop is a Markov decision process. Matters for S4 and S5.
- Demand has the same distribution every day. Matters for S4 (fixed P) and S5 (old days stay useful).
- P and R are correct. Matters for S4: its "optimum" is optimal only for this model.
- 10 seeds are enough to see the spread. Matters for S7, S8, S10.
- The end of a 100-day episode is truncation, not termination, so the update still looks ahead. Matters for S5.
- A real day is expensive, a simulated day is cheap. Matters for S10.

**Why this split.** It follows what each route needs (model / simulator / experience) and it keeps
measuring a policy apart from producing one. So each route can be written and tested alone, and all
routes are judged by the same S2.

**Rejected alternative:** split by phase: "write all code" → "run all experiments" → "write report".
Rejected because each phase mixes the three routes, so a wrong backup is found only when the final
tables look strange. It also hides where the model is used and where it is not, and that is the
main point of the comparison.

**Most dangerous assumption:** that P and R match the real shop. All regrets are measured against
value iteration. If real demand is different, value iteration is optimal for the wrong shop, and
every regret is measured against the wrong reference.
