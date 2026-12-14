---
paper: "Coifman & Lafon 2006, Diffusion maps (doi:10.1016/j.acha.2006.04.006)"
note_reviewed: "[[Diffusion maps]]"
reviewer: Literature agent
date: 2026-12-14
stage: reviewed
---

Reviewed note: [[Diffusion maps]] (and your summary in D017)

> **Source caveat.** I could **not** read the paper itself. A university copy exists, but its PDF text was not readable here. I used **MZ** = Meilă & Zhang 2023 (arXiv HTML, section numbers) and **W** = Wikipedia, "Diffusion map" (a secondary source that cites this paper), both through a web-reading tool. "Standard theory" = from general knowledge, not checked in a source. ✅ means "agrees with MZ or W", not "found in the paper".

## 1. Answer to the guiding question

**Your answer is true, but it does not yet say "beyond Isomap".** Isomap needs no labels either. The missing half is already in your note: the diffusion distance uses **all paths** between two points, while Isomap uses only the **shortest path** (MZ 4.2.1). So one wrong link (a *shortcut* between two far parts of the circle) can bend Isomap a lot, but should change diffusion maps less.

A complete answer could be: *"Both find order without labels. Diffusion maps average over many paths, so I expect a more stable order on noisy activations."* This is **expected, not shown**: we have not tested it on our data. MZ, as far as I read it, does not compare the two under noise.

## 2. Checks

| # | Claim | Mark | Source / comment |
|---|---|---|---|
| 1 | Four kernel eigenmap methods (LLE, Laplacian, Hessian, LTSA) | not checked | The paper's intro. MZ 4.3 names the same four together, as methods that share one problem (repeated eigendirections). |
| 2 | Eigenvectors of Markov matrices are coordinates | ✅ | W |
| 3 | Advantages: non-linear, local structure | ✅ | W. These are advantages over PCA. Isomap is also non-linear, so they don't answer "beyond Isomap". |
| 4 | Highly connected points are close | ✅ | W |
| 5 | Very robust to noise, unlike the geodesic distance (shortest way along the shape) | ⚠️ | W confirms "robust to noise". The comparison with the geodesic distance is not in MZ or W. It is an argument, not a guarantee: the kernel width ε (how far a link reaches) still matters (standard theory). |
| 6 | Sums over all paths of length t | ✅ | W |
| 7 | Good for inference, uses all evidence | not checked | Only in the paper |
| 8 | Number of coordinates depends on t and the spectrum; threshold δ | ⚠️ | W confirms the idea. The threshold is *relative* to the largest non-constant eigenvalue (standard theory). Please check this formula in the paper. |
| 9 | D017: near neighbours, closer = stronger link | ✅ | MZ 3.1 |
| 10 | D017: random walk for t steps | ✅ | W |
| 11 | D017: close if walkers end up in similar places | ✅ | W (formula for the diffusion distance). Very well said. |
| 12 | D017: top eigenvectors without the constant one are the coordinates | ⚠️ | Right, but each one is also multiplied by its eigenvalue to the power t (W). This is where t enters. |

Total: 7 ✅, 3 ⚠️, 0 ❌, 2 not checked.

**One useful addition:** this paper introduced the *renormalised Laplacian*, which reduces the effect of uneven sampling (MZ 4.2.2, 5.1). It is a second possible plus over Isomap. It is already parked in ROADMAP §7.

**Limits to remember:** diffusion maps can draw a line as an arc, the *horseshoe* (MZ 4.3; our test is B16). They also find the **strongest** structure, which may not be the answer.

## 3. Ideas for stage 4 (decide)

1. **[order] Wording 2 as the test case inside B05.** Run diffusion maps on the same E22 activations (layer h29), where Isomap fails: weekdays 3/7, months 3/12, although the labelled circle is perfect. Months is the fairer test: the answer explains .40 of the variance and the start month .07. For weekdays the start day is stronger (.13 vs. .08). Fix ε and t before looking at labels. *Against diffusion maps:* the order is no better than Isomap's, or untrained models score as high.
2. **[order] Shortcut test, as an extension of B17.** Use wordings 0 and 1, where Isomap works. Add growing noise and vary the neighbourhood size (k for Isomap, ε for diffusion maps). Count how often the order stays correct. *Against diffusion maps:* their order breaks at the same noise level or earlier, or only works for a narrow range of ε.
3. **[loop or line] Eigenvalue pattern, as an addition to B16.** For an even circle the first two non-constant eigenvalues are about equal. For a line they are clearly different (standard theory). Compare weekdays and months with ages. *Against diffusion maps:* ages also show an equal pair, or the known circles do not.
