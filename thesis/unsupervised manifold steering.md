also look at [[methodology_guidance]]
**Why it’s novel** → see [[Related Work]] (closest work + table). The original bullets are archived in `unimportant or old/` (moved 2026-12-09, D016).

**Why it’s doable**

- Ground truth exists: supervised results for weekdays, months, letters, ages, and 2D in-context grids and cylinders.
- Public code: Goodfire causalab, manifold_steering branch.
- Llama 3.1 8B fits on one 24–48 GB GPU; develop on a smaller model.
- Reuses earlier ideas: persistent homology identifies the shape; Isomap or diffusion maps give intrinsic coordinates without labels.

**Research questions**

1. Can manifolds and their coordinates be recovered without labels, and how close are they to the supervised fits?
2. Does unsupervised steering match supervised steering on the paper’s naturalness score?
3. Does it work where supervised methods fail (unordered concepts, 2D grids)?
4. Does it replicate on a second model family?

**Pipeline:** activations → candidate group (Ising-SAE or PCA baseline) → topology via persistent homology → intrinsic coordinates via manifold learning → steering → compare with supervised and linear steering.