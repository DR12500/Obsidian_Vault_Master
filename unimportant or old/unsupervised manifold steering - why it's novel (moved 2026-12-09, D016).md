*Original section of [[unsupervised manifold steering]], replaced there by a pointer to [[Related Work]] (D016 proposal 2).*

**Why it’s novel**

- Wurgaft et al. (2605.05115) fit manifolds with ground-truth labels and explicitly call for an unsupervised protocol, plus an operator to navigate the manifold.
- Bhalla et al. discover manifolds without labels (Ising-SAE clustering; on synthetic data the recovered groups reconstruct topology and geometry without supervision), but they only steer along supervised manifolds (between labelled centroids), not along the discovered ones.
- MAxBench’s nonlinear methods only handle ordered concepts with all values known.
- Closest competitor: Riemannian-manifold steering (Oozeer et al., 2605.24942). It needs no labelled centroids, but still needs a concept-token schema (which output tokens belong to the concept).
- Open gap: discovery from activations alone, then navigation, validated causally.
- Run a fresh literature check before committing. (Checked 2026-11-11, see [[Related Work]]: closest new work is SMIXAE, which discovers without labels but does not steer yet; the gap still holds.)

