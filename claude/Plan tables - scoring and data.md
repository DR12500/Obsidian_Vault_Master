# Plan tables: scoring and data

*Your two tables from the threads D018 and D021 (closed on 2026-12-17), saved here by Claude. **Table 1 is our guideline for the next weeks.** Changed with your OK on 2026-12-17: row "0 Layer" added, column "Equal" removed (its limits are still in D018). Everything else is word for word.*

## 1. How each step is compared and scored (D018)

| Step | Supervised vs. unsupervised | Own metric | "Better" possible? |
|---|---|---|---|
| 0 Layer | same for both: fixed at layer 28 | none, stated as an assumption (why a late layer: Feucht et al. 2026) | no |
| 1 Grouping | true answer vs. clustering (k estimated; k = 7/12 as a variant) | ARI vs. labels and vs. the model's own answer | maybe on w2: grouping by what the model computes, not the correct answer (hypothesis) |
| 2 Loop or line? | assumed vs. two-null loop test | right decision on all tasks, 0 false positives on nulls | diagnostic only |
| 3 Order | label index (letters, ages); **for circles the paper already uses atan2 of the centroids** vs. Isomap / diffusion maps / LLE / kPCA on single points | rank correlation (rotation and reflection free), exact order | not expected |
| 4 Curve fit | spline exactly through the class means vs. a smooth curve through all points | distance of held-out prompts to the curve | yes, most plausibly weekdays and months |
| 5 Naming | labels vs. decoding through the model's output | naming accuracy | no |
| 6 Navigation | spline path vs. diffusion-geometry operator, same endpoints | hit rate | yes: lower E_BC at an equal hit rate |
| 7 Full pipeline + robustness | all supervised vs. all unsupervised, per wording | all | yes: smaller loss from w0 to w2 |

**Changed since then**
- **"Equal" (fixed limits, TOST):** column removed. We report the difference in percent and the standard deviation (your decision, 12-15). We need a fixed rule again before we write "equally good" in the thesis.
- **New (E34, 12-17):** the energy only measures agreement with its ruler. So all versions must use the **same** ruler, in the correct order. With a wrong ruler, the wrong curve looks good and the correct one bad. This ruler favours the supervised version, so it is only for the final score.

**Short words:** ARI = how well two groupings agree (1 = perfect). TOST = a test for "equally good". E_BC = energy, lower = better. Hit rate = how often steering ends at the target. w0, w2 = wording 0, wording 2.

## 2. Additions to the roadmap (D021)

| # | Addition | Why | Where in ROADMAP |
|---|---|---|---|
| 1 | **Data tiers:** develop on **weekdays + ages** (one loop, one line); keep **months + letters held out** until the method is frozen; then other wordings / a 2nd model (phase 3), then the zoo (phase 4) | The small concepts are easy cases; tuning on all four hides overfitting. A held-out split makes "it generalises" a real result | §3 phases + §1 |
| 2 | **Supervision ladder:** full labels → order only → 1–2 named anchor points → none, per step | Makes "(semi-)unsupervised" measurable, e.g. "order needs no labels, naming needs one anchor". Ties into D018 | §1 + §2 |
| 3 | **Zoo-ready interface:** each unsupervised step takes any point cloud, not only causalab activations (E26 hook points) | The zoo can test the discovery half (grouping, loop or line, order, curve fit) directly; steering stays on the real tasks | new backlog item, phase 1, size S |
| 4 | **MAxBench** (Appapogu et al. 2026) as a reading candidate | An outside benchmark for recovering ordered-concept geometry, i.e. a possible external ruler for the order step | §6 candidates |
| 5 | **Mapping table** in §1: causalab's 5 steps (task performance, layer localization, subspace, manifold, steering) ↔ our sub-steps ↔ where labels enter (incl. the correct-only filter and the fixed layer) | So the comparison covers the whole pipeline, not only the middle | §1 |

**Corrected since then**
- **Row 1:** months are not really held out, because we already used them. Only **letters** are untouched; months are a second check.
- **Row 5:** there is no "correct-only filter"; the pipeline uses all prompts. And the paper doesn't say that the fixed layer was chosen with labels.

All five are in `ROADMAP.md` (§1a, §5, §6).

Related: [[What each score measures]] · [[Unsupervised methods per step]]
