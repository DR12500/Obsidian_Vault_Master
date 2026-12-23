# What we did and what we found, in pictures

*Last update: 2026-12-22. Model: Llama 3.1 8B, one seed. All pictures use our own saved results, except the sketch in step 1.*

**The question behind everything:** a language model knows that Tuesday lies between Monday and Wednesday. Is this order visible as a shape inside the model? And if we move along this shape, does the model's answer move through the days in the right order?

**What we found, in three sentences:**
1. Yes: the seven days lie on a circle inside the model, and moving along the circle takes the answer from day to day.
2. But this breaks easily: if we ask the same question in other words, it can fail.
3. And the paper's score doesn't always notice a mistake.

| | |
|---|---|
| **Part 1** | How the method works, in five steps, with one example: Monday → Thursday |
| **Part 2** | Our five main results |
| **Part 3** | Two smaller results, open questions, list of words |

---

# Part 1 · How the method works

## Step 1 · Where is the answer inside the model?

We ask: `Q: What day is two days after Monday? A:`

The text goes through 32 layers, one after another. After each layer, every word piece (**token**) has an **inner state**: a list of 4096 numbers. The model predicts the next word from the state of the **last token**, here the `:`. So late in the model, we expect the answer "Wednesday" to be in this one state.

![Reading and overwriting the last inner state](figures/A_read-and-overwrite.png)

We do two different things with this state:
- **Reading:** we ask many questions and copy the state each time. Nothing in the model changes.
- **Steering:** we ask one question and **replace** the state while the model is working. The question stays the same. The last layers then turn the *new* state into a word.

**How do we know that it is really there?** Because replacing it works: with the Friday point, the model says "Friday", although the question asks for Wednesday. We checked this for all 21 pairs of days in step 3: the most likely day at the start and at the end is always the one we put in.

> **In one sentence:** at layer 28, the finished answer is stored in the last token, so we can read it there and also overwrite it.

## Step 2 · From 49 questions to a curve

We ask all 49 combinations: 7 start days × 1 to 7 days later. That gives 49 inner states, so 49 points.

![From 49 points to seven averages and a curve](figures/B_from-questions-to-curve.png)

1. **Left:** each point is one question. A point has 4096 numbers, which nobody can draw. So we show only the two directions in which the points differ most (**PCA**). They hold about 31 % of all differences.
2. **Middle:** we sort the points by the **correct answer**. The seven blue points are the questions with the answer Thursday. They aren't in one place, because they also differ in start day and number.
3. **Right:** we take the average of each group. What the seven questions share is the answer, so the average stands for "Thursday". Then we draw a curve through the seven averages.

**What is surprising here:** nobody told the model or the method that the week is a circle. We only sorted the points into seven groups. The order Monday, Tuesday, … Sunday, Monday comes out by itself.

> **In one sentence:** each day is the average of its seven questions, and the seven averages lie on a circle in the right order.

*Good to know: before it draws, the program checks whether the points spread about equally far in both directions (difference below 45 %). If yes, it draws a closed circle. If not, it draws an open line. This **circle check** becomes important in results 2 and 5.*

## Step 3 · Steering: one trip from Monday to Thursday

Now we replace the state 50 times, in small steps from the Monday point to the Thursday point. There are two ways to get there:
- **along the curve,** past the Tuesday and Wednesday points,
- **along the straight line,** the shortest way through the middle of the circle.

At each step we look at the model's answer. It isn't one word, but a probability for every word.

![The model's answers during one trip](figures/C_one-trip.png)

**How to read it:** from left to right are the 50 steps. Each row is one possible answer. Dark means that the model gives it a high probability.

- **Along the curve:** the answer goes Monday → Tuesday → Wednesday → Thursday, like stairs.
- **Along the straight line:** Monday fades out and Thursday fades in. Tuesday and Wednesday never come. In the middle, the model doesn't know what to say: Monday 23 %, Thursday 18 %, and 37 % for words that are no day at all.

**This is not one lucky example.** 14 of the 21 pairs of days have at least one day in between. Along the curve, all days in between come up as the most likely day in **14 of 14** pairs, along the straight line in **1 of 14**.

> **In one sentence:** both ways arrive at Thursday, but only the curve passes Tuesday and Wednesday.

## Step 4 · Two curves: one to steer, one to measure

We want a number for "these answers are normal" or "these answers are strange". For that, we need something to compare with. So there is a **second curve**.

![The curve inside the model and the ruler](figures/D_two-curves.png)

| | Left: the curve | Right: the **ruler** (grey) |
|---|---|---|
| **One point is** | an inner state | an answer: the probabilities for the seven days and "other words" |
| **Built from** | the averages of the 49 inner states | the averages of the 49 **normal** answers, without steering |
| **We use it to** | steer | measure |

On the right, each coloured dot is the model's answer at one of the 50 steps. The blue dots stay close to the ruler. The orange dots cut through the middle, where the model never is when we leave it alone.

> **In one sentence:** the ruler is a curve through the model's normal answers, and it shows us what "normal" looks like.

## Step 5 · The energy: how far from normal?

At each step, we measure the distance from the model's answer to the nearest place on the ruler. We add up all 50 distances. The sum is the **energy**. **Lower is better.**

![The energy of one trip](figures/E_energy-of-one-trip.png)

- **Along the curve:** the distance stays small all the time. Sum: **0.47**.
- **Along the straight line:** the distance is large in the middle of the trip, exactly where the model didn't know what to say in step 3. Sum: **1.49**.

This is one trip. The energies in part 2 are averages over many trips.

> **In one sentence:** the energy adds up how far the model's answers are from normal answers during the trip.

> [!info]- More detail: the distance, and a stricter energy
>
> - **The distance** compares two lists of probabilities (Bhattacharyya distance). It is 0 if they are the same, and it grows the less they overlap.
> - **What the energy can't see:** it only asks "is this *a* normal answer?", not "is it the *right* one now?". If the model says Sunday halfway between Monday and Thursday, the energy is still low, because Sunday is a normal answer.
> - **The stricter energy** (causalab calls it "geodesic") measures the distance to the place where the trip *should* be at this step. It would notice the Sunday.
> - We repeat each trip with 16 different questions and take the average.
>

---

# Part 2 · Our results

**Colours in all charts:** blue = along the curve, orange = along the straight line. The thin black lines show the uncertainty (standard error). The trips share days, so it is only a rough guide.

## Result 1 · We get the same result as the paper

**Question:** Wurgaft et al. (2026) say that steering along the curve gives more normal answers than the straight line. Do we get this, too?

**What we did:** all five steps above, for weekdays, months, letters and ages.

![Energy on four tasks, ours and the paper's](figures/2_paper-reproduced.png)

- **Answer:** yes. On all four tasks the curve has a much lower energy, and our bars are very close to the paper's values (white diamonds).
- **Why it matters:** our setup works. If something fails later, it isn't because we built the method wrong.
- **Limits:** the energies match closely, but not every score does. For weekdays, the score called pullback R² is 0.72 here and 0.77 in the paper.

> [!question]- Likely question: isn't it obvious that the curve wins, if the ruler is built in the same way?
>
> Partly, and this is a real weak point. The curve and the ruler use the same questions and the same groups. Two things speak for a real effect:
> - The curve is drawn through inner states, the ruler through answers. That a movement along one gives a movement along the other isn't built in.
> - Step 3 doesn't use the ruler at all, and it shows the same difference (14 of 14 against 1 of 14).
>
> A cleaner test would build the curve and the ruler from different halves of the questions. We haven't done this yet.

*From: E26, E11, E19. Each task has its own scale. Weekdays: the 21 pairs of days.*

## Result 2 · With another wording, it can fail

**Question:** does it still work if we ask the same thing in other words?

**What we did:** the same five steps, but with three wordings.

| Wording | Example |
|---|---|
| 0 (the paper's) | What day is two days after Monday? |
| 1 | What day comes two days after Monday? |
| 2 | If today is Monday, what day will it be in two days? |

![Energy for three wordings](figures/3_wording.png)

- **Answer:** wordings 0 and 1 work. On wording 2, the straight line has the lower energy.

**What goes wrong for weekdays?** Here is the trip Monday → Thursday again, now on wording 2:

![One trip on wording 2](figures/3b_wording2-one-trip.png)

- **Along the curve,** the most likely day goes Monday → Tuesday → **Sunday** → Wednesday → **Saturday** → Thursday. The order is wrong. This happens in 15 of 21 pairs.
- **The last row is dark:** about two thirds of the probability is on words that are no day. The model often doesn't answer with a day directly.

**Where does the wrong order come from?** From the circle check in step 2. The averages still lie in the right order, but the circle is flat:

![Weekday averages for wordings 0 and 2](figures/1_circle-inside-the-model.png)

The check says "no circle", so the program draws an open line, and the days get mixed up. We tested this by making the check less strict: then the order is right and no trip passes a wrong day. The energy falls from 0.92 to 0.39. **But the straight line is still a bit lower (0.31).** So the wrong order is only part of the problem. We don't know the rest yet.

- **Why it matters:** a small change in the question can break the method. Whoever uses the method on a new question can't be sure that it works.
- **Limits:** the low energy of the line on wording 2 doesn't mean that the line works well. It still skips the days in between. All energies are low there, because the normal answers are all similar (mostly other words).

> [!question]- Likely questions: is it the same for months? Did you try to fix it?
>
> - **Months fail for another reason, at least partly.** On wording 2, the model starts with "It" in 70 of 84 questions ("It will be March"). Our method reads only the first word, so it doesn't see the month. If we put "It will be" at the start of the answer, the curve works again (0.39 against 1.39). But this also repaired the order of the months, so we can't separate the two.
> - **Weekdays, order given:** if we give the program the right order, the curve wins clearly (0.08 against 0.31). But this setting also changes the spacing and the scale, so it doesn't prove that the order was the reason.
> - **Our guess for the rest:** the days are unevenly spaced on the flat circle. Trips across the two big gaps have the high energies. We saw this only afterwards and haven't tested it.

*From: E26, E11, E25, E23, E24, E30, E45. This chart uses all 50 trips (29 of them start or end between two days), so the weekday line has 1.40 here and 0.92 in result 1.*

## Result 3 · The energy can miss a wrong order

**Question:** if the days are in a wrong order on the curve, does the energy notice?

**What we did:** we put the days on the curve in a wrong order on purpose. Everything else stays the same. This is what the trip Monday → Thursday looks like:

![One trip with the correct and with a wrong order](figures/5b_wrong-order-one-trip.png)

Every step gives a clear answer, but the trip goes Monday → **Saturday → Sunday** → Thursday. We can see that this is wrong. Does the energy see it, too?

![Energy with a wrong and a correct ruler](figures/5_wrong-order.png)

- **Left:** in this run, the ruler gets its order from the same list as the curve. So it has **the same wrong order**. The wrong curve looks good (0.39), and the correct curve looks bad (1.09).
- **Right:** now we use a ruler with the correct order. The wrong curve gets 0.97 and is no better than the straight line. The correct curve gets 0.35.
- **Answer:** only if the ruler has the right order. The energy measures whether curve and ruler **fit together**, not whether the order is **right**.
- **Example:** if you measure a table with a tape that has a printing mistake, and your friend builds a shelf with the same tape, everything fits. Both are still wrong.
- **Why it matters:** if we want to find the curve *without* correct answers, nobody tells us the right order. Then a low energy alone proves nothing. We also have to look at the trip itself.
- **Limits:** we tested one wrong order, on weekdays only.

*From: E26, E34 (21 pairs of days). For this test, we used the setting in which the order is given as a list. In the default setting for weekdays, the order comes from the circle itself.*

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
