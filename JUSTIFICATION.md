# JUSTIFICATION — which route, and why

All numbers below come from my notebook output and results.json. γ = 0.95, start stock 5,
10 seeds (0–9). Q-learning: α = 0.5 with decay α/(1 + n/50), ε = 0.2 (defaults, I did not change them).
Sweep: 30 episodes of 100 days per level unless said otherwise.

## 1. What was held identical

**I wrote:** bellman_backup (value iteration), epsilon_greedy and q_update (Q-learning).
**Given:** the shop, the drivers, the sweep, score_policy, compare_strategies.

**Checks:** check_bellman_backup passed all three tests (V = 0 gives R; constant V = 1000 gives
R + γ·1000; a lumpy V matches the average over demand computed from day_outcome).
check_q_learning passed (greedy choice at ε = 0; only legal orders at ε = 1; greedy share 0.8–0.93
at ε = 0.2; one update moves Q(2,1) from 10 to 18.7 and changes nothing else).
The checks do **not** test convergence over many days, the decaying step size, or truncation at
day 100. These are in the given driver, and I see them only through the final scores.

**Same for all routes:** one shop object (SHOP, then SHOP_K), GAMMA = 0.95, one scoring rule
score_policy, SEEDS = 0..9 for the sweep and Q-learning (see the Part 1, Part 3 and Part 4b cells).
**Not the same:** the information and the days. Value iteration uses P and R and 0 days. The sweep
uses 33,000 simulated days (11 levels × 30 × 100). Q-learning uses 100,000 days. In Part 4c the days
are equal, except that the sweep needs at least 2,200 days.

## 2. Why each route behaves as it does

**Value iteration — Bellman optimality, contraction.** Every sweep is a γ-contraction, so V must go
to the single fixed point, and the greedy policy of that point is optimal. I expected the exact
optimum with no noise. In my run it took 386 sweeps on the lecture shop and gave 8,460.2, the same
as the best order-up-to level 4; at K = 100 it gave 7,123.3, the top of every table. It stops working
when P is unknown or wrong, or when the state space is too big to sweep (e.g. many products,
delivery delays).

**Order-up-to sweep — Monte Carlo averages over a fixed family of policies.** Averages over many
episodes become accurate, but the answer can only be as good as the best member of the family.
I expected it to be perfect when the optimum is an order-up-to rule, and to have a fixed loss when
it is not. This is what I saw. K = 0: regret 0.0 (optimum is "order up to 4 when stock ≤ 3", the
same as order-up-to-4). K = 100: regret 352.1 for every seed (sd 0.0), because the optimum "order up
to 5 when stock ≤ 2" is not in the family, so more days do not help (352.1 at 29,700 and 99,000 days).
With few episodes the noise matters: at 2,200 days mean regret 370.9, max 540.3. It stops working
when the right rule is outside the family, here whenever the fee is large (regret 983.3 at K = 200,
2,864.5 at K = 400).

**Q-learning — sample-based Bellman backup (stochastic approximation).** Each day is one noisy
backup. With every pair visited often (ε = 0.2) and a decaying α, Q moves toward Q*. I expected
high regret with few days, lower regret with more days, and some spread between seeds.
At K = 100 I got mean regret 844.1 (1,000 days), 330.4 (3,000), 136.0 (10,000), 81.1 (30,000),
81.8 (100,000). It can find a policy outside the order-up-to family, which the sweep cannot.
It stops working when days are expensive (100,000 days ≈ 274 years for a real shop), when demand
changes over time (old days mislead), or with a constant α (the README reports regret growing with days).

## 3. What was measured

Rule: exact discounted return from stock 5, endless shop, γ = 0.95. Regret = optimum − score.
Anyone can reproduce this with my code and the same seeds; there is no noise in the score itself.

**Lecture shop (K = 0), 10 seeds:**

| route | mean score | sd | min | max | mean regret | days |
|---|---|---|---|---|---|---|
| sweep (30 ep.) | 8,460.2 | 0.0 | 8,460.2 | 8,460.2 | 0.0 | 33,000 |
| value iteration | 8,460.2 | – | – | – | 0.0 | 0 |
| Q-learning | 8,421.0 | 41.5 | 8,341.5 | 8,460.2 | 39.2 | 100,000 |

**Fee shop (K = 100), 10 seeds:**

| route | mean score | sd | min | max | mean regret | days |
|---|---|---|---|---|---|---|
| sweep (30 ep.) | 6,771.2 | 0.0 | 6,771.2 | 6,771.2 | 352.1 | 33,000 |
| value iteration | 7,123.3 | – | – | – | 0.0 | 0 (25,146 backups) |
| Q-learning | 7,041.5 | 86.7 | 6,827.3 | 7,123.3 | 81.8 | 100,000 |

**Equal days (K = 100), regret, 10 seeds:**

| days | Q mean | Q sd | Q max | sweep days used | sweep mean | sweep max |
|---|---|---|---|---|---|---|
| 1,000 | 844.1 | 339.8 | 1,330.3 | 2,200 | 370.9 | 540.3 |
| 3,000 | 330.4 | 286.2 | 905.5 | 2,200 | 370.9 | 540.3 |
| 10,000 | 136.0 | 152.5 | 490.8 | 9,900 | 370.9 | 540.3 |
| 30,000 | 81.1 | 64.5 | 233.2 | 29,700 | 352.1 | 352.1 |
| 100,000 | 81.8 | 86.7 | 296.0 | 99,000 | 352.1 | 352.1 |

**Why I chose K = 100.** In Part 4a the best order-up-to rule loses 54.3 at K = 50 (small, near the
noise), 352.1 at K = 100 and 983.3 at K = 200. K = 100 is the smallest fee where the loss is clear:
352.1 is about 4 times Q-learning's spread (sd 86.7). It is also a realistic fee, half of one unit's
margin (200). And the optimal rule is already different: "order up to 5 when stock ≤ 2".

**Why regret.** With a fee the scores can fall below zero, so a percentage has no meaning. Regret
shows the distance to the best possible policy in tenge, in the same unit for every shop.
**Why the same seeds.** Both random routes see the same seeds, so a difference is less likely to
come from the luck of one seed, and the sd shows how far one run can be trusted.

## 4. The choice, and what would reverse it

**I recommend value iteration** for a manager who knows the shop's demand distribution and costs,
so they can write down P and R (for example, from sales history). For this manager a day of
experience costs a real day of profit, while value iteration costs no days: 0 days, about 25,000
backups, a fraction of a second, and regret 0.0 in both shops.

- Against the sweep at K = 100: 352.1 tenge better (sweep regret 352.1, sd 0.0 over 10 seeds),
  and the sweep needed 33,000 simulated days for this.
- Against Q-learning at K = 100: 81.8 tenge better on average and 296.0 in the worst of 10 seeds,
  and Q-learning needed 100,000 days (about 274 years if the days were real).
- At K = 0 the sweep is also optimal (regret 0.0), so for a shop with no fee the simple
  order-up-to-4 rule is as good as value iteration.

**What would change my choice:**
- **No model, only a simulator, fee > 0:** Q-learning on the simulator. With 10,000 days or more its
  mean regret (136.0 or less) is lower than the sweep's (370.9 / 352.1).
- **No model, no simulator, only real days:** neither learner is good enough in a realistic time
  (1,000 days ≈ 2.7 years: Q regret 844.1, worst 1,330.3). Then I would use the order-up-to sweep on a
  rough simulator, or estimate P from sales data and run value iteration.
- **No fee (K ≈ 0):** the order-up-to rule is enough, and it is easier to explain.
- **The model may be wrong, or demand changes:** value iteration loses its guarantee; a learner that
  keeps updating (or re-estimating P often) becomes more attractive.

## 5. What this comparison cannot settle

- I used only 10 seeds, one demand distribution, one γ and two fees (0 and 100). I did not test other shops.
- I did not change the Q-learning settings (α = 0.5, half-life 50, ε = 0.2). Another setting might
  lower its 81.8; the README shows a constant α can be much worse.
- I varied the sweep episodes only in Part 4c.
- Some differences are smaller than the spread, so they are not findings: at K = 0, Q regret 39.2 vs
  sd 41.5; at 3,000 days, Q 330.4 (sd 286.2) vs sweep 370.9; at 30,000 vs 100,000 days, Q 81.1 vs
  81.8 (sd 64.5 and 86.7). So my run does not show that Q-learning beats the sweep at 3,000 days,
  or that it improves after 30,000 days.
- Value iteration is exact here only because P is exact. A real shop's P is estimated, so regret 0.0
  is the best possible case, not what a real manager will get.

**What I would run next:** more seeds (e.g. 50) for the Q-learning rows; a small grid over α and ε;
value iteration with P estimated from a limited number of days, to measure the cost of a wrong
model. So my claim in §4 is strong for "model known" and only moderate for the ranking of the two
learners.

## 6. AI-use declaration

I used an AI assistant (Claude, Anthropic) in this lab. It helped me write the three functions
(bellman_backup, epsilon_greedy, q_update) and understand the code and the theory in general. I wrote both documents
myself, in my own words. All numbers come from my notebook output. 
