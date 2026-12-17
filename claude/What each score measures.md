# What each score measures (and misses)

*Written by Claude on 2026-12-17 for Sprint 2, goal card B. First version, from results we already have. Not checked by the Reviewer yet. Numbers: weekdays, paper's wording, layer 28, unless it says otherwise.*

## The idea in one picture
While we steer from Monday to Thursday, we look at the model's answers at 50 steps. Each score asks a different question about this trip.

| Score | The question it asks | Good | Where labels enter |
|---|---|---|---|
| **Energy** (E_BC) | Is this *a* normal answer? | **low** | the normal answers are averaged per correct day |
| **Stricter energy** (causalab: "geodesic") | Is this the answer that should come *at this step*? | **low** | same, plus start and target day |
| **Coherence** | How much probability is on day names at all? | **high** (max. 1) | only the list of the 7 names |
| **Isometry** | Do distances inside the model match distances between its answers? | **close to 1** | both curves are matched day by day |
| **Pullback R²** | If we ask for a path of answers, does the path inside the model follow our curve? | **close to 1** | start, target and the answer path |

**Example for the two energies.** We steer Monday → Thursday, and halfway the model says "Sunday" with full confidence.
- Normal energy: fine, "Sunday" is a normal answer.
- Stricter energy: bad, because Tuesday or Wednesday should come here.

We haven't reported the stricter energy and the coherence before. causalab computes both in every run.

## What happens to each score?

| Weekdays | Curve, correct order | Curve, **wrong** order | Straight line |
|---|---|---|---|
| Energy (low = good) | 0.35 | 0.39 | 1.39 |
| Stricter energy (low = good) | 0.47 | 0.70 | 5.53 |
| Coherence (high = good) | 0.78 | 0.76 | 0.72 |
| Isometry (1 = best) | 1.00 | 1.00 | 0.89 |
| Pullback R² (1 = best) | 0.68 | **0.88** | 0.43 |

*The line column belongs to the run with the correct order. Not steering at all costs roughly 10 in normal energy (approximation, E29).*

**What we can read from it**
1. **No score clearly catches the wrong order.** The stricter energy reacts most, but the wrong curve still looks much better than the line. The pullback even gets better.
2. **Likely reason:** in that run, the ruler (the curve of normal answers) had the same wrong order. Two maps with the same mistake agree with each other.
3. **All scores separate the curve from the line** here. The coherence does so only a little.
4. **A low energy can be cheap.** On wording 2, the normal answers are so alike that even not steering costs only about 1.4.

**Being tested now (E34):** the same wrong-order trip, but measured with a ruler in the correct order. If the energy then gets clearly worse, "one fixed ruler for all versions" is the right rule.

## What follows for us (so far)
- Report the **stricter energy next to the normal one**.
- The order always needs **its own score** (how well does the found order match the true one).
- Never compare two versions with two different rulers.

**Careful:** one shuffled order, one concept. Sources: E26, E29, `causalab/methods/scores/`.

Related: [[Thesis findings]] · [[Results explained simply (Dec 2026)]] · [[Fact sheet - meeting 2026-12-16]]
