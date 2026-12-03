# Wording robustness of supervised manifold steering

*Written by Claude, 2026-12-03. Source thread: D012 (+ sub-threads D012_1_1, D012_1_2). Experiments: E22, E23, E24, E25 in `~/Master_thesis/experiments/`.*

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
- **D012_1_1 / E24:** months, wording 2, with the answer prefix " It will be" (so the first generated token is the month). Result: *pending*.
- **D012_1_2 / E25:** the same pipeline on wording 1 ("What day comes …"), closest to the paper's template. Result: *pending*.
