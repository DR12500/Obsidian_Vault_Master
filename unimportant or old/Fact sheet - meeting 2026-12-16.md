# Fact sheet for the meeting on Wed 2026-12-16

**Reading the numbers**
- **Energy E_BC:** distance from the model's normal output behaviour while steering. **Lower = more natural.** Don't call it a "naturalness score", because lower would then sound worse. Mean ± SE over 50 pairs.
- **Isometry r:** do distances in the activations match distances in the output? 1 = perfectly.
- **Curve** = steering along the fitted curve. **Line** = steering straight from start to end.
- Everything is Llama 3.1 8B, layer 28, last token.

---

## Slide 1 · Plan
- **Title:** Manifold Steering: Discovering and Navigating Concept Manifolds in LLMs. 2026-12-02 to 2027-06-02.
- **Idea:** replace one label step at a time, keep the rest supervised, compare.
- **Phases:** January order · February curve fit + naming, first full label-free pipeline · March navigation + robustness · April synthetic zoo · May writing.
- **Changed since last time:** RQ4 (concepts without an order) moved to the outlook.
- Source: `ROADMAP.md`

## Slide 2 · Wordings

| | Wording 0 (paper) | Wording 1 | Wording 2 | Wording 2 + " It will be" |
|---|---|---|---|---|
| **Weekdays** accuracy | 0.92 | 0.90 | 0.59 | not run |
| curve / line | **0.33** / 1.40 | **0.35** / 1.15 | 0.92 / **0.32** | not run |
| isometry, curve | 0.99 | 1.00 | 0.53 | not run |
| **Months** accuracy | 0.99 | 0.90 | 0.08 | 1.00 |
| curve / line | **0.37** / 1.08 | **0.64** / 1.33 | 6.40 / **0.34** | **0.39** / 1.39 |
| isometry, curve | 0.89 | 0.82 | 0.07 | 0.83 |

- **First-word problem on wording 2:** the pipeline reads only the first output token. For months that is " It" ("It will be …") in 70 of 84 prompts. For weekdays the top word is a day in 42 of 49 prompts, but only 37 % of the probability falls on days (wording 0: 74 %).
- **Careful:** adding " It will be" fixed the months, but it repaired the first word *and* the order of the months. So we can't say yet which of the two was the cause.
- **New (E29, 15 Dec): on wording 2 the fitted curve has the wrong order.** Only 2 of 6 (weekdays) and 2 of 12 (months) neighbours along the curve are right; on wording 0 all are. The paper's automatic order step fails here, because the circle is not in the top components. 7 of 10 curve paths pass a wrong day or month.
- **Careful:** that this causes the curve to lose is likely, not proven. Two tests are queued, no results by the meeting: the correct order given (E30), and weekdays with " It will be" added (E31).
- **Careful:** the line does not steer better on wording 2. The natural outputs there are so alike that even *not steering* costs only about 1.1 to 1.4 energy (wording 0: 10 to 13). The line still jumps from start to target.
- **If asked:** the 25.11 slide showed 0.92 for the weekdays line. 1.40 includes causalab's 29 extra pairs; 0.92 is without them.
- **If asked:** accuracies are also higher than on 25.11 (weekdays wording 0: 0.69 then, 0.92 now). Then: 1 to 14 days ahead (months: 1 to 11). Now: only 1 to 7, as in causalab. On 1 to 7 the old data also gives 0.92 (months 0.99). For wording 2 the scoring differs too: then the best day or month name, now the first output token (months 0.77 vs. 0.08 on the same 84 prompts).
- **Link to the paper:** our wording 2 is a concrete case of its open point "Moving from token to sequence-level outputs" (Sec. 8): the month comes a few words later than the method reads. This clearly affects months, and may also affect weekdays.
- Source: E02, E11, E23, E24, E25, D003, E29

## Slide 3 · Main result: swapping steps (E26)
**A. Our wrapper reproduces the baseline**

| | curve / line | isometry curve / line |
|---|---|---|
| Weekdays, new (before) | 0.32 / 1.40 (0.33 / 1.40) | 0.99 / 0.89 (0.99 / 0.89) |
| Months, new (before) | 0.33 / 1.08 (0.37 / 1.08) | 0.88 / 0.52 (0.89 / 0.52) |

**B. Control: what happens with a wrong weekday order?** (the mode that takes the order from the labels)

| | Correct order | Shuffled order |
|---|---|---|
| curve / line | 0.35 / 1.39 | 0.39 / 1.26 |
| isometry curve / line | 1.00 / 0.89 | 1.00 / 0.62 |
| pullback R², curve method | 0.68 | 0.88 |

- **Message:** the end scores barely notice a wrong order, so the order step needs its own check.
- **Likely reason (not proven):** the wrong order goes into both the activation and the output curve, so they still match each other.
- **Careful:** one shuffle only. Why the pullback goes up is not explained.
- **If asked:** in causalab's default mode for weekdays and months, shuffling changes nothing at all. There the order comes from the angle of the class means, not from the labels. Labels still decide which points form a class.
- **Correction to 25.11, slide 2:** it says the curve connects the points in their known order (labels). For weekdays and months the paper derives the order from the angle, "in an unsupervised manner" (App. A.3). Only letters and ages use the label order.
- Source: E26

## Slide 4 · Evaluation and data
- **Finding:** E_BC, isometry and pullback all use labels somewhere. So the supervised version has a home advantage.
- **Proposal:** one fixed scorer built with labels, plus a second one without labels. We claim a result only if the second doesn't contradict the first.
- **"Equal":** the difference is at most 20 % of the gap between supervised and line. **"Better":** a one-sided paired test.
- **Data:** develop on weekdays + ages. Held-out test: letters. Months only as a second check, because we already used them.
- **Supervision ladder:** all labels → order only → 1–2 named points → none.
- Source: D018, `ROADMAP.md` §1a. These are proposals, not decisions.

## Slide 5 · Next: the order step (January)
- **Isomap** (what we use): distance = the one shortest path through neighbouring points. **Diffusion maps:** all paths together, so possibly more robust. Expected from theory; our first test (E28, below) shows this only for ages.
- **Test case:** wording 2. With labels there is an ordered answer circle (weekdays 7/7, months 12/12). Isomap without labels finds only 3/7 and 3/12.
- **Months is the fairer test on wording 2:** the answer explains 40 % of the spread between points, the start month 7 %. For weekdays the start day is stronger (13 % vs. 8 %), so a method may find the start days first.
- **Careful:** 7/7 alone is weak evidence, since untrained models sometimes reach it too. On wording 2 they reached at most 4 of 7.
- **New, first comparison (E28, 14 Dec):** how well does the found order match the true answer, on single points without labelled groups? **Higher is better** (1 = perfect), the opposite of the energy E_BC. All three methods work without labels, so this is not yet a comparison with the supervised version.

| | Isomap | Diffusion maps | PCA |
|---|---|---|---|
| Ages | 0.99 | 0.98 | 0.96 |
| Weekdays w0, 1–14 ahead / 1–7 ahead | 0.32 / 0.67 | 0.41 / 0.76 | 0.35 / 0.74 |
| Months w0, 1–11 ahead / 1–7 ahead | 0.86 / 0.94 | 0.52 / 0.98 | 0.50 / 0.97 |
| Months w2, 1–11 ahead / 1–7 ahead | 0.44 / 0.51 | 0.43 / 0.35 | 0.33 / 0.34 |

- **Message:** no clear winner, and simple PCA is about as good. The prompts matter more than the method. Wording 2 is the open problem.
- **Careful:** preliminary; the 1–7 numbers were added after seeing the first results. The "7/7" above averages the points by their true day first, which uses labels.
- **From the survey (Meilă & Zhang):** the distortion of an embedding can be measured without labels. Candidate for the second scorer.
- Source: E22, E28, [[Review - Meila Zhang 2023 Manifold learning]]

## Next, no result yet · Does the layer matter? (E27, queued)
- Weekdays at layers 24, 26 and 30, compared with 28.
- The paper's only stated reason for layer 28: "a late layer … to ensure that concept geometries are fully computed" (App. A.2).

---

## Questions for the supervisors
1. **Equal:** is "within 20 % of the supervised-vs-line gap" acceptable, or is "within one standard error" enough?
2. **Scoring:** one scorer with labels plus one without: convincing?
3. **Layer:** is a fixed layer fine if we test its sensitivity, or should layer choice be its own step?
4. **Data:** is letters as the held-out test enough?
5. **What counts as unsupervised:** may a method know the words in the question (start day and number), but not the answer? *Why we ask:* Engels et al. 2025 (App. K, Mistral 7B) subtract the effect of these two words, and a clear answer circle appears. This could help on our wording 2, where the circle is hidden. *Careful:* the two words together determine the answer.

*If there is time:* may clustering be told the number of classes (7 or 12)? Is the added " It will be" hidden supervision?
