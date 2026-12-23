# What we did and what we found, in pictures

**The question behind everything:** a language model knows that Tuesday lies between Monday and Wednesday. Is this order visible as a shape inside the model? And if we move along this shape, does the model's answer move through the days in the right order?

*Model: Llama 3.1 8B, one seed.*

**What we found, so far:**
1. The seven days lie on a circle inside the model, and moving along the circle takes the answer from day to day.
2. However, if we ask the same question in other words, it can fail.
3. The paper's score doesn't always notice a mistake.

# Part 1 How the method works

## Step 1 Where is the answer inside the model?

Q: What day is two days after Monday? 

A:
- text goes through 32 layers
- After each layer, every token has an inner state, a list of 4096 numbers
- the model predicts the next word from the state of the **last token**, here the `:`
	- we expect the answer "Wednesday" to be stored in this state

We do two different things with this state:
- **Reading:** we ask many questions and copy the state each time. During this, nothing in the model changes.
- **Steering:** we ask one question and **replace** the state while the model is working. The question stays the same. The last layers then turn the *new* state into a word.

**How do we know that the answer is really at the last state?** 
- steering at layer 28 successfully replaces the answer: if we put in the Friday point, the model says "Friday", although the question asks for Wednesday. 

## Step 2 From 49 questions to a curve

We ask all 49 combinations: 7 start days × 1 to 7 days later. That gives 49 inner states, so 49 points.

![From 49 points to seven averages and a curve](figures/B_from-questions-to-curve.png)

1. **Left:** each point is one question. A point has 4096 numbers, which nobody can draw. So we show only the two directions in which the points differ most by using **PCA**. 
2. **Middle:** we sort the points by the **correct answer**. The seven blue points are the questions with the answer Thursday. They aren't all in one place.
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
- **Along the straight line:** Monday fades out and Thursday fades in. Tuesday and Wednesday never come. In the middle, the model is unsure: 37 % goes to words that are no day.

## Step 4 Scoring

**We steer inside the model at layer 28, and we measure at the output.** For each of the 50 steps, we replace the inner state, the remaining layers turn it into an output, and we measure this output.

At every step, we measure the distance from the model's output to a normal output (0 = exactly normal).

![The curve inside the model and the ruler](figures/D_two-curves.png)

The grey curve on the right is the **ruler**. It goes through the averages of the model's normal outputs, so it shows what "normal" looks like.

On the right, each coloured dot is the model's output at one of the 50 steps. The blue dots stay close to the ruler. The orange dots cut through the middle, where none of the 49 normal outputs is.

## Step 5 · The energy: how far from normal?

At each step, we measure the distance from the model's answer to the nearest place on the ruler. We add up all 50 distances. The sum is the **energy**. **Lower is better.**

![The energy of one trip](figures/E_energy-of-one-trip.png)

- **Along the curve:** the distance stays small all the time. Sum: **0.47**.
- **Along the straight line:** the distance is large in the middle of the trip, exactly where the model is unsure in step 3. Sum: **1.49**.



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

**Answer:** wordings 0 and 1 work. On wording 2, the straight line has the lower energy.

*This chart uses all 50 trips (29 of them start or end between two days). Result 1 uses only the 21 trips from one day to another. So the weekday line has 1.40 here and 0.92 there.*

**What goes wrong for weekdays?** Here is the trip Monday → Thursday again, now on wording 2:

![One trip on wording 2](figures/3b_wording2-one-trip.png)

- **Along the curve,** the most likely day goes Monday → Tuesday → **Sunday** → Wednesday → **Saturday** → Thursday. The order is wrong. This happens in 15 of 21 pairs.
- **The last row is dark:** about two thirds of the probability is on words that are no day. The model often doesn't answer with a day directly.

**Where does the wrong order come from?** Causalab runs a **circle check**: do the points spread about equally far in both directions? Only then it draws a closed circle. The averages still lie in the right order, but the circle is flat:

![Weekday averages for wordings 0 and 2](figures/1_circle-inside-the-model.png)

- Since the circle check fails, an open curve gets drawn instead of a circle. It sorts the days along one direction only, so the order gets mixed up.
- tested this by making the circle check less strict: then the order is right and no trip passes a wrong day. The energy falls from 0.92 to 0.39. (straight line is still a bit lower (0.31) in comparison).
- so the right order alone is not enough. What else matters is still open
- a small change in the question can break the method. 
- the low energy of the line on wording 2 doesn't mean that the line works well. It still skips the days in between. 

Side note: **Months fail partly for another reason.** On wording 2, the model starts with "It" in 70 of 84 questions ("It will be March"). Our method reads only the first word, so it doesn't see the month. If we put "It will be" at the start of the answer, the curve works again (0.39 against 1.39). But this also repaired the order of the months, so we can't separate the two.


## Result 3 · The energy can miss a wrong order

**Question:** if the curve connects the days in a wrong order, does the energy notice?

- **Right order:** Mon → Tue → Wed → Thu → Fri → Sat → Sun → back to Mon
- **Our wrong order, on purpose:** Mon → Fri → Wed → Tue → Thu → Sun → Sat → back to Mon

**What we did:** we steered from Monday to Thursday along both curves.

![One trip with the correct and with a wrong order](figures/5b_wrong-order-one-trip.png)

On the wrong curve, the model says Monday → **Saturday → Sunday** → Thursday. We see right away that this is wrong. **Does the energy see it, too?**

**The energy needs a ruler, and the ruler is also a curve through seven averages**. So someone has to say in which order the ruler connects the days, too. We tried both orders:

![The same trip, measured with two rulers](figures/5c_two-rulers.png)

The trip is the same in both pictures, only the grey ruler is different.

**Result:** if the curve and the ruler have the same wrong order, the energy is low and the mistake goes unnoticed (left, 0.32). With the right ruler, it is noticed (right, 0.91).


- **Why it matters:** without correct answers (labels), nobody tells us the right order. Then a low energy alone doesn't prove that the curve is right. 
- **Side note:** tested one wrong order, on weekdays only.

## Result 4 · The model's own answers are enough, if it is mostly right

**Question:** in step 2, we sorted the points by the correct answer. For many concepts nobody has such a list of answers. Can we do without it?

**What we did:** we sort by the **model's own output** instead of the correct answer: each question goes into the group of the day (or month) that gets the highest probability in the output, without steering. Everything else in drawing the curve stays the same.

| Example: "What day is two days after Friday?", and the model wrongly says Monday | The point goes into the group … |
|---|---|
| Sorted by the correct answer | Sunday |
| Sorted by the model's own answer | Monday |

![Energy with correct and own answers](figures/6_own-answers.png)

*w0, w1, w2 = wordings 0, 1, 2. "92 % same" = for 92 % of the questions, both ways of sorting give the same group.*

- **Answer:** on wordings 0 and 1, the curve from the model's own answers (turquoise) has, on average, a lower energy than its straight line. It is not as good as the curve from the correct answers (blue).
- **On wording 2 the advantage is gone.** There, both ways of sorting agree for only 67 to 77 % of the questions. Points with wrong answers land in the wrong group, so the averages move away from their real place.
- **Limits:** where it works, the model is right about 90 % of the time, so both ways of sorting are nearly the same. The ruler still uses the correct answers.

## Result 5 · The layer matters because of the circle check

**Question:** the paper steers at layer 28 and only says that a late layer makes sure that the shape is "fully computed". Does it work at other layers?

**What we did:** the same five steps at layers 24, 26 and 30 (weekdays, wording 0).

![Energy at four layers](figures/4_layer.png)

- **Answer:** layers 28 and 30 work, layers 24 and 26 don't.
- The circle check fails at earlier layers
- making the check less strict results in layer 26 working as well as layer 28 (0.31 against 0.32).


# Open questions

- Why does the curve still lose on wording 2 when the order is right?
- Do other wrong orders behave like the one we tested?
- Does any of this hold for other models?
- **When does manifold steering fail, and can we notice it without knowing the correct answers?**
