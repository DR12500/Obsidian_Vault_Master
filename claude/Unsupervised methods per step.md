# Unsupervised methods per step

*Written by Claude on 2026-12-17 (Sprint 2, goal card C), from the Literature agent's report. The web papers were read through extracted passages, not in full. Check quotes in the paper before you use them in the thesis.*

**Question:** which methods could replace each step without the correct answers, and what does each one need to know?

## Try first
1. **Layer: the pairwise scan** (already in causalab, done as E32). It copies the state of one prompt into another and checks whether the answer moves along. It compares with the model's *own* answer, so it needs no correct answers.
2. **Hidden circle: subtract the input words** (Engels et al. 2025, App. K). It removes what the start day and the number explain and looks at the rest. Meant for wording 2.

## The table

| Step | Method | What it needs to know | Tested by us | Verdict |
|---|---|---|---|---|
| **1 Layer** | Pairwise scan, earliest good layer | prompt pairs, possible answer words | E32: the answer sits at the last token from about layer 21 or 22 on | done; layer 28 stays fixed |
| | Does the shape match the model's answers? (B14) | the model's answers | no | later; favours late layers |
| | General layer scores (FEPoID, SGI, DiME) | prompts | no | no; made for other tasks |
| **2 Grouping** | k-means on an early layer | prompts | E10: wordings found perfectly | **keep** |
| | UMAP + HDBSCAN | free text | no | later, only for free text |
| | MFA, SMIXAE | many activations, training | no | no; too heavy |
| **3 Loop or line** | Our two-null loop test | untrained models | E20/E21: works | **keep** |
| | Horseshoe test (Meilă & Zhang, Sec. 4.3) | coordinates | no (B16) | later, cheap add-on |
| **4 Order** | Isomap, diffusion maps, PCA | neighbours k, loop or line | E28: about equal | **keep**, no more methods now |
| | Circular coordinates | that a loop exists | E07: months good, weekdays poor | no |
| **5 Remove what hides the circle** | Subtract the input words (Engels, App. K) | the words in the question, not the answer | no | **try first** |
| | Contrastive PCA | a fitting set of comparison prompts | no | later, as a backup |
| | Centre each wording group | groups from step 2 | E06: months 10/12, weekdays at most 4/7 | keep; doesn't solve wording 2 |
| **6 Curve fit** | Principal curve | start curve, smoothness, loop or line | no | February, simplest option |
| | SPUD (cluster centres, then a spline) | shape, dimension | no | February, closest to causalab |
| | Charting (Brand 2002) | dimension | no | February |
| **7 Naming** | Read the name from the model's answer | possible answer words | no (B07) | February; weak on wording 2 |
| | 1–2 named points | 1–2 labels | no | February |
| **8 Steering** | Same path along the found order | results of steps 4, 6, 7 | only with labels | after the steps above |
| | GAGA-PHATE (Oozeer et al.) | start and end point | no | no; didn't steer in their own tests |
| | Diffusion geometry | kernel settings | no | March |
| **9 Scoring** | Distortion (Meilă & Zhang, Sec. 5.5) | coordinates | no (B15) | later; measures spacing, not order |
| | Stability (change k, method, sample) | prompts | partly (E28) | later; stable can still be wrong |

## The weak points of the two favourites
- **Pairwise scan:** it shows that the answer *is there*, not that there is a *usable curve*. causalab's demo has a perfect score at layer 18 (with labels), but our curve fails at layer 26. So the scan gives the earliest possible layer, and we need a second check for the shape.
- **Subtracting the input words:** it can only work for circles. For ages and letters, answer = start + number, so a straight answer line would be removed too. Months need all 12 numbers, otherwise part of the circle disappears. *(Reasoning, not from the paper.)*

## Choosing a layer without labels: what the literature says
- We found **no tested rule** for "at which layer is the concept curve usable".
- **Gardinazzi et al. 2024** doesn't help: it looks for layers that can be *removed*, not for where a concept sits.
- **The trap:** near the output, copying the state copies the answer almost automatically. So "highest score" always drifts to the last layers. That's why E32 looks for the *earliest* good layer.

Related: [[Thesis findings]] · [[What each score measures]] · [[Related Work]]
