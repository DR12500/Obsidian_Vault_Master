How are words like "and" and "or" represented in the internals of a neural network and how do they differ to the logical "and" and the logical "or" in programming?

Designing a new benchmark, a thesis-sized version could have two tiers:

1. **Synthetic tier:** activations built from known manifolds mixed in superposition (extending Bhalla’s zoo, or BOWS-style data). Ground truth comes by construction, and it’s cheap to generate.
2. **Real-model tier:** a small catalogue of known manifolds in one or two open models (days, months, years, colors, geography). The metric is recall: does a method find them without labels?

**Intrinsic Interpretability:** 
most of the research has been done on how activation space is arranged in geometric patterns. What if we reverse it and force the model to arrange its activation space in organized geometric patterns/polytopes. Does this have an effect on interpretability (or performance)? 

---
## From "Potential Research Field (Topics)" (merged 2026-12-03, D016; original in `unimportant or old/`)

## [[Mechanistic Interpretability and Geometry]] (_manifolds_ – multidimensional, curved shapes)

- Geometry × SAE: unsupervised manifold discovery with TDA
- Geometry × backdoors / hidden behaviors
- Geometry × steering (nonlinear vs. linear)
- SAE OOD robustness alone
- Vision transformers

#### AI's feelings: How does a models internal space react to different sentiments 
- https://www.goodfire.com/research/stories-in-space
- (TODO still have to look that up) brainwaves vary depending on the different kind of emotion a human feels
- similarly, one might assume that the activation space of a neural network might be more chaotic when receiving prompts of a bad sentiment
	- disclaimer: prompts need to be very explicit in their description. Analysis needs to be done comparing if a model simply "reads" negative words (like from a story), or if the negative sentiment is actually directed towards it
- this can probably be tied to geometry as well. Perhaps different emotion are displayed in different geometric structures within the models activation space
- also, if there is such a thing as an "artifical emotion" it should display in the model responses. For example, if the sentiment is bad, one might assume the AI to be more likely to be deceptive or less aligned  
