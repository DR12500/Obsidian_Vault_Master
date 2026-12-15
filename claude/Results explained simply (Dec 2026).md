# Results explained simply: 25 Nov to 14 Dec 2026

*Written by Claude on 2026-12-14. This note explains the ideas. The numbers for the slides are in [[Fact sheet - meeting 2026-12-16]].*

## In three sentences
1. We tested the paper's method with other question wordings: it works when the model answers with the day or month right away.
2. We can now replace one step of the method at a time, which we need for the whole thesis.
3. We gave the method a **wrong weekday order**, and the usual scores hardly changed. So these scores can't tell us whether an order is right.

---

## The basics you need

**What the method does.** We ask Llama: "What day is two days after Monday?" Inside the model, the answers Monday to Sunday lie roughly on a circle. The method:
1. groups the prompts by their correct answer and takes the average of each group → 7 points, one per day
2. draws a curve through the 7 points
3. **steers**: it moves the model's inner state from one day to another and looks at what the model answers on the way

**Two ways to steer**
- **Curve:** along the circle, Monday → Tuesday → Wednesday.
- **Line:** straight from start to end, through the middle of the circle.

**Three scores**

| Score | Question it answers | Good value |
|---|---|---|
| **Energy** (E_BC) | How far do the answers move away from the model's normal answers while we steer? | **low** = more natural |
| **Isometry** | Do distances inside the model match distances between its answers? | close to 1 |
| **Pullback R²** | If we ask for a certain path of answers, does the path inside the model follow the curve? | close to 1 |

The paper's claim is: **steering along the curve is more natural than steering along the line.** In numbers: the curve has the *lower* energy (weekdays in the paper: 0.34 vs. 0.93).

---

## Result 1: the scores barely notice a wrong order (E26)

**What we did.** The curve must connect the days in some order. We ran the method twice: once with the correct order, and once with the days in a random, wrong order.

- Correct: Monday → Tuesday → Wednesday → Thursday → Friday → Saturday → Sunday
- Wrong: Friday → Wednesday → Tuesday → Thursday → Sunday → Saturday → Monday

**Important:** this needed a special setting. Normally, for weekdays and months, the paper's method takes the order from the angle of the 7 (or 12) points on the circle, not from the labels. In that normal setting, our shuffle changed nothing at all. The table shows the special setting, where the order comes from the labels.

**What we expected.** The wrong order should give clearly worse scores.

**What happened.**

| Weekdays | Correct order | Wrong order |
|---|---|---|
| Energy, curve (low = natural) | 0.35 | 0.39 |
| Energy, line (low = natural) | 1.39 | 1.26 |
| Isometry, curve | 1.00 | 1.00 |
| Pullback R², curve | 0.68 | 0.88 |

The curve still looks good, although the order is wrong.

**Why? (likely, not proven)** The method draws two curves: one inside the model and one for its answers. Both got the **same** wrong order. The scores mostly check whether the two curves match each other, and they still do.

*Picture:* two maps have the same mistake. If you only compare them with each other, they agree perfectly. You find the mistake only by comparing a map with the real city.

**Why this matters for the thesis.** In January we want to find the order *without labels*. If our method finds a wrong order, these scores may still look fine. So we must also compare the found order **directly** with the true order.

**How sure are we?** Preliminary: one wrong order, weekdays only. Next: 2 or 3 more wrong orders (decided on 16 Dec).

---

## Result 2: the method depends on the wording (E23 to E25)

**What we did.** The paper asks every question in one wording. We ran the same method with two others.

| Wording | Example |
|---|---|
| 0 (paper) | What day **is** two days after Monday? |
| 1 | What day **comes** two days after Monday? |
| 2 | If today is Monday, what day will it be in two days? |

**What happened.** Energy, low = natural. The better one is bold.

| | Wording 0: curve / line | Wording 1: curve / line | Wording 2: curve / line |
|---|---|---|---|
| Weekdays | **0.33** / 1.40 | **0.35** / 1.15 | 0.92 / **0.32** |
| Months | **0.37** / 1.08 | **0.64** / 1.33 | 6.40 / **0.34** |

On wordings 0 and 1 the curve wins, as in the paper. On wording 2 it loses.

**Why, for months.** The method looks only at the **first word** of the answer. On wording 2 the model usually starts with "**It** will be …", so the method reads "It" instead of a month. When we put "It will be" at the end of the question, the model answers with the month right away, and the curve wins again (0.39 / 1.39).

**New on 15 Dec (E29): the curve has the wrong order on wording 2.** It visits the days as Friday, Thursday, Saturday, Wednesday, Sunday, Tuesday, Monday, and the months are mixed up too. So steering "along the curve" passes wrong days. This is the likely reason why the curve loses, for weekdays and partly for months.

**How sure are we?** The first-word problem is solid for months. The wrong order is measured; that it makes the curve lose still needs a test.

---

## Result 3: we can now replace single steps (E26)

**What we did.** We wrote a small program around the paper's code. It can replace **one** step and leave the rest unchanged. To test it, we ran it without replacing anything.

**What happened.** It gives practically the same numbers as before: weekdays 0.32 / 1.40 (before 0.33 / 1.40), months 0.33 / 1.08 (before 0.37 / 1.08).

**Why this matters.** The thesis compares each step *with* labels and *without* labels. That is only fair if everything else stays the same.

---

## What we don't have yet
- **Only a first small result without labels** (E28, 14 Dec): Isomap and diffusion maps find the order about equally well, and simple PCA does too. Wording 2 is still unsolved. See [[Fact sheet - meeting 2026-12-16]], slide 5. The main work starts in January.
- **The layer check** (E27: does it matter that we always use layer 28?) is waiting for a GPU.

## The story for Wednesday
> The paper's method also works with another wording, as long as the model gives its answer right away. We can now replace its steps one by one. But the usual scores don't show whether the order is right, so we need an extra check before we look for the order without labels.

*Details: experiments E23 to E26 in `~/Master_thesis/experiments/`; all results: [[Thesis findings]].*
