---
source: "Thread D015 (causalab repo), closed 2026-12-10"
repo: "~/Master_thesis/causalab, branch manifold_steering, commit 1b6f43a"
---

# causalab repo: overview

## 1. What it is
Mainly built to be run by a coding agent.

### Skills (commands for the coding agent)
| Command | What it does |
|---------|-------------|
| `/research-session` | Bootstrap a session directory at the start of a research workflow |
| `/development-session` | Load engineering context at the start of codebase work |
| `/getting-started` | Onboarding walkthrough |
| `/setup-task` | Create, explore, or investigate a task |
| `/plan-experiment` | Crystallize a research objective into `RESEARCH_OBJECTIVE.md` + `PLAN.md` |
| `/run-experiment` | Materialize runner configs from the plan and execute |
| `/interpret-experiment` | Auto-invoked after `/run-experiment` — writes `result/REPORT.md` |
| `/replicate-paper` | Reproduce results from a research paper |
| `/document-issues` | Document failures, confusions, and workarounds |

- The pipeline code is ordinary Python under `causalab/analyses/` and `causalab/methods/`. Using a skill for the coding agent writes a config that calls that code.

## 2. The 8 analyses
| Analysis | Research question | Depends on |
|---|---|---|
| **baseline** | Can the model solve the task? Are counterfactual generators well-formed? | — |
| **locate** | Which (layer, token_position) encodes each causal variable? | baseline |
| **subspace** | What k-dimensional subspace captures the variable's representation? | locate |
| **activation_manifold** | What is the geometric structure of activations as the variable varies? | subspace |
| **output_manifold** | What is the geometry of output distributions on the probability simplex? | baseline |
| **path_steering** | Does the subspace/manifold faithfully preserve causal structure? | subspace, activation_manifold |
| **pullback** | What activation trajectories realize prescribed belief-space paths? | activation_manifold, output_manifold |
| **attention_pattern** | Which attention heads attend to which token types? | — |

## 3. Tests and run records
- The repo has unit tests in `tests/` (causal model, counterfactuals, featurizers, a smoke test).
- Every run writes `metadata.json` with the resolved config. Compare it with what was planned: task, model, layer, template, number of examples.

## 4. Demos

### causal_model_demo
- Explains the concept of causal models by showcasing causal graphs.
- If we can take a path from variable $\alpha$ to variable $\beta$, then we can say that $\alpha$ _has a causal effect on_ $\beta$. That is, changing the value of $\alpha$ may change the value of $\beta$.
- Key operation on a causal graph: **intervention**
    - change the value of a variable
    - might have downstream effects on the model's computation
```text
start day ──┐
            ├──► result ──► model's answer
number   ───┘
(start day + number ──► the prompt text)
```

| Where in our work | Intervention? |
|---|---|
| **Steering** (energy E_BC) | **Yes:** the activation is moved along the curve or the line |
| **Pullback** | **Yes:** we search for activations that produce the answers we want |
| Fitting the curve, isometry | No, we only measure |
| Isomap vs. diffusion maps, loop test | No, we only measure |

*(graph and table moved here from your note `summary`, 2026-12-23)*

- (Claude) An executed copy with all outputs: `~/demo_runs/causal_model_demo_executed.ipynb` (Slurm CPU job, 2026-12-10).

### weekdays_geometry
- Starts with an objective that gets broken up into RQs.
- These RQs are 5 steps:
    1. **Task performance:** Can the model reliably solve the weekday arithmetic task at all?
        - For weekdays a confusion matrix shows whether a predicted day matches the ground truth.
    2. **Layer localization:** At which layer and token position is the causal signal mediated?
        1. Take two prompts that differ in one thing.
            - Base: "Monday + 2 days = ?" → the model answers Wednesday.
            - Counterfactual: "Thursday + 2 days = ?" → the model answers Saturday.
            - In the config this is `resample_variable: entity`: only the start day is swapped.
        2. Run both prompts and record the internal activations. At every layer and every token position, the model holds a vector, its "state" at that point. One (layer, token position) combination is a **cell**.
        3. Patch one cell. Run the base prompt again, but at a single cell, say layer 16 at the last token, replace the vector with the one from the Thursday run. Everything else stays as in the Monday run.
        4. Check the answer.
            - If the model now says Saturday, that cell carried the start day: copying it moved the whole computation to Thursday + 2.
            - If it still says Wednesday, the information isn't there, or not only there.
    3. **Subspace localization:** What's the lowest-dimensional subspace mediating most task-related variance?
        - input variance vs. output variance
        - mostly uses PCA
    4. **Manifold localization:** Can we identify a one-dimensional manifold that mediates weekdays?
        - uses a thin continuous spline on which the model can be steered along
    5. **Steering evaluation:** How does geometric vs. linear steering affect output behaviour?

## 5. Repo map
```
causalab/causalab/                         the Python package (one level deeper than above)
├── tasks/
│   ├── loader.py                          loads a task from its config ★
│   ├── natural_domains_arithmetic/        weekdays, months, alphabet, age
│   │   ├── config.py                      DOMAIN_PRESETS: values + prompt template (E23–E25 patched this)
│   │   ├── causal_models.py               variables + mechanisms; the class position ★
│   │   ├── counterfactuals.py, token_positions.py, demo.ipynb, README.md
│   └── graph_walk/                        in-context grids/cylinders: causal_models.py, config.py, counterfactuals.py, graphs.py, token_positions.py, demo.ipynb
├── analyses/                              one package per pipeline step, each with main.py (+ README.md)
│   ├── baseline/                          main.py: accuracy over the label tokens ★
│   ├── locate/                            main.py, run_interchange.py, dbm_binary.py
│   ├── subspace/                          main.py, pca.py (64-dim PCA, label-free), das.py, dbm.py, boundless.py, grid.py, loading.py
│   ├── activation_manifold/               main.py, fitting_pipeline.py, loading.py, utils.py: spline through the class centroids ★
│   ├── output_manifold/                   main.py: output space + per-class mean output distributions ★
│   ├── path_steering/                     main.py (endpoints = class centroids, pair sampling ★), path_mode.py, registry.py, path_visualization.py
│   ├── pullback/                          main.py (endpoints + target path ★), visualization.py
│   └── attention_pattern/                 main.py
├── methods/                               building blocks used by the analyses
│   ├── spline/                            train.py (centroids, pca vs. parameter coordinates ★), builders.py, belief_fit.py, cubic.py, tps.py, manifold.py, featurizer.py
│   ├── scores/                            distance_from_behavior_manifold.py (E_BC), isometry.py ★, coherence.py
│   ├── steer/                             steer.py, collect.py
│   ├── pullback/                          geodesic.py, optimization.py, tps_path.py
│   ├── interchange/                       layer_scan.py, tracing.py
│   ├── trained_subspace/                  subspace.py, train.py
│   ├── flow/                              normalizing-flow models (base_dist.py, bijectors/, model.py, train.py, …)
│   ├── legacy/                            DAS_grid.py, score_heatmap.py
│   └── pca.py, sae.py, umap.py, distances.py, filter.py, metric.py, standardize.py, attention_pattern_analysis.py
├── configs/
│   ├── base.yaml, config.yaml, train_config.py
│   ├── analysis/                          one .yaml per analysis (e.g. activation_manifold.yaml: intrinsic_mode: pca)
│   ├── model/                             llama31_8b, llama31_8b_instruct, llama31_70b, llama32_1b_instruct, gemma4_e2b_it, gpt2
│   ├── task/                              natural_domains_arithmetic_{weekdays,months,alphabet,age}, graph_walk_{grid_5x5,cylinder_9x9}
│   └── runners/
│       ├── weekdays/, months/             <domain>_8b_pipeline.yaml (ours), <domain>_70b_pipeline.yaml
│       ├── alphabet/                      alphabet_8b_pipeline, alphabet_8b_n3_pipeline, alphabet_70b(_l70)_pipeline
│       ├── age/                           age_8b_pipeline, age_70b_pipeline
│       ├── graph_walk/                    grid_5x5_8b_pipeline, cylinder_9x9_8b_pipeline
│       └── demos/                         12 small single-step runs (baseline_demo, weekdays_path_steering_demo, …)
├── runner/                                run_exp.py (Hydra dispatcher), helpers.py (e.g. output token ids ★), post_steps.py, slurm_args.py, run_pipeline.sh, download_models.py
├── neural/
│   ├── activations/                       collect.py, intervenable_model.py, interpolate.py, targets.py, interchange_mode.py, data_utils.py
│   └── pipeline.py, featurizer.py, units.py, LM_units.py, token_positions.py
├── causal/                                causal_model.py, counterfactual_dataset.py, causal_utils.py, causal_viz.py, trace.py
└── io/                                    artifacts.py, nested_artifacts.py, configs.py, counterfactuals.py, pipelines.py, sklearn_pca.py
    └── plots/                             16 plotting modules (dual_manifold.py, pca_scatter.py, plot_3d_interactive.py, …)
```

For our comparison the core is: `analyses/{activation_manifold,output_manifold,path_steering,pullback}/main.py` + `methods/{spline,scores}/`. A good first read is `analyses/activation_manifold/README.md`.

## 6. Key points for our thesis
- **What each step produces:
  - subspace = 64-dim PCA of the last-token activations at layer 28;
  - activation_manifold = class centroids + a spline through them;
  - output_manifold = the same for the output distributions;
  - path_steering = steer along the spline vs. a straight line, scored by E_BC and isometry;
  - pullback = find the activation path for a given output path.
- **Where labels enter** (the ★ in the tree): grouping into class centroids, the readout (the output = only the 7/12 label tokens + "other"), the steering pairs, and the class-index matching in isometry. This is exactly what our comparison replaces.
- **Two coordinate modes:** `intrinsic_mode: pca` (weekdays/months 8B, the default) takes the order from the PCA angle, **without labels**; `parameter` (letters, ages, grids, 70B) takes it from the labels.
- **First-token readout:** only the model's first output token is read (the E23 problem).
- **Fixed choices** that every result depends on: layer 28, last token, 64 PCs, spline through the centroids without smoothing; the weekdays runner adds 29 extra pairs.
- **How a run is launched:** `scripts/run_exp.sh <runner> --slurm` (on pascal always `--slurm`) → Hydra composes `runners/…yaml` → results in `artifacts/{task}/{model}/{analysis}/`, **overwritten** on a re-run.
- **The prompt wording** comes from `DOMAIN_PRESETS` in `tasks/natural_domains_arithmetic/config.py`; a template given in a config is ignored (that's why E23–E25 needed a wrapper).

### (Claude) Added at closing, 2026-12-10
- **Layer localization is not run in the real pipelines.** The demo scans layers 0, 8, 16, 18, 20, 24 (the `locate` default is all layers); every pipeline runner fixes the layer by hand: **28** of 32 on 8B, 77 (or 70) on 70B. The paper fixes layer 28 as "a late layer" (App. A.2) and names no labelled criterion, so it is an untested assumption, not a supervised step (corrected 2026-12-14) → backlog B13 (sensitivity check) and B14 (label-free layer choice), see [[Next Meeting]].
- **Task performance does not filter** (corrected by Claude, 2026-12-14; the earlier version of this point was wrong): `baseline` only measures accuracy against the labels. The later steps use **all** prompts, also those the model got wrong. A function `filter_dataset` exists (`methods/filter.py`), but no pipeline step calls it.
- **Don't execute `weekdays_geometry` on pascal:** its cells call `scripts/run_exp.sh` without `--slurm`, which would load the 8B model on the login node. Reading it is fine (30 of 32 cells have saved outputs).
