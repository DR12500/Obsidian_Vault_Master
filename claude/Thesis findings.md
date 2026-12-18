# Thesis findings (map of results)

*Kept by Claude, one line per finding; updated whenever a thread with a result closes. Started 2026-12-03 (D014). Evidence = experiment folder in `~/Master_thesis/experiments/` (README + results.json); thread = file in `~/Master_thesis/discussions/`.*

Status: ✅ established · 🟡 preliminary / partly checked · ⏳ running

## Baseline: supervised manifold steering (Wurgaft et al. 2026, arXiv 2605.05115)
- ✅ **The paper's results are reproduced** on all four language tasks (weekdays, months, letters, ages), every number within one standard error (E_BC curve vs. line, isometry, months pullback). Evidence: D003, E11, E17, E19 · thread D007.
- ✅ **Weekdays config detail:** causalab adds 29 non-centroid pairs by default, which raises the straight-line E_BC (1.40 vs. 0.93); compare with the paper on centroid pairs only. Thread D003.

## Label-free discovery (RQ1)
- 🟡 **Steering with groups from the model's own answer works on wording 0** (weekdays 0.62 vs. own line 1.59; supervised 0.32 vs. 1.40): the advantage over the line shrinks by 9 %, the energy rises by 27 % of the supervised gap. On wording 2 the curve only wins on the stricter energy. The ruler favours the correct groups. Reviewed. Evidence: E36 · thread D025.
- 🟡 **The right order alone is not enough for steering:** the free curve (no groups, months w1) has the order right but fails on the normal energy (2.03 vs. line 1.53; supervised 0.64); it ran too far inside (67 % of the right size). With less smoothing its energy is lower than that of the line (0.97 vs. 1.53, E40, reviewed), but only 68 % of the paths start and end at the right month (line: 100 %), because two months share a point. **On 3 other cases names share points too (E42, not reviewed), so the free curve gives the order, not the exact places.** Evidence: E38, E39, E40, E42 · thread D025.
- 🟡 **A closed curve through the single points, without groups, passes all days and months in the right order on wordings 0 and 1** (none of 5 untrained models does). Our full test is passed only for months (distance 0.44–0.49); weekdays just miss it (0.54–0.56, limit 0.50). Very sensitive to the smoothing width; wording 2 fails; no steering yet. Evidence: E37 · thread D025.
- 🟡 **On wordings 0 and 1, grouping by the model's own answer gives the same order as the correct answers** (weekdays 7/7, months 12/12; groupings agree 90–99 %). On wording 2 they differ (67–77 %). Steering not tested yet. Evidence: E36 · thread D025.
- ✅ **The wording dominates the geometry:** mixed wordings form one cluster each and hide the circle. Evidence: E02, E03.
- ✅ **Wordings can be separated without labels** (k-means on an early layer, h8/h12, ARI 1.00). Evidence: E10.
- ✅ **The answer circle appears late** (from layer ~22–24 of 32); no label-free rule for choosing the layer worked. Evidence: E05, E09, E13.
- 🟡 **Mid layers (14–20) carry a learned loop** that orders neither the answer nor the start value; what it encodes is open. Evidence: E15.
- ✅ **Offsets must stay within one cycle,** otherwise the months circle breaks. Evidence: E08.
- 🟡 **Isomap vs. diffusion maps: no clear winner, and PCA is about as good** (single points, no labelled groups). Good only where the model knows the answer (1–7 ahead: months 0.94–0.98, weekdays 0.67–0.76); wording 2 unsolved. Evidence: E28 · thread D024.
- 🟡 **Coordinates:** the Isomap angle orders the *group averages* well (7/7, 12/12; the averaging uses labels, see E28); the circular coordinate from cohomology works for months, poorly for weekdays. Evidence: E07, E15.

## Validating a loop (RQ2): see [[Loop test - specificity and nulls]]
- ✅ **A loop test needs two comparisons:** "learned" (circle R² vs. 160 untrained models) **and** "real hole" (bar length vs. 200 Gaussian clouds), Bonferroni-corrected; then exactly the 3 strongest circles pass. Evidence: E20, E21 · thread D007_2_4.
- ✅ **Circle R² alone is not specific:** on the paper's synthetic zoo it also finds "loops" in spheres, disks, flat helices. Evidence: E16, E18.

- 🟡 **The supervised weekdays result depends on the layer:** at layer 26 the curve does not beat the line (energy 1.33 vs. 1.42, p = 0.44; isometry 0.47; layer 28: 0.32 vs. 1.40, 0.99). causalab found no circle there; whether the layer or this check is to blame is being tested (E33). Evidence: E27 · thread D022.
- 🟡 **For weekdays, the circle check is the weak point, not (only) the layer:** at layers 23 and 25 the days are in the right order (7/7), but causalab's check rejects the circle because the oval is too flat (limit 45 %); from 27 on it passes. The answer's share of the spread jumps from 1 % (layer 17) to 33 % (21), which fits Feucht et al. 2026 (answer after layer 18, circle from 22–25). Layer 26 works when the order is given (E33: 0.33 vs. 1.39); layers 24 and 18 fail, 30 works (E27, E33). With only the limit of the check raised (0.45 → 0.75), layer 26 works as well as 28 (E41: 0.31 vs. 1.41), so at layer 26 the "no" of the check is enough to explain the failure (reviewed; which part of the circle fit helps is open). Months: order of averages is no evidence (untrained models also 12/12). Evidence: E35 · thread D022.

## Wording robustness: see [[Wording robustness of supervised manifold steering]]
- ✅ **The model is not equally good at all wordings** (weekdays .69/.63/.40/.13, months .89/.76/.56/.16 for wordings 0–3). Thread D012.
- 🟡 **With labels, wording 2 has a real but weak answer circle that the label-free method misses.** Evidence: E22.
- ✅ **The paper's supervised result reverses on wording 2:** steering along the curve is less natural than a straight line (weekdays 0.92 vs. 0.32; months 6.40 vs. 0.34). Months: the pipeline's first-token assumption fails ("It will be …"). Evidence: E23 · thread D012.
- ✅ **Months wording 2 works again with the answer prefix " It will be":** accuracy 1.00, curve 0.39 vs. line 1.39, isometry 0.83. So the E23 months reversal goes away when the next word is the month. *Corrected 2026-12-15:* this does not show that the first word alone was the cause, because the prefix also repaired the order of the months along the curve (E29). Evidence: E24, E29 · thread D012_1_1.
- ✅ **The paper's supervised result holds on wording 1** ("comes"): weekdays curve 0.35 vs. line 1.15, isometry 1.00, pullback 0.68 vs. 0.46; months 0.64 vs. 1.33. Evidence: E25 · thread D012_1_2.
- 🟡 **Why the curve loses on wording 2: its order is wrong** (right neighbours: weekdays 2/6, months 2/12; wording 0: all). The paper's automatic order step fails when the circle is not in the top components. The line's low energy there means little: not steering is almost as cheap. The causal link is not tested yet. Evidence: E29. *Corrected 2026-12-17 (E36): for weekdays the order in the top two directions is right (7/7); causalab's circle check rejects it (oval too flat). Only for months is the order itself wrong.*
- 🟡 **With the order given, the curve wins on wording 2** (E30: weekdays 0.08 vs. 0.31, months 0.30 vs. 0.33); clear outputs alone don't help weekdays (E31: 1.40 vs. 1.15). The order is the likely reason; scale and closed shape changed too. Reviewed. Thread D026.
- 🟡 **So the supervised pipeline is wording-robust as long as most of the first-token probability falls on the possible answers** (*sharpened 2026-12-15*). The curve won in the runs with a share of 0.69–0.86 and lost with 0.22–0.37, where weekdays w2 still had a day as top word in 42/49 prompts. Wording 1's share was not computed. A pattern, not a proven cause; weekdays w2 with the prefix is queued (E31). Evidence: E23–E25, E29 · threads D012, D026.
- ✅ **The step-swappable wrapper reproduces the supervised pipeline** (weekdays 0.32 vs. 1.40, months 0.33 vs. 1.08). Evidence: E26 · thread D019.
- 🟡 **The end metrics do not detect a wrong class order** when the same order feeds the activation and the output manifold (shuffled 0.39 vs. 1.26 ≈ correct 0.35 vs. 1.39; one permutation). The order step needs its own check. Evidence: E26 (d, e) · thread D019.
- 🟡 **The energy measures agreement with its ruler, not whether the order is right** (*sharpens the line above, 2026-12-17*). In E26 (e) curve and ruler shared the same wrong order. With a ruler in the correct order, the wrong curve scores 0.97 vs. 0.35 for the correct one (line 0.92); stricter energy 11.7 vs. 0.47 (expected by construction). So: the same, correctly ordered ruler for all versions. One shuffle, weekdays; reviewed. Evidence: E34 · thread D019.

## Literature (checked)
- ✅ **Slide-10 references verified:** all seven manifold-learning works are cited in Wurgaft et al. Sec. 8 "Fitting the geometry"; the "ladder" grouping is our own. PDFs #34–37 in `expose/sources/`. Thread D017.
