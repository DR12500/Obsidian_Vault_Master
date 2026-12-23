# Wording robustness of supervised manifold steering

*Written by Claude, 2026-12-03, updated 2026-12-04, corrected 2026-12-15. Source thread: D012 (+ sub-threads D012_1_1, D012_1_2). Experiments: E22, E23, E24, E25 in `~/Master_thesis/experiments/`.*

## Finding (D012, option c)
The supervised manifold-steering result of Wurgaft et al. (arXiv 2605.05115) **depends on the prompt wording**. It holds for the paper's template ("Q: What day is {n} days after {X}?\nA:"), but on a natural rephrasing (wording 2: "Q: If today is {X}, what day will it be in {n} days?\nA:") it **reverses**: steering along the labelled curve is less natural than a straight line (E23, Llama-3.1-8B, layer 28).

| | Weekdays w0 → w2 | Months w0 → w2 |
|---|---|---|
| Model correct (first token) | 0.92 → 0.59 | 0.99 → 0.08 |
| E_BC along the curve (lower = better) | 0.33 → 0.92 | 0.37 → 6.40 |
| E_BC straight line | 1.40 → 0.32 | 1.08 → 0.34 |
| Isometry r, curve | 0.99 → 0.53 | 0.89 → 0.07 |

## Two reasons
1. **First-token assumption (months):** the pipeline reads only the model's first output token. On wording 2 Llama answers "It will be …" (" It" first in 70/84 prompts), so the behaviour manifold is built on non-answers.
2. **Weak circle (weekdays):** the labelled answer circle exists (E22: 10 % of the variance vs. ~20 % for w0) but is too weak to steer along.

## Lessons
- Before trusting a manifold result (supervised or label-free), check that the model's first output token is the answer.
- The supervised baseline is not wording-robust, which is relevant for comparing unsupervised methods against it (RQ3).
- Caveat: a low straight-line E_BC does not mean linear steering gives good answers; E_BC measures distance from the model's own (here mostly non-answer) outputs.

## Follow-ups (sub-threads of D012)
- **D012_1_1 / E24:** months, wording 2, with the answer prefix " It will be" (so the first generated token is the month). **Result: the paper's result is back:** accuracy 1.00 (84/84), curve E_BC 0.39 vs. line 1.39 (t = −13.3), isometry 0.83 / 0.59 (wording 0: 0.37 vs. 1.08, isometry 0.89). So the months reversal goes away once the next word is the month. *Corrected 2026-12-15:* the earlier text said "the first-token problem, not the geometry". That was too strong: the prefix also repaired the order of the months along the curve (E29: 2/12 neighbours right without it, 12/12 with it), so E24 cannot separate the two.
- **D012_1_2 / E25:** the same pipeline on wording 1 ("What day comes …"), closest to the paper's template. **Result: the paper's result holds.** Weekdays: accuracy 0.90, curve 0.35 vs. line 1.15, isometry 1.00 / 0.92, pullback R² 0.68 vs. 0.46 (almost identical to wording 0). Months: accuracy 0.90, curve 0.64 vs. line 1.33, isometry 0.82 / 0.64 (works, a bit weaker than wording 0).

## Conclusion (2026-12-04)
- The supervised pipeline is **robust to wording as long as most of the first-token probability falls on the possible answers** (*sharpened 2026-12-15*): wording 0 and 1 work; wording 2 reverses, and for months adding " It will be" to the prompt fixes it. This is a pattern over a few runs, not a proven cause.
- For weekdays wording 2 the top word is a day in 42/49 prompts, but only 0.37 of the probability falls on day names (E29). So the first word may matter here too, next to the wrong order. Tests: E30 (correct order) and E31 (weekdays w2 with the prefix), both queued.
- Thesis use: one sentence on this limit of the method (it reads one output token), and a reminder to check the first token before comparing label-free methods against the baseline.
