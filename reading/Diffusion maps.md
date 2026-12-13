Ronald R. Coifman ∗ , Stéphane Lafon 1 
doi:10.1016/j.acha.2006.04.006

# Intro
- kernel eigenmap methods
	- local linear embedding
	- laplacian eigenmaps
	- hessian eigenmaps
	- local tangent space alignment
	- "eigenvectors of markov matrices can be thought of as coordinates on the data set"
	- two main advantages:
		- non linear (manifolds often are not linear)
		- preserve local structure
	- general framework based on diffusion processes
	- family of mappings -> diffusion maps

# Diffusion Maps
## Diffusion Distances
- three main interesting features of the diffusion distance:
	- Since it reflects the connectivity of the data at a given scale, points are closer if they are highly connected in the graph. Therefore, this distance emphasizes the notion of a cluster. 
	- The quantity Dt(x,y) involves summing over all paths of length t connecting x to y and y to x. As a consequence, this number is very robust to noise perturbation, unlike the geodesic distance. 
	- From a machine learning point of view, the same observation allows us to conclude that this distance is appropriate for the design of inference algorithms based on the majority of preponderance: this distance takes into account all evidences relating x and y.

**Dimensionality Reduction**
- for a given time t, the number of eigenvectors used for parametrizing the data is equal to the number of eigenvalues to the powers of t that have a magnitude greater than a given threshold δ. Therefore, the dimensionality of the embedding depends on both t and the decay of the spectrum of P

# Directed diffusions
# Finite data set approximating 