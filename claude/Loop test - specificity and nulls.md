# Loop test: specificity and nulls

*Written by Claude, 2026-11-21. Source threads: D007 → D007_2_4 (synthetic check), D007_1_1 / D007_2_2 (loop test on Llama). Experiments in `~/Master_thesis/experiments/` (E08, E12, E14, E16, E18).*

## The test (current pipeline, RQ1/RQ2)
- Group of activations (e.g. one phrasing, ~100–130 prompts) → PCA(10) → persistent homology (ripser, Z/47).
- Top-3 H1 bars → circular coordinate θ per point (persistent cohomology) → **circle R²** = variance explained by (cos θ, sin θ); keep the best of the 3.
- **Pass** if R² beats every sample of a null. Llama null = **20 untrained (random-init) Llama-3.1-8B** on the same prompts (p = 1/21 ≈ 0.048 minimum; report z too).
- Llama result (E12): weekdays/months phrasings 0/1 pass with z = 3.9–7.1; phrasings 2/3 mostly fail. H1 bar length alone does **not** work (untrained models have equally long bars, E03/E04).

## Finding: sensitive, not specific (synthetic zoo)
Bhalla et al. 2026 zoo (arXiv 2604.28119, App. E): 48 manifolds (8 types × 6 variants), unit RMS, random orthonormal frames in R^128, each sample = 4 active manifolds + noise 1e-5. Null = 19 Gaussian clouds with the data's covariance. "Loop found" out of 30 tests (pure = manifold alone / mixed = with 3 co-active manifolds), E16:

| shape | true loops | pure | mixed |
|---|---|---|---|
| circle, torus | 1, 2 | 30/30 | 30/30 |
| Möbius | 1 | 27 | 22 |
| sphere | 0 | 30 | 29 |
| disk | 0 | 19 | 11 |
| helix | 0 | 10 (flattest only) | 14 |
| Swiss roll / segment | 0 | 1 / 0 | 9 / 9 |

- R² asks "does a circle fit?", not "is there a hole?". Spheres and disks contain many circles (great circles, rings), so they pass.
- On Llama the **untrained-model null** supplies the specificity (it has curvature and clusters too). **The test is only as specific as its null.**
- In the mixed view, part of the "false" loops are real loops of co-active manifolds → the candidate-group step must isolate one manifold first.
- Own construction (E14) gave the same picture.

## Fix being tested: topological check (option a, E18)
Also require that the chosen loop's H1 bar (normalised by median pairwise distance) is longer than the longest bar of every null sample: R² *and* hole. E18, out of 30 (R² alone → R² + hole):
- pure: circle 30→30 · torus 30→30 · Möbius 27→26 · sphere 30→16 · helix 10→9 · disk 19→2 · Swiss roll 1→0 · segment 0→0
- mixed: circle 30→30 · torus 30→29 · Möbius 22→13 · sphere 29→7 · helix 14→3 · disk 11→0 · Swiss roll 9→0 · segment 9→0
- **Llama vs. untrained models: hole check fails for all phrasings, even the real circles** (bar 0.19–0.27 vs. untrained max 0.30–0.32).
- → Two questions, two nulls: *learned?* = R² vs. untrained models; *real hole?* = bar length vs. same-covariance Gaussian. Two-null version on Llama: **works (E20)**, see below.

## Result: two-null loop test (E20, 2026-11-23)
LOOP = LEARNED (circle R² > all 20 untrained models) **and** HOLE (bar > all 20 same-covariance Gaussian clouds). Llama h29:

| phrasing | weekdays | months |
|---|---|---|
| t0 | LOOP ✓ (R² .35 vs .20; bar .19 vs .18) | LOOP ✓ (.29 vs .21; .24 vs .19) |
| t1 | LOOP ✓ (.38 vs .22; .27 vs .18) | LOOP ✓ (.25 vs .20; .22 vs .17) |
| t2 | ✗ both | ✗ both (R² .24 vs .25) |
| t3 | ✗ both | LEARNED ✓, HOLE ✗ (bar .18 vs .21) |

- Untrained models' own clouds pass HOLE 8–19/20 → HOLE alone means little on LLMs; LEARNED separates trained from untrained, HOLE removes hole-free look-alikes (synthetic: E18 "BOTH" = this test).
- Caveats: with 20 nulls p ≥ 1/21 ≈ 0.048 (floor); no multiple-comparison correction over phrasings; weekdays t0 hole margin is small (.193 vs .176).
- **200 Gaussian clouds (2026-11-23):** hole p = weekdays t0 .035, t1 .005; months t0 .005, t1 .005 (t2 .010 but not learned; t3 .060). With p ≤ 0.05 the same four circles pass; "beat all 200" (p ≤ .005) or Bonferroni over 8 tests drops weekdays t0. Use a fixed α, not "beat all N" (that rule tightens as N grows). The learned side is still floored at p = .048 (20 untrained models).
- **160 untrained models (E21, 2026-11-23):** learned p = .006 (floor) for weekdays t0/t1, months t0/t1/t3; months t2 .019; weekdays t2/t3 ≥ .55. **Bonferroni (both sides ≤ .006): exactly weekdays t1, months t0, t1 pass** (no false positive; weekdays t0 missed via hole .035). Uncorrected α = .05 adds months t2 (no answer order → false positive). → Report the corrected rule.
- **Correction (E22, 2026-11-24, labelled check):** phrasing 2 has a learned, ordered *answer* circle in both concepts (answer share of variance .10 weekdays / .43 months vs. untrained ≈ .01; centroid order 7/7, 12/12 vs. untrained ≤ 4), which label-free Isomap misses (3/7, 3/12). → months t2 at α = .05 is most likely a **true** positive; the 'ground truth' from Isomap order was too strict. Months t3 has a weak ordered circle (.09) despite near-chance accuracy (.16); weekdays t3 has none. Label-free limitation: a circle that is a small share of the variance can be missed. D012.

## Idea for later: stronger synthetic null (option b)
A null that keeps curvature/clustering but has **no hole**, so R² must beat "curved but hole-free" data:
- cut the shape open (circle → arc, torus → cylinder) and compare matched pairs;
- or a per-dataset null: a hole-free surrogate with the same local geometry (e.g. fill the hole: disk for circle; ball shell → cap).
- Hard to define generally for unknown real data; the untrained-model null is the practical analogue on LLMs.
- Possible benchmark angle (see [[Ideas]]): "specificity tier" with hole-free look-alikes.

## Documented limitations (option c)
1. A pass means "a learned loop", not "the concept's circle"; naming the loop is a later step (decoding through the model's output).
2. Specificity depends on the null; with a Gaussian null, curved hole-free shapes pass.
3. Grouping must isolate a single manifold; mixtures leak loops from neighbours.
4. Layer choice without labels is open: use a fixed late layer (≥ 24 of 32); mid layers (14–20) carry a learned loop that is neither the input nor the answer circle (E13, E15).
5. Prompts must stay within one cycle of offsets (larger offsets broke the months circle, E08).
