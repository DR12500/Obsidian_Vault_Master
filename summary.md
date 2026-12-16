# Summary since the meeting on 25.11.

## 1. causalab repo
- The repo has unit tests in `tests/` (causal model, counterfactuals, featurizers, a smoke test).
- Every run writes `metadata.json` with the resolved config. Compare it with what was planned: task, model, layer, template, number of examples.

### Demos
#### causal_model_demo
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

| Where | Intervention? |
|---|---|
| **Steering** (energy E_BC) | **Yes:** the activation is moved along the curve or the line |
| **Pullback** | **Yes:** we search for activations that produce the answers we want |
| Fitting the curve, isometry | No, we only measure |
| Isomap vs. diffusion maps, loop test | No, we only measure |

#### weekdays_geometry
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

## 2. How the method works
- Llama processes a prompt layer by layer. After each layer, every token has an inner state, which is a list of 4096 numbers.
- We read it at layer 28 of 32, at the last token (the ":" in "A:"), just before the model answers.
- So each prompt is one point in a space with 4096 dimensions. PCA reduces these to the most important directions (up to 64).
- We average the 7 points that share the same correct answer. Start day and number vary within a group, so they mostly average out and the answer remains. This gives 7 points, one per day.
- This step needs the correct answers, so it is the supervised part.
- **Draw the curve:** the 7 points lie roughly on a circle. Their order comes from their angle in the first two PCA directions. A smooth closed curve (spline) goes through all 7, so we can also pick places *between* two days.
- **Steer:** choose a start and a target, e.g. Monday → Thursday, and go there in 50 small steps. At each step we replace the model's inner state with the point on the path, and the model finishes its last layers as usual.
    - **Curve:** around the circle, past Tuesday and Wednesday.
    - **Line:** straight from Monday to Thursday, without following the circle.
- **Score with the energy (E_BC):** at each step, how far are the answer probabilities from the model's normal answers? Added up over the 50 steps, averaged over 16 prompts and 50 paths. **Lower = more natural.** Weekdays: curve 0.33, line 1.40.
- **Two more scores:** *isometry* (do distances inside the model match distances between its answers? 1 = perfectly) and *pullback* (if we ask for a path of answers, does the path inside the model follow the curve?).
- **Weak spot:** the energy only asks "is this a normal answer?", not "is it the right day at this step?".

## 3. Results

### Other wordings (E23, E24, E25, E29)
Last time we asked if the labelled pipeline also works with other wordings. It works on wording 1 ("What day comes two days after Monday?"), but not on wording 2 ("If today is Monday, what day will it be in two days?"). There the line gets the lower energy. We haven't run wording 3.

On wording 2 the fitted curve has the days and months in the wrong order. The model also often doesn't start its answer with the day or month. We don't know yet which of the two is the cause, two tests are in the queue (E30, E31).

**When is looking at one token enough?** (E23, E24, E29)

| | Most likely first word is a day/month | Probability on all days/months together | Winner |
|---|---|---|---|
| Weekdays, wording 0 | not recorded (accuracy 0.92) | 0.74 | curve |
| Months, wording 0 | not recorded (accuracy 0.99) | 0.69 | curve |
| Months, wording 2 + "It will be" | 84 of 84 | 0.86 | curve |
| Weekdays, wording 2 | 42 of 49 | 0.37 | line |
| Months, wording 2 | 7 of 84 | 0.22 | line |

### Started implementing different swap outs for the pipeline (E26)
**1. Our version of the pipeline gives almost the same numbers as before.** So from now on we can replace one step and keep the rest unchanged.

| Energy, curve / line | Before | Our version |
|---|---|---|
| Weekdays | 0.33 / 1.40 | 0.32 / 1.40 |
| Months | 0.37 / 1.08 | 0.33 / 1.08 |

**2. The scores barely notice a wrong order.** We mixed up the order of the weekdays on purpose:

| Weekdays | Correct order | Wrong order |
|---|---|---|
| Energy, curve / line | 0.35 / 1.39 | 0.39 / 1.26 |
| Isometry, curve | 1.00 | 1.00 |

### Finding the order without labels
**First try at finding the order without labels (E28):** Isomap, diffusion maps and simple PCA do about equally well. It works for ages, but not yet reliably for weekdays and not for wording 2, so further research is needed.

**Next idea: uncover a hidden circle (Engels et al. 2025, App. K).** They calculate how much of the model's inner state comes from the start day and the number, and subtract it; in Mistral 7B, a clear circle of the answers then appears. We want to try this on wording 2, where the answer circle exists but our methods don't find it without labels. Open question: does it still count as unsupervised if the method knows the words in the question, but not the answer?

## 4. Open questions

### How do we score fairly?
All our scores (energy, isometry, pullback) use labels somewhere, which gives the supervised version an advantage. Our idea is one main score with labels plus a second one without, and we only claim a result if the second doesn't contradict the first. The score without labels still has to be built and tested, so further research is needed.

### Which layer?
- Llama has 32 layers. We read and steer at layer 28 because the paper does.
- The paper only says it uses "a late layer" so that the geometry is fully computed. It shows no other layers for our tasks.
- In our tests, weekdays and months are in the right order only from layer 24–26 on. There is already a circle from around layer 14, but not in the order of the answers (E13).
- We tried to pick the layer without labels, but ended up at 14–16, which is too early.
- Next: repeat the weekdays run at layers 24, 26 and 30 (E27, in the queue).

## 5. How we compare and test
- For each comparison we report the difference in percent and the standard deviation.
- We develop on weekdays and ages. Letters stay untouched until the final test, months are a second check.

## 6. Papers
I read the survey by Meilă & Zhang and the diffusion maps paper by Coifman & Lafon. We added three ideas from the survey to the backlog.
