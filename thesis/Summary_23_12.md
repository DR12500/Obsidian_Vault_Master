# What we did and what we found, in pictures

**The question behind everything:** a language model knows that Tuesday lies between Monday and Wednesday. Is this order visible as a shape inside the model? And if we move along this shape, does the model's answer move through the days in the right order?

**What we found, so far:**
1. the seven days lie on a circle inside the model, and moving along the circle takes the answer from day to day.
2. However, if we ask the same question in other words, it can fail.
3. The paper's score doesn't always notice a mistake.

# Part 1 How the method works

## Step 1 Where is the answer inside the model?

Q: What day is two days after Monday? 

A:
- text goes through 32 layers
- After each layer, every token has an inner state, a list of 4096 numbers
- the model predicts the next word from the state of the **last token**, here the `:`
	- we expect the answer (the next token) to be "Wednesday" 

We do two different things with this state:
- **Reading:** we ask many questions and copy the state each time. During this, nothing in the model changes.
- **Steering:** we ask one question and **replace** the state while the model is working. The question stays the same. The last layers then turn the *new* state into a word.

**How do we know that the answer is really at the last state?** 
- steering at layer 28 successfully replaces the answer: the model says "Friday", although the question asks for Wednesday. 

## Step 2 From 49 questions to a curve

We ask all 49 combinations: 7 start days × 1 to 7 days later. That gives 49 inner states, so 49 points.

![From 49 points to seven averages and a curve](figures/B_from-questions-to-curve.png)

1. **Left:** each point is one question. A point has 4096 numbers, which nobody can draw. So we show only the two directions in which the points differ most by using **PCA**. 
2. **Middle:** we sort the points by the **correct answer**. The seven blue points are the questions with the answer Thursday. They aren't in one place, because they also differ in start day and number.
3. **Right:** we take the average of each group. What the seven questions share is the answer, so the average stands for "Thursday". Then we draw a curve through the seven averages.

-> each day is the average of its seven questions, and the seven averages lie on a circle in the right order.

![The seven groups, one day at a time](figures/B2_one-day-at-a-time.png)


## Step 3 Steering: one trip from Monday to Thursday

Now we replace the state 50 times, in small steps from the Monday point to the Thursday point. We call these 50 steps a **trip**. There are two ways to get there:
- **along the curve,** past the Tuesday and Wednesday points,
- **along the straight line,** the shortest way through the middle of the circle.

At each step we look at the model's answer. It isn't one word, but a probability for every word.

![The model's answers during one trip](figures/C_one-trip.png)

- **Along the curve:** the answer goes Monday → Tuesday → Wednesday → Thursday, like stairs.
- **Along the straight line:** Monday fades out and Thursday fades in. 

## Step 4 Scoring

**We steer inside the model at layer 28, and we measure at the output.** For each of the 50 steps, we replace the inner state, the remaining layers turn it into an output, and we measure this output.

At every step, we measure the distance from the model's output to a normal output (0 = exactly normal).

![The curve inside the model and the ruler](figures/D_two-curves.png)

On the right, each coloured dot is the model's output at one of the 50 steps. The blue dots stay close to the ruler. The orange dots cut through the middle, where the model never is when we leave it alone.

## Step 5 · The energy: how far from normal?

At each step, we measure the distance from the model's answer to the nearest place on the ruler. We add up all 50 distances. The sum is the **energy**. **Lower is better.**

![The energy of one trip](figures/E_energy-of-one-trip.png)

- **Along the curve:** the distance stays small all the time. Sum: **0.47**.
- **Along the straight line:** the distance is large in the middle of the trip, exactly where the model didn't know what to say in step 3. Sum: **1.49**.



---

# Part 2 · Our results

## Result 1 · We get the same result as the paper

**Question:** Wurgaft et al. (2026) say that steering along the curve gives more normal answers than the straight line. Do we get this, too?

**What we did:** all five steps above, for weekdays, months, letters and ages.

![Energy on four tasks, ours and the paper's](figures/2_paper-reproduced.png)

- **Answer:** yes. On all four tasks the curve has a much lower energy, and our bars are very close to the paper's values (white diamonds).
- **Limits:** the energies match closely, but not every score does. For weekdays, the score called pullback R² is 0.72 here and 0.77 in the paper.

## Result 2 · With another wording, it can fail

**Question:** does it still work if we ask the same thing in other words?

**What we did:** the same five steps, but with three wordings.

| Wording | Example |
|---|---|
| 0 (the paper's) | What day is two days after Monday? |
| 1 | What day comes two days after Monday? |
| 2 | If today is Monday, what day will it be in two days? |

![Energy for three wordings](figures/3_wording.png)


**What goes wrong for weekdays?** Here is the trip Monday → Thursday again, now on wording 2:

![One trip on wording 2](figures/3b_wording2-one-trip.png)

- **Along the curve,** the most likely day goes Monday → Tuesday → **Sunday** → Wednesday → **Saturday** → Thursday. The order is wrong. This happens in 15 of 21 pairs.
- **The last row is dark:** about two thirds of the probability is on words that are no day. The model often doesn't answer with a day directly.

**Where does the wrong order come from?** Causalab run's a cirble check. The averages still lie in the right order, but the circle is flat:

![Weekday averages for wordings 0 and 2](figures/1_circle-inside-the-model.png)

- Since the cirle check fails, instead of a circle, an open line gets drawn.
- tested this by making the circle check less strict: then the order is right and no trip passes a wrong day. The energy falls from 0.92 to 0.39. (straight line is still a bit lower (0.31) in comparison).
- wrong order is partly to blame
- a small change in the question can break the method. 
- the low energy of the line on wording 2 doesn't mean that the line works well. It still skips the days in between. 

Side note: **Months fail partly for another reason.** On wording 2, the model starts with "It" in 70 of 84 questions ("It will be March"). Our method reads only the first word, so it doesn't see the month. If we put "It will be" at the start of the answer, the curve works again (0.39 against 1.39). 


## Result 3 · The energy can miss a wrong order

**Question:** if the curve connects the days in a wrong order, does the energy notice?

- **Right order:** Mon → Tue → Wed → Thu → Fri → Sat → Sun → back to Mon
- **Our wrong order, on purpose:** Mon → Fri → Wed → Tue → Thu → Sun → Sat → back to Mon

**What we did:** we steered from Monday to Thursday along both curves.

![One trip with the correct and with a wrong order](figures/5b_wrong-order-one-trip.png)

On the wrong curve, the model says Monday → **Saturday → Sunday** → Thursday. We see right away that this is wrong. **Does the energy see it, too?**

**The energy needs a ruler, and the ruler is also a curve through seven averages**. So someone has to say in which order the ruler connects the days, too. We tried both orders:

![The same trip, measured with two rulers](figures/5c_two-rulers.png)

A **trip** is 50 steering steps from one day to another. Each yellow dot is the model's output at one of these steps, not the point inside the model. The trip is the same in both pictures, only the grey ruler is different.
- **Left, the ruler has the same wrong order as the curve:** it also goes from Sunday straight to Thursday. The trip runs along the ruler, so the distances are small. Energy 0.32: **looks good, although the trip is wrong.**
- **Right, the ruler has the right order:** there is no direct way from Sunday to Thursday. The trip cuts through the middle, far away from the ruler. Energy 0.91: **the mistake is noticed.**

**The same for all 21 pairs of days** (average energy, lower is better):

| We steer along … | Ruler with the wrong order | Ruler with the right order |
|---|---|---|
| the curve with the **wrong** order | **0.39** (looks good) | **0.97** (looks bad) |
| the curve with the **right** order | 1.09 (looks bad) | 0.35 (looks good) |

- **Answer:** the energy only notices a wrong order if the ruler has the right order. If both have the same mistake, they fit together and the energy is low.
- **Why it matters:** without correct answers, nobody tells us the right order. Then a low energy alone doesn't prove that the curve is right. We also have to look at what the model says on the way.
- tested one wrong order, on weekdays only.

## Result 4 · The model's own answers are enough, if it is mostly right

**Question:** in step 2, we sorted the points by the correct answer. For many concepts nobody has such a list of answers. Can we do without it?

**What we did:** we sort by what the **model says**. Everything else in drawing the curve stays the same.

| Example: "What day is two days after Friday?", and the model wrongly says Monday | The point goes into the group … |
|---|---|
| Sorted by the correct answer | Sunday |
| Sorted by the model's own answer | Monday |

![Energy with correct and own answers](figures/6_own-answers.png)

*w0, w1, w2 = wordings 0, 1, 2. "92 % same" = for 92 % of the questions, both ways of sorting give the same group.*

- **Answer:** on wordings 0 and 1, the curve from the model's own answers (turquoise) has, on average, a lower energy than its straight line. It is not as good as the curve from the correct answers (blue).
- **On wording 2 the advantage is gone.** Only 67 to 77 % of the groups agree there. Points with wrong answers land in the wrong group, so the averages move away from their real place.
- **Why it matters:** this is a first step towards a method without correct answers, the goal of the thesis.
- **Limits:** where it works, the model is right about 90 % of the time, so both ways of sorting are nearly the same. The ruler still uses the correct answers. For weekdays, the straight line is better between neighbouring days.

*From: E36, E43, E46 (pairs of real days or months only). On wording 2, the order of the names was given to both curves.*

## Result 5 · The layer matters because of the circle check

**Question:** the paper steers at layer 28 and only says that a late layer makes sure that the shape is "fully computed". Does it work at other layers?

**What we did:** the same five steps at layers 24, 26 and 30 (weekdays, wording 0).

![Energy at four layers](figures/4_layer.png)

- **Answer:** layers 28 and 30 work, layers 24 and 26 don't.
- **Why not at layer 26?** Again the circle check: it says "no circle", so the program draws an open line. We made only this check less strict and changed nothing else. Then layer 26 works as well as layer 28 (0.31 against 0.32).
- **Why it matters:** the circle can already be used at layer 26, but one fixed number in the program (45 %) rejects it. The same check causes trouble in result 2.
- **Limits:** we chose the looser number after we had seen the result of the check. So it explains the failure, but it isn't a better setting. We didn't repeat layer 24.

*From: E27, E41, E26.*

---

# Part 3 · The rest

> [!info]- Smaller result A: a curve without any sorting ("free curve")
>
> **Question:** can we leave out the sorting completely and draw the curve through the middle of all points? "Free curve" is our own name: free of groups. The names of the months are put on it afterwards, where the model itself says them.
>
> ![Energy and right start and target for the free curve](figures/7_free-curve.png)
>
> - **Left:** with less smoothing, the free curve has a lower energy than the straight line.
> - **Right:** but only 68 % of its trips start and end at the right month. Without groups, two names can end up on the same place, for example March and April.
> - **What we learn:** a low energy isn't enough here either (as in result 3).
> - **Limits:** one case (months, wording 1), chosen because it looked best before. *From: E38, E40, E25.*
>

> [!info]- Smaller result B: would we also find a circle by chance?
>
> **Question:** if you search long enough, you can see a circle in any cloud of points. Is ours real?
>
> **What we did:** no sorting, no correct answers. A circle must (1) fit better than in 160 **untrained** models, which know nothing about days, and (2) have a real hole in the middle.
>
> ![Loop test for eight cases](figures/8_loop-test.png)
>
> - **How to read it:** grey = how well a circle fits in untrained models. Dot = our model. A dot to the right of the grey bar passes part 1. Filled = it passes both parts.
> - **Answer:** three of eight cases pass both parts: weekdays with wording 1, and months with wordings 0 and 1.
> - **Limits:** not passing doesn't mean that there is no circle. Weekdays with wording 0 fit well, but the hole isn't clear enough. *From: E21.*
>

## What we don't know yet
- Why the curve still loses on wording 2 when the order is right.
- Whether other wrong orders behave like the one we tested.
- Whether any of this holds for other models.
- How to notice **without correct answers** that a curve is wrong. This connects results 2, 3 and 4.

## Words

| Word | Meaning |
|---|---|
| **Token** | a piece of text, often one word |
| **Inner state** | the 4096 numbers the model has for one token after one layer |
| **Layer 28** | one of the 32 processing steps, near the end |
| **PCA** | finds the directions in which points differ most, so that we can draw them |
| **Average of a day** | the mean of all inner states with this answer |
| **Curve** | goes through the averages; we steer along it |
| **Straight line** | the direct way from one average to another; our comparison |
| **Steering** | replacing the inner state of the last token while the model is working |
| **Trip** | 50 steering steps from one day to another |
| **Ruler** | a curve through the model's normal answers; we measure with it |
| **Energy** | all distances to the ruler during a trip, added up; lower is better |
| **Circle check** | decides whether the program draws a closed circle or an open line |
| **Supervised** | uses the correct answers |

*Original, scripts and numbers: `Master_thesis/experiments/` (`FINDINGS_IN_PICTURES.md`, `figures/`).*
