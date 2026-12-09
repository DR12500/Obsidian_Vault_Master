---
paper: "Meilă & Zhang 2023, Manifold learning: what, how, and why (arXiv 2311.03757)"
note_reviewed: "[[Manifold learning - what, how, and why]]"
reviewer: Literature agent
date: 2026-12-09
stage: reviewed
---

Reviewed note: [[Manifold learning - what, how, and why]]

> **Source note.** The Read tool could not render the local PDF on pascal (`pdftoppm` is missing). Python and pdftotext are not allowed on the login node. So I checked against the arXiv HTML version of the same paper. All references are **section numbers**, not page numbers. Please spot-check one or two claims in the PDF.

## 1. The missing key point: every embedding distorts, and you can measure it without labels (Sec. 5.5, also 2.3, 6.2)

Your note says "all algorithms distort distances" (Sec. 4.4). That is true, but the paper goes one step further, and that step is the answer to "how are they evaluated?".

- **Distortion does not go away with more data.** Even with uniform sampling and a consistent graph, distortion stays as n grows (Sec. 5.5). No practical algorithm gives an isometric embedding (Sec. 2.3). *Isometric* = keeps all distances.
- **You can estimate it per point.** The *push-forward metric* (Eq. 12, Sec. 5.5) says how the embedding stretches lengths at each point. It is estimated with the graph Laplacian applied to a few test functions (Perrault-Joncas & Meilă 2013). No labels are needed.
- **What you get from it.** The singular values of this metric measure local distortion. For a perfect embedding exactly d of them equal 1. A gap in the singular values also estimates the intrinsic dimension d (Sec. 5.5). The same measure can be minimised to make an embedding more isometric (*Riemannian Relaxation*, Sec. 4.3.1 and 5.5).
- **Use for checking pictures.** Plot the distortion to see if a feature is real or an artifact. Stretched low-density regions show high distortion (Sec. 6.2).

**Why it matters for our order step.** The *order* of weekdays survives any smooth distortion. The *coordinates* (the spacing between Monday and Tuesday, or between age 20 and 30) do not. Steering along the curve needs correct spacing. And this gives us an **unsupervised quality score** for the coordinates. We can then compare it with the supervised score (agreement with the true order), which is exactly our thesis question.

**Smaller missing points**
1. **Horseshoe = warning sign** (Sec. 4.3). If eigenvector 2 is only a harmonic (a "higher frequency copy") of eigenvector 1, the plot φ1 vs. φ2 is an arc, not real 2D structure. For a *line* concept like ages this arc can look like an open loop. Fix: *Independent Eigendirection Selection* (Sec. 4.3.2), e.g. the regression test of Dsilva et al. 2018. Your note names the REP but not this consequence.
2. **Sampling density bias** (Sec. 5.1, 4.2.2). Dense regions get contracted, sparse ones stretched. The *renormalised* Laplacian (Coifman & Lafon 2006) removes this bias. Our concepts have uneven numbers of prompts per value, so this matters.
3. **Isomap is only exact for flat, convex domains** (Sec. 4.2.1). A circle is not flat in this sense, so Isomap with m = 1 cannot give a correct weekday coordinate. Use m ≥ 2 for loops.

## 2. Checks against the paper

| # | Claim in your note | Mark | Where / comment |
|---|---|---|---|
| 1 | Table 1, three paradigms | ✅ | Sec. 3 (Table 1): local linear D→d, principal curves D→D, embedding D→m |
| 2 | Valid algorithm F should converge to a smooth embedding, recovers M regardless of shape | ✅ | Sec. 3 |
| 3 | "The Manifold Assumption itself is testable." | ⚠️ | Sec. 3. Testable *in principle* (Fefferman et al. 2016). But the authors say these tests are "currently not practically useful", because d, reach and volume must be known. Add this caveat. |
| 4 | Radius graph vs. k-NN graph | ✅ | Sec. 3.1 |
| 5 | SCMS maps x_i to the ridge in R^D; ridge is biased towards the inside of the curve | ✅ | Sec. 3.3. Note: it removes noise but does **not** reduce dimension. |
| 6 | One-shot methods best understood and scalable; main drawback REP | ✅ | Sec. 4.4 |
| 7 | Neighbor embedding starts with output of a one-shot algorithm | ⚠️ | Sec. 4.4 says "typically" (UMAP starts from LE, or even PCA). t-SNE starts from arbitrary coordinates (Sec. 4.3.1). |
| 8 | Repulsion makes them robust to REP | ✅ | Sec. 4.4, 4.3.2 |
| 9 | t-SNE can emulate other algorithms | ✅ | Sec. 4.3.1, by varying ρ (Böhm et al. 2022) |
| 10 | Summary: heuristic, no guard against singularities, distortion, hyperparameters | ✅ | Sec. 4.4 |
| 11 | Output depends critically on graph type, k/r, m, d | ✅ | Sec. 5 intro |
| 12 | Hidden constant depends on volume, curvature, injectivity radius τ | ✅ | Sec. 5.2. τ is the injectivity radius here, not the reach. |
| 13 | Minimax rate "between n^-2n and n^-(n/D+1)" | ⚠️ | Sec. 5.3. Correct: between $n^{-2n}$ and $n^{-n/(D+1)}$ (Kim et al. 2019; Genovese et al. 2012). The first term is right; the second needs brackets around D+1. Also: this is the noise-free case. With noise the rate is $q^n$ for some $q<1$ (Koltchinskii 2000). And the paper says that in practice dimension estimation is still hard. |
| 14 | Laplace-Beltrami eigenvectors; more eigenvectors → closer to isometry | ✅ | Sec. 5.4. Isometric only as m → ∞ (Sec. 5.5). |
| 15 | Pointwise and spectral convergence, Berry & Harlim 2016 | ✅ | Sec. 5.4 (same wording as the paper) |
| 16 | ½⟨Lf, f⟩ as smoothness regulariser; L_norm vs L | ✅ | Sec. 6.1, also 5.4 |
| 17 | DM ↔ spectral clustering; use L_rw for clustering | ✅ | Sec. 6.1 |
| 18 | Visualization pitfalls: collapse without d, artifacts | ✅ | Sec. 6.2. The paper adds the fix: check stability across seeds, algorithms, parameters and data. |

Total: 15 ✅, 3 ⚠️, 0 ❌. (Template: the note does not use the template sections; fine for now.)

## 3. What this means for our pipeline (suggestions for stage 4, not added to any backlog)

1. **[order/coordinates + evaluation]** Compute the per-point push-forward distortion (Sec. 5.5) for Isomap and DM coordinates of weekdays, months and ages. Report it as a label-free score next to the supervised score (rank correlation with the true order).
2. **[loop-or-line]** Before we call a shape a loop from a φ1/φ2 plot, run a horseshoe test: is φ2 just a function of φ1? (Sec. 4.3, 4.3.2). Use a line concept (ages) as negative control.
3. **[order/coordinates]** Use the renormalised Laplacian (Sec. 4.2.2, 5.1) and compare with L_norm, to see if uneven prompt counts bend our coordinates.
4. **[evaluation]** Stability check from Sec. 6.2: vary k, method and a data subsample. Report how often the recovered (cyclic) order stays the same.
5. **[loop-or-line / dimension]** Estimate d (1 for a line, 1 for a circle but needing m = 2) from the distortion singular value gap (Sec. 5.5) or a multiscale local PCA eigengap (Chen et al. 2013, Sec. 5.3), instead of fixing m = 2.

## 4. Overlaps / contradictions with your other notes

- [[unsupervised manifold steering]] line 16 says "Isomap or diffusion maps give intrinsic coordinates without labels". This paper adds two limits: Isomap is exact only for flat, convex domains (Sec. 4.2.1), and DM can give horseshoes (Sec. 4.3). Worth a short caveat there.
- [[Methods - finding and using geometry]] cites this survey among "fitting low-dimensional manifolds"; consistent.
