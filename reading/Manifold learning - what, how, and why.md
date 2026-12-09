Review: [[Review - Meila Zhang 2023 Manifold learning]]

Marina Meila, Hanyu Zhang, [2311.03757](https://arxiv.org/pdf/2311.03757)

Table 1: Three main paradigms for non-linear dimension reduction might be useful

- A manifold learning algorithm can be thought as a mapping F of xi ∈ RD to yi ∈ Rm. The embedding dimension m is usually much smaller than D but could be higher than the intrinsic dimension d. In the regime that P is supported exactly on M, and sample size n →∞,avalid manifold learning algorithm F should converge to a smooth embedding function F. This implies that the algorithm should be guaranteed to recover the manifold M , regardless of the shape of M.
- The Manifold Assumption itself is testable.

# construction of a neighborhood graph
- suitable weights, summarizing the local geometric and topological information in the data, is the typical input to a non-linear dimension reduction algorithm
## Two ways to define neighbors
- radius-neighbor graph
- k-nearest neighbor
### Linear local approximation
- idea stems from PCA
	- adapt it to data sampled from a curved manifold
### Principal curves and principal d-manifolds
- Subspace Constrained Mean Shift (SCMS) algorithm
- maps each xi to a point yi ∈ RD lying on the principal curve (or d-manifold)
- Usually, the ridge does not coincide with the mean of the data; the bias depends on the curvature of the manifold: the density is higher on the “inside” of the curve. However, for their smoothing property, principal d-manifolds are remarkably useful in the analysis of manifold estimation in noise

## Two types of algorithms
### One-shot algorithms
- Isomap, DM/Laplacian Eigenmaps and LTSA -> best understood as well as computationally scalable.
	- main drawback of this class of algorithms is the Repeated Eigendirections Problem, which requires post-processing of the eigenvectors.
### Neighbor embedding algorithms
- (typically) iterative
- starts with output of a one-shot algorithm
- The presence of repulsion makes these algorithms robust to REP

### Uniform manifold approximation and projection
- popular heuristic method (covered by the repo)
### T-SNE
- can emulate a variety of other algorithms

### etc.

## Summary of embedding algorithms
- for the moment, neighbor embedding algorithms remain heuristic for ML, while they remain useful for visualization, and clustering
- Neither type of algorithm guarantees against local singularities
- Currently, it is not known how these can be reliably detected or avoided
- all algorithms distort distances except in special cases
- All algorithms depend on hyperparameters:
	- intrinsic dimension d or embedding dimension m, and k or r for the neighborhood scale
	- Iterative algorithms often depend on additional parameters that control the repulsion (such are ρ in t-SNE), or the descent algorithm

# Statistical basis of manifold learning
- The output or result of manifold learning algorithms depends critically on algorithm parameters such as the type of neighborhood graph (k-nearest neighbor or radius neighbor), the neighborhood scale (k or r), and embedding dimension m (and intrinsic dimension d, in some cases).

## Choosing the scale of neighborhood
- The hidden constant factor in these results is not completely known, but they depend on the manifold volume, the curvature, and the injectivity radius τ
## Estimating the intrinsic dimension
- minimax rate for dimension estimation are between n^-2n and n^-(n/D+1) for a well-behaved manifold M.
## Estimating the Laplace-Beltrami operator
- the Laplace-Beltrami operator ∆M serves as an important tool to understand the geometry of a manifold M
- We have seen that the eigenvectors of ∆M can be used to embed the data in low dimensions by the DM algorithm. 
- Furthermore, if enough eigenvectors are computed, the embedding becomes closer to an isometry
- ∆M are used to measure the smoothness of a function to provide regularization in supervised and semi-supervised learning on manifolds
- two types of convergence have been studied: pointwise and spectral convergence under the formulation of Berry & Harlim (2016)

# Applications of manifold learning
## Manifold learning in statistics
- graph Laplacians, such as L and L norm can generate smoothness functionals; given a function f : M → R, and its values on the data points f = [f(xi)]n i=1, the value 1 2 ⟨Lf, f⟩ approximates the L 2 norm ∥∇f∥ 2 2 on the manifold. This can be used as a regularizer in supervised or semi-supervised learning
- If L norm is used instead of L, then the smoothness is measured w.r.t. sampling distribution on M.
- Manifold learning by DM is closely related to spectral clustering as both map the data to low dimensions by the eigenvectors of a Laplacian
- For clustering, it is preferable to use L rw the random walks Laplacian, which takes into account the data density and will exaggerate the clusters
## Manifold learning for visualization
- One pitfall is that when data are mapped into m = 2 or 3 dimensions, for visualization, without an estimation of the intrinsic dimension d, the mapping may collapse together regions of the data that are not close in the original manifold
- A second pitfall is the presence of artifacts – interesting geometric features caused by the embedding algorithm but not supported by the data.
- Before assigning scientific meaning to these features, a researcher should examine whether they are stable, by repeating the embedding with different initial points, algorithms, and algorithm parameters, as well as by perturbing or resampling the original data.