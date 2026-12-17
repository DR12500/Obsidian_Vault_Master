# What each score measures (and misses)

*Written by Claude on 2026-12-17 for Sprint 2, goal card B. **Checked by the Reviewer and corrected the same day.** Numbers: weekdays, paper's wording, layer 28, runs E26 (d) and (e). In these runs the order of the days is given by the labels. That is not causalab's default.*

## The five scores
Example: we steer from Monday to Thursday in 50 steps.
- **The first three scores** look at the model's answers during this trip.
- **Isometry** compares our two curves: the one inside the model and the one of its answers. No steering is involved.
- **Pullback** is a separate test: it searches for inner states that produce the answers we ask for.

| Score | The question it asks | Good | Where labels enter |
|---|---|---|---|
| **Energy** (E_BC) | Is this *a* normal answer? | **low** | normal answers are averaged per correct day; here the labels also set the order of the days |
| **Stricter energy** (causalab: "geodesic") | Is this the answer that should come *at this step*? | **low** | same, plus start and target day |
| **Coherence** | How much probability is on day names at all? | **high** (max. 1) | start and target point; the list of the 7 names |
| **Isometry** | Do distances along our curve inside the model grow in step with distances along the answer curve? | **close to 1** | averages per day, order of the days, both curves matched day by day |
| **Pullback R²** | If we ask for a path of answers, does the path inside the model have the shape of our curve? | **close to 1** | start, target and the answer path |

**Example for the two energies.** On the way from Monday to Thursday, the model answers exactly as it normally does when Sunday is correct.
- Normal energy: fine, that is a normal answer.
- Stricter energy: bad, because Tuesday or Wednesday should come here.

**Good to know**
- The energies are added up over the 50 steps. Only compare runs with the same number of steps.
- "Normal" means close to the fitted curve of normal answers. This curve is our **ruler**. It also contains mixtures of neighbouring days.
- We haven't reported the stricter energy and the coherence before. causalab computes both in every run.

## What happens with a wrong order?

| Weekdays | Curve, correct order | Curve, **wrong** order | Straight line |
|---|---|---|---|
| Energy (low = good) | 0.35 | 0.39 | 1.39 |
| Stricter energy (low = good) | 0.47 | 0.70 | 5.53 |
| Coherence (high = good) | 0.78 | 0.76 | 0.72 |
| Isometry (1 = best) | 1.00 | 1.00 | 0.89 |
| Pullback R² (1 = best)* | 0.68 | 0.88 | 0.43 |

*The line column belongs to the run with the correct order. \*Pullback: "curve" means the path that the search found. Not steering at all costs roughly 10 in normal energy (approximation, E29).*

1. **No score clearly catches the wrong order here.**
2. **The pullback R² even rises,** but the path found is farther away from the curve (4.55 vs. 3.19). We can't explain this yet.
3. **A low energy can be cheap.** On wording 2, the normal answers are so alike that even not steering costs only about 1.4.

## Why not? The ruler had the same mistake (E34)
In the table above, the ruler had the **same wrong order** as the curve. So the two agreed. We measured the same saved trips again with a ruler in the correct order:

| Weekdays, 21 day pairs, ± standard deviation | Energy | Stricter energy |
|---|---|---|
| Curve, correct order | 0.35 ± 0.16 | 0.47 ± 0.16 |
| Curve, **wrong** order | **0.97 ± 0.26** | **11.7 ± 6.6** |
| Straight line | 0.92 ± 0.52 | 4.5 ± 3.9 |

*(The line differs from the first table because only the 21 day pairs are used here, not all 50.)*

**What this really shows:** the energy measures **agreement with the ruler**. It can't know the correct order by itself. With a wrong ruler, the *correct* curve looks bad (1.09).
- **Stricter energy:** the big jump is expected. The wrong curve takes another route, so it must miss the expected days.
- **Normal energy:** the more interesting part, because it doesn't demand a route. The wrong curve loses its advantage over the line.

## What follows for us
- **Compare versions only with the same ruler.** If the order should count, the ruler must have the correct order. This needs labels, but only for scoring.
- **This ruler favours the supervised version,** because both use the same day positions. So use it only for the final score, never to choose settings.
- The order needs **its own score** (how well does the found order match the true one).
- Report the **stricter energy next to the normal one**. It hardly punishes a correct order with different spacing (0.65 vs. 0.47, line 4.5; E34b).

**Careful:** one wrong order, one concept, one layer. The day pairs share days, so p-values are only a rough guide. Isometry and pullback are not tested with the correct ruler. Sources: E26, E29, E34, `causalab/methods/scores/`.

Related: [[Thesis findings]] · [[Plan tables - scoring and data]] · [[Results explained simply (Dec 2026)]] · [[Fact sheet - meeting 2026-12-16]]
