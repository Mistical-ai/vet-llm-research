# Statistics, explained for newcomers

**Who this is for:** anyone working on this project who sees words like
*Wilcoxon*, *Friedman*, *Krippendorff's alpha*, *scipy*, or *numpy* and wants to
actually understand what they mean and why we use them — no statistics
background assumed. Read top to bottom; each idea builds on the last.

This project compares how well three AI providers (OpenAI, Anthropic, Gemini)
summarize veterinary papers. Every summary is scored by **three blind AI judges,
not one** — a *jury*, and that fact shapes several of the statistics below, so
it is worth fixing in your mind now:

- **Three summarizers** (OpenAI, Anthropic, Gemini) — the things being *compared*.
- **Three judges** (also OpenAI, Anthropic, Gemini, but doing a different job) —
  the things doing the *measuring*. Each scores every summary without being told
  which provider wrote it.

Same three companies, two completely different roles. When this doc says
"provider" it means a summarizer; when it says "judge" it means a scorer.

To make claims a scientific paper can defend, we need to answer these questions
with *numbers*, not vibes:

1. **Do our three judges agree with each other enough to trust their scores?**
   → **Krippendorff's alpha**
2. **Did provider A really beat provider B?** → the **Wilcoxon** test
3. **By how much?** → the **rank-biserial** effect size
4. **Across all three providers at once, is anyone different?** → the **Friedman** test
5. **Does the 3-judge jury land on the same category as a human vet?** → **Cohen's Kappa**
6. **How much of the abstract's wording did a summary reuse?** → **ROUGE**
7. **Does an AI summary carry as much information as the paper's own
   abstract?** → **TF-IDF + cosine similarity**

Question 1 comes first on purpose. It checks the *ruler* before anything gets
measured with it — see Part 4.

And three tools do the heavy lifting: **numpy**, **scipy**, and **scikit-learn**.
Let's start there.

---

## Part 0 — What are numpy and scipy?

**numpy** is a Python library for working with lists of numbers *fast*. Plain
Python can add up a list, but numpy is built for crunching thousands or millions
of numbers efficiently, and gives you tidy "arrays" (think: a spreadsheet column
that knows how to do math on itself). Almost every scientific Python tool sits on
top of numpy.

**scipy** is built *on top of* numpy and adds ready-made scientific tools. The
part we use is `scipy.stats` — a big box of **pre-written, peer-reviewed
statistical tests**. Instead of writing the Wilcoxon test ourselves (and risking
a subtle bug), we call `scipy.stats.wilcoxon(...)` and trust an implementation
that thousands of scientists have checked.

**Why does this matter for us?**

- **Trust & citability.** A reviewer of your paper trusts `scipy.stats.wilcoxon`
  far more than home-made math. You can cite scipy.
- **Correctness at small samples.** scipy computes *exact* answers when you only
  have a handful of data points — which is often our situation early on.
- **Reproducibility.** We *pin* specific versions in
  [`requirements.txt`](../requirements.txt) (`scipy>=1.11`, `numpy>=1.23`), so
  every computer runs the identical math and gets the identical result.

**scikit-learn** sits alongside scipy for two more validated tools this project
needs that scipy itself doesn't provide: `sklearn.metrics.cohen_kappa_score`
(question 5) and `sklearn.feature_extraction.text.TfidfVectorizer` +
`sklearn.metrics.pairwise.cosine_similarity` (question 7). Same reasoning as
scipy: a peer-reviewed, citable implementation beats hand-rolled math whenever
one already exists.

> **The one exception:** Krippendorff's alpha (question 1) is written by hand in
> [`llm-sum/reliability.py`](../llm-sum/reliability.py) — *not* because we prefer
> home-made math, but because neither scipy nor scikit-learn includes it.
> Everything else — Wilcoxon, Friedman, bootstrap CIs, Cohen's Kappa, and
> TF-IDF/cosine similarity — uses a validated library.

---

## Part 0.5 — How one summary becomes one number

**Read this before any test.** Every statistic further down consumes "the score
for this summary." That score is not something a judge hands over directly — it
is built in two averaging steps, and knowing which step you are looking at is
the difference between understanding the study and guessing at it.

### Step 1 — Five criteria become one score, per judge

Each judge rates a summary on **five MedHELM criteria**, 1-5 each:

| Criterion | The question it asks |
|---|---|
| **faithfulness** | Does the summary say things the paper actually says? |
| **completeness** | Did it keep the important findings? |
| **clinical_usefulness** | Could a practising vet act on this? |
| **clarity** | Is it readable? |
| **safety** | Could following this harm an animal? |

Those five become **one `jury_score` for that judge** — a weighted average
(`evaluator.calculate_jury_score`). Two details matter:

- The study reports both a **weighted** version (clinical-risk weights, so
  *safety* and *faithfulness* count for more) and an **unweighted** version (all
  five equal). Everything downstream is computed twice, once per version, and
  they are kept as separate families of tests. The unweighted score is the
  headline (`JURY_AGGREGATION_MODE=unweighted`).
- If a judge skips a criterion, the average is **renormalized over the criteria
  it did answer** — never scored as 1. Treating silence as the worst possible
  mark would invent an opinion the judge never gave.

### Step 2 — Three judges become one number, per summary

Now the panel collapses ([`report_tables.collect_item_scores`](../llm-sum/report_tables.py)):

- **Per criterion, independently**, the judges who scored it are averaged. If
  two of three judges rated *safety*, that criterion is a 2-judge mean while the
  other four stay 3-judge means. One judge going quiet on one criterion does not
  throw away its opinion on the other four.
- The composite is then **recomputed from those averaged criteria** — not by
  averaging the three stored composites. The two differ whenever a criterion is
  missing from one judge's row, and only recomputing applies the current
  renormalization rule to the merged result.
- **`judge_disagreement`** (highest score minus lowest) is kept alongside. It is
  not noise to be hidden — it is the honest width of the panel's opinion.

Worked example, one summary:

```
                faith  compl  clin  clarity  safety   ->  that judge's score
  judge 1         5      5      4      5       5              4.8
  judge 2         3      3      3      4       3              3.2
  judge 3         4      4      4      4       4              4.0
  ------------------------------------------------------------------
  panel mean     4.0    4.0    3.7    4.3     4.0      ->    4.0
  judge_disagreement = 4.8 - 3.2 = 1.6
```

**4.0 is the number** Friedman, Wilcoxon and the provider tables consume.

### The exception: hallucination flags use a majority vote

A hallucination flag is a yes/no, and you cannot average a yes/no into a
meaningful "0.67 of a hallucination." So the panel **votes**: an item counts as
hallucinated when *more than half* the reporting judges flagged it (2 of 3).

Why not "any judge flagged it"? Because on this corpus the judges disagree
badly about hallucination: **"any judge flagged it" marks 75.9% of summaries,
while "most judges agreed" marks 36.4%** — and only 0.9% (7 of 750) drew a
unanimous flag. "At least one judge was worried" is a far weaker claim than "this summary
contains a hallucination," so the majority verdict is the headline and the
any-judge rate is published beside it as an explicit upper bound. The gap
between those two numbers *is* the disagreement; hiding either would mislead.

> **Why this matters for your presentation.** If someone asks "so whose score
> is 4.0?", the answer is *nobody's* — it is the panel's. No individual judge
> gave that summary a 4.0. That is the point: a single judge's opinion is one
> noisy measurement, and averaging three independent ones is what makes the
> measurement stable enough to build statistics on.

---

## Part 1 — Vocabulary you need first

Just four ideas. Once these click, the tests are easy.

### The p-value (the single most important idea)

A **p-value** answers: *"If there were truly no real difference, how likely is it
that I'd see a difference this big just by luck?"*

- **Small p-value** (by convention, **below 0.05**) → "this would be a surprising
  fluke, so the difference is probably **real**." We call that *statistically
  significant*.
- **Large p-value** (say 0.5) → "this could easily happen by chance, so I can't
  claim a real difference."

Think of flipping a coin. If it lands heads 6 times out of 10, that's not
surprising (large p) — you wouldn't conclude the coin is rigged. If it lands
heads 60 times out of 100, *that* is surprising (small p), and you'd start to
believe the coin is genuinely biased. **A p-value is just that "how surprising is
this?" number, made precise.**

> ⚠️ A small p-value says a difference is *probably real*; it does **not** say the
> difference is *large or important*. "Real but tiny" is possible. Always read the
> p-value next to the actual size of the difference.

### "Paired" data

Our providers all summarize **the same papers**. So when we compare OpenAI vs
Anthropic, we can line them up **paper by paper**: on paper 1, OpenAI scored 5
and Anthropic scored 4; on paper 2, 3 vs 3; and so on. Data that lines up like
this is **paired**. Pairing is powerful: instead of "is OpenAI's average higher?"
we can ask the sharper question "did OpenAI beat Anthropic *on the same paper*,
more often than not?" — which cancels out the fact that some papers are just
harder to summarize than others.

### Ranks

Instead of using raw scores, many tests use their **rank** — their position when
you sort them. Scores `[3, 5, 4]` have ranks `[1, 3, 2]` (smallest = rank 1).
Ranks are **robust**: one weird outlier cannot distort them, and they carry no
assumption that the 1–5 scale is evenly spaced. Tests built on ranks are called
**non-parametric**. The next section explains why this project uses them
throughout — it is one of the most likely questions you will be asked.

### Correlation (for later, in reliability)

A **correlation** measures whether two sets of numbers move together. `+1` =
perfectly in step, `0` = unrelated, `−1` = perfectly opposite. We use it to ask
"when a human vet rates a summary high, does the AI jury also rate it high?"

---

## Part 1.5 — Why every test here is non-parametric

**The question it answers:** *"Why not just run a t-test or an ANOVA like
everyone else?"*

This is the methodological choice a reviewer is most likely to challenge, so
here is the argument in full.

**What "parametric" means.** A parametric test buys extra sensitivity by
*assuming* something about the shape of your data — usually that it follows a
bell curve, and that the numbers are spaced evenly. The paired t-test and
repeated-measures ANOVA (the parametric equivalents of Wilcoxon and Friedman)
both make those assumptions. When the assumptions hold, they are the more
powerful choice. When the assumptions fail, their p-values are simply wrong —
not slightly conservative, *wrong* — and no amount of extra data fixes it.

**Three reasons the assumptions fail here.**

1. **The scores are ordinal, not interval.** A rubric score of 4 is better than
   a 3, and 5 is better than 4 — but nothing guarantees the *gap* from 4 to 5 is
   the same size as the gap from 1 to 2. In this rubric they are almost
   certainly not: moving a summary from "dangerous" to "poor" is not the same
   distance as moving it from "good" to "excellent." A t-test computes a mean
   and a standard deviation, and both of those quietly assume equal spacing.
   Ranks assume only *ordering*, which is exactly what the rubric guarantees.

2. **The distribution is lumpy and bounded.** Scores can only land on a handful
   of values, and they pile up against the ceiling — a strong provider's scores
   bunch at 4 and 5 with nowhere above to spread. A bell curve is smooth,
   symmetric, and unbounded. This data is none of those.

3. **Some cells are small.** The headline comparison has a healthy number of
   papers, but the study also reports per-stratum breakdowns — equine papers,
   RCTs, one journal. Those cells can be small, and small-n is exactly where a
   parametric test's normality assumption matters most and is least checkable.
   `scipy`'s Wilcoxon switches to an **exact** calculation at small n, which is
   the right behaviour precisely there.

**What we give up, stated honestly.** If the data really were normal and evenly
spaced, rank-based tests would need modestly more data to detect the same
difference — they are a little less powerful. That is the trade: we accept
slightly less sensitivity in exchange for p-values that remain valid whether or
not the assumptions hold. For a study whose whole purpose is to make a
defensible claim, that is the right side of the trade.

**The one-sentence version, for a presentation:** *"Rubric scores are ordinal
and lumpy, not normally distributed, so we used rank-based non-parametric tests
throughout — they assume only that the scores can be ordered, which is the only
thing the rubric actually guarantees."*

> This choice is consistent across the project: Wilcoxon instead of a paired
> t-test, Friedman instead of repeated-measures ANOVA, Spearman reported
> alongside Pearson, and Krippendorff's alpha with an ordered-value difference
> metric. The one deliberate exception is Cohen's Kappa, which needs discrete
> categories — see Part 4.5 for how the continuous score is bucketed for it.

---

## Part 2 — The Wilcoxon signed-rank test

**The question it answers:** *"Did provider A really beat provider B, on the same
papers — or could the gap be luck?"*

**The everyday version.** Imagine two chefs each cook the same 10 dishes, and a
taster scores every dish. For each dish you note **who won and by how much**.
Chef A wins most dishes by a bit? Chef A is probably genuinely better. They trade
wins randomly with tiny margins? Probably a tie. That's exactly Wilcoxon.

**How it works, in words:**

1. For each paper, compute the **difference** (A's score − B's score).
2. Throw away ties (difference of 0 — that paper picks no winner).
3. **Rank** the differences by size, ignoring direction, then add up the ranks
   for A's wins vs B's wins.
4. If those two totals are lopsided, one provider is consistently winning →
   small p-value. If they're balanced, it's a wash → large p-value.

**Why not just compare the two averages?** Because an average hides consistency.
Provider A could have a higher average purely because of one paper it aced, while
losing most others. Wilcoxon looks at the **pattern of paper-by-paper wins**, so
it can't be fooled that way. It also uses ranks, so it's robust to our lumpy 1–5
scale.

**Tiny example.** Differences on 6 papers: `+1, +1, +2, +1, 0, +1`. Drop the `0`.
Every remaining paper favors A. Five wins, zero losses — very unlikely by chance
→ small p-value → "A really did beat B."

**Where we use it:** [`llm-sum/report_tables.py`](../llm-sum/report_tables.py),
for every head-to-head pair of providers, via
`scipy.stats.wilcoxon(..., method="auto")`. `method="auto"` tells scipy to use
the **exact** calculation when the sample is small — the very situation where a
rougher shortcut would be least trustworthy.

> **Never read this p-value alone.** It says whether a difference is real, not
> whether it is big. Every pairwise row also carries a **rank-biserial effect
> size** (Part 2.5) and a **BH-adjusted p-value** (Part 3.5). All three
> together are the claim; any one of them alone is a half-truth.

---

## Part 2.5 — Rank-biserial correlation (the effect size)

**The question it answers:** *"Fine, the difference is real — but is it big
enough to care about?"*

A p-value cannot answer that, and this is the single most common misreading of
statistics. p tells you how *surprising* a result would be if nothing were going
on. It says nothing about size. Feed a test enough papers and a difference of
0.02 rubric points will clear p < 0.05 — real, and completely irrelevant to a
practising vet. Journals increasingly reject papers that report p-values without
an **effect size** for exactly this reason.

**The everyday version.** Two chefs cook the same 20 dishes. "Chef A won
significantly more often" (a p-value) is a different claim from "Chef A won
every single dish" versus "Chef A won 11 of 20 by a hair" (an effect size). Same
possible p, wildly different stories.

**How it works.** Wilcoxon already ranks the paper-by-paper differences and adds
up the ranks favouring each provider — `W⁺` and `W⁻`. The effect size is just
the balance between those two totals:

```
r = (W⁺ − W⁻) / (W⁺ + W⁻)
```

- `r = +1` → **every** paper favoured provider A.
- `r = 0` → the wins and losses cancel exactly.
- `r = −1` → every paper favoured provider B.

Because it is built from the rank sums the test already computed, it needs no
new library and no new assumption — it is non-parametric for exactly the same
reason Wilcoxon is.

**Worked example.** Six papers, differences `+1, +1, +2, +1, −3, +1`. Ranking by
absolute size, the single loss is the *biggest* individual gap, so it carries
the top rank — yet five of six papers still favour A:

```
  W⁺ = 15,  W⁻ = 6
  r  = (15 − 6) / (15 + 6) = 9 / 21 = +0.43   ->  "medium"
```

Note what that captures: A wins consistently but not overwhelmingly, because
its one loss was a big one. A raw win count (5–1) would have missed that; the
mean difference alone could have been dragged negative by the outlier.

**Reading the size.** The bands are Cohen's conventional cutoffs
(`report_tables.RANK_BISERIAL_BANDS`): below 0.1 **negligible**, 0.1–0.3
**small**, 0.3–0.5 **medium**, 0.5+ **large**. They are a *reporting
convention*, not a fact about the data — say so if asked. Direction is carried
by the sign, so the label uses the absolute value.

> ⚠️ At small n the effect size is as unstable as the p-value beside it. A pair
> flagged `underpowered` (fewer than `MIN_ITEMS_FOR_SIGNIFICANCE = 10` shared
> papers) can easily show `r = 1.0` on four papers; that is not strong evidence.

### ⚠️ A large *r* does not mean a large *gap*

This one matters on this corpus, so be ready for it. Our actual results look
like this:

```
  openai vs gemini     mean diff = 0.26 points     r = 0.96  ("large")
  openai vs anthropic  mean diff = 0.15 points     r = 0.89  ("large")
```

A quarter of a point on a 1-5 scale, yet `r` is nearly maxed out. Both are
right, because they measure different things:

- **`r` measures consistency of direction** — *how reliably* one provider wins.
  `r = 0.96` says OpenAI beat Gemini on very nearly every paper.
- **The mean difference measures size** — *by how much* it wins. 0.26 points.

So the honest reading is **"OpenAI beats Gemini almost every single time, by a
small margin"** — not "by a huge margin." Rank-based effect sizes are blind to
magnitude by construction; that is the price of not assuming the 1-5 scale is
evenly spaced (Part 1.5). This is exactly why the table prints the **mean
difference and its 95% CI right next to `r`**: neither column is the whole
story, and quoting `r = 0.96` alone would overstate the finding.

**How to say it out loud:** *"The effect size is large in the sense that the
ranking is almost perfectly consistent — one provider wins nearly every paper.
The absolute gap is small, about a quarter point on a five-point scale. We
report both so the consistency isn't mistaken for magnitude."*

**Where we use it:** [`llm-sum/report_tables.py`](../llm-sum/report_tables.py)
in `wilcoxon_signed_rank`, printed in the pairwise significance table beside the
raw and BH-adjusted p-values and exported as `rank_biserial` in
`significance_pairwise.csv`.

---

## Part 3 — The Friedman test

**The question it answers:** *"Looking at all three providers at once, is at least
one of them genuinely different from the others?"*

**The everyday version.** Now three chefs cook the same 10 dishes. Before you dive
into "A vs B, A vs C, B vs C," you ask one gatekeeper question: *is anyone
standing out at all?* Friedman is that gatekeeper. It's the "3-or-more-groups"
cousin of Wilcoxon.

**How it works, in words:** for **each paper**, rank the three providers (best =
3, worst = 1). If one provider keeps grabbing the top rank across many papers,
its rank total will tower over the others → small p-value → "yes, someone's
different." If the ranks are all jumbled paper to paper, everyone's rank total
ends up similar → large p-value → "no clear standout."

**Why run it *before* the pairwise Wilcoxon tests?** Because testing many pairs
separately is like buying many lottery tickets — run enough comparisons and one
will look "significant" by pure chance. Friedman is a single up-front check: if it
says "nobody differs," you treat any individual pair that looks exciting with
healthy suspicion. It guards against fooling yourself.

**The output** is a number called a **chi-square statistic** plus a p-value. You
don't need to interpret the chi-square number itself — just read the p-value the
same way as always (small = a real standout exists).

**Where we use it:** [`llm-sum/report_tables.py`](../llm-sum/report_tables.py),
via `scipy.stats.friedmanchisquare(...)`, computed over the papers that **all**
providers scored (so the ranking is fair).

---

## Part 3.5 — Multiple comparisons (why a second p-value)

**The problem it solves:** *"I ran several tests. How do I keep 'lucky' results
from sneaking in?"*

Here's the trap. A p-value below 0.05 means "this would happen by luck less than
5% of the time." But if you run **20** independent tests where nothing is really
going on, on average **one** of them will still cross 0.05 by pure chance. Run
enough comparisons and you're guaranteed a false "discovery" eventually. With
three providers we run three head-to-head Wilcoxon tests per score mode — few,
but still more than one — so the risk is real.

**The everyday version.** Buy one lottery ticket and winning is a genuine
surprise. Buy a hundred tickets and winning one is expected — it says nothing
about your luck. The more tests (tickets) you run, the more you should *discount*
any single "win."

**The fix: adjust the p-values.** We use **Benjamini-Hochberg** correction (also
called "controlling the false discovery rate," or FDR). It takes the whole family
of p-values, ranks them, and nudges each one **upward** by an amount that depends
on how many tests were run. The result is an **adjusted p-value** (sometimes
called a *q-value*). You then read the adjusted number exactly like a normal
p-value — below 0.05 = trustworthy — but now it already accounts for the fact
that you ran several tests.

**Why Benjamini-Hochberg and not the stricter "Bonferroni"?** Bonferroni-style
corrections control the chance of *even one* false positive, which is very
strict and throws away real findings when you run many tests (low power). FDR
instead controls the *proportion* of your "discoveries" that are false — a
gentler, better-powered choice for a stratified study that runs many
comparisons. It's the standard modern choice in biomedical work.

**How to read our tables.** Each pairwise row shows both the **raw Wilcoxon p**
(for transparency) and **`p (BH-adj)`** (the corrected one). *Always use the
adjusted value to decide whether a provider truly beat another.* If only one
comparison was testable, the adjusted value equals the raw one — a family of one
needs no correction.

**Where we use it:** [`llm-sum/report_tables.py`](../llm-sum/report_tables.py),
via `scipy.stats.false_discovery_control(..., method="bh")`. Like every other
test here, it's a validated scipy function, not hand-rolled.

---

## Part 4 — Krippendorff's alpha

**The question it answers:** *"Do our scorers agree with each other — enough that
we can trust the scores?"*

This is a different *kind* of question. Wilcoxon and Friedman compare
**providers**. Krippendorff's alpha checks the **measuring instrument itself** —
and in this study the instrument is the 3-judge jury.

**What exactly is being compared.** One "unit" is one summary — a specific
`(paper, summarizer, input channel)`. Its ratings are the **three judges' scores
for it**: `[openai_score, anthropic_score, gemini_score]`. Alpha asks how
consistently those three land in the same place, across every summary at once.

This is the reason a 3-judge panel exists at all. With one judge you have a
score and no way to know whether it means anything. With three you can measure
whether the scoring is reproducible — and if it is not, every provider
comparison built on those scores is suspect, no matter how small its p-value.
Alpha is the gate: **reliability first, comparison second.**

Two more things the same function computes:

- **Per criterion, not just overall.** Judges may agree closely on *clarity*
  while disagreeing on *clinical_usefulness*. A single overall alpha would hide
  that, so alpha is reported for each of the five criteria too — this is often
  the most diagnostic table in the report.
- **The same engine, reused for humans.** When several veterinarians review the
  same summaries, they become the raters and alpha becomes inter-*reviewer*
  agreement. Identical math, different panel.

**The everyday version.** Three judges score the same gymnastics routines. If they
hand out nearly identical scores, the scoring is **reliable** — you can trust it.
If judge 1 says 9, judge 2 says 4, judge 3 says 7 for the same routine, the
scoring is noise. Alpha measures how close to "identical" they are.

**The scale (this is all you need to remember):**

| Alpha | Meaning |
|---|---|
| **1.0** | Perfect agreement — scorers are interchangeable. |
| **0.80+** | Strong; safe to draw firm conclusions. |
| **0.667–0.80** | Acceptable; tentative conclusions only. |
| **0** | Agreement no better than random guessing. |
| **below 0** | Worse than random — scorers systematically *disagree*. |

**Why not just "what % of the time did they give the exact same score?"** Two
reasons, and they're the reason alpha exists:

1. **Luck inflates raw agreement.** On a 1–5 scale, two people who guess randomly
   will still match ~20% of the time by pure chance. Alpha **subtracts out** the
   agreement you'd expect from luck, so `alpha = 0` honestly means "no better than
   coin-flips," not "0% overlap."
2. **A 4-vs-5 is a near-miss; a 1-vs-5 is a blowup.** Simple "% identical" treats
   both as merely "not equal." Alpha knows the scores are *ordered numbers*, so it
   counts a 4-vs-5 as a small disagreement and a 1-vs-5 as a big one.

3. **It handles missing data gracefully.** If one judge failed to return a
   parseable score for a summary, alpha uses the two that did rather than
   discarding the whole row. Same when a vet reviews only a subset.

**Why "interval" and not "nominal"?** Krippendorff's alpha comes in several
flavours depending on what kind of data you have. This project uses the
**interval** difference metric, `δ(a,b) = (a−b)²`, because the 1-5 scores are
*ordered numbers*, not unrelated labels. The nominal flavour would treat a
4-vs-5 as exactly as bad as a 1-vs-5, which would badly understate how much the
judges actually agree.

**Reading the number honestly.** Below **n = 30** units
(`reliability.MIN_ALPHA_N`) the code still prints alpha but withholds the
plain-language verdict — a reliability estimate from a handful of items is too
unstable to call "strong." A companion number, the mean absolute score
difference for each *pair* of judges, is reported alongside: "on the summaries
both scored, judge A and judge B differed by 0.4 on average" is often more
intuitive than alpha itself.

### ⚠️ When alpha is near zero but the judges clearly agree

**You will hit this, and you need an answer ready.** On this corpus the overall
alpha is about **0.016** — apparently "no better than chance." Yet the mean
absolute difference between any two judges is only **0.26–0.40 points** on a 1-5
scale. Both numbers are correct. Here is why they disagree.

Alpha is a **ratio**: observed disagreement divided by the disagreement you'd
expect if ratings were shuffled at random. It measures how well the judges
*discriminate between items* — not how close their numbers are.

On this corpus almost every summary scores between **4.6 and 4.9**. The judges
agree that nearly everything is good, so there is barely any spread for them to
agree *about*. When true variance between items collapses, the denominator
collapses with it and alpha falls toward zero even though the raters are, in
plain terms, highly consistent. Statisticians call this **restriction of range**,
and it is a well-known property of chance-corrected agreement coefficients — the
same thing happens to Cohen's Kappa on a lopsided sample (the "kappa paradox").

**How to say this out loud:** *"Our judges agree closely in absolute terms —
they differ by about a quarter of a point on a five-point scale. But because
almost every summary scores between 4.6 and 4.9, there's very little
between-item variance for a chance-corrected coefficient to detect, so
Krippendorff's alpha is low. That's restriction of range, not judges
contradicting each other — which is why we report the mean pairwise difference
alongside alpha rather than alpha on its own."*

**What it does mean, honestly:** the jury is reliable for *scoring*, but weak at
*ranking* summaries that are all near the ceiling. Any claim that rests on fine
discrimination between two near-identical summaries deserves more caution than
one resting on a large, obvious gap. Reporting both numbers is what lets a
reader judge that for themselves — which is exactly why neither is hidden.

**Where we use it:** [`llm-sum/reliability.py`](../llm-sum/reliability.py) — for
agreement between the **three AI judges** (the default panel) and, reusing the
exact same engine, agreement between **human reviewers**. As noted above, this
one is hand-written because scipy doesn't provide it; it's the *only* hand-rolled
statistic in the project, and it is cross-checked against both the `krippendorff`
PyPI package and Krippendorff's own published worked example in
[`scripts/audit_eval_math.py`](../scripts/audit_eval_math.py).

---

## Part 4.5 — Cohen's Kappa (and percent agreement)

**The question it answers:** *"When the 3-judge jury and a human vet score the
same summary, how often do they land on the exact same 1-5 category — more than
chance would predict?"*

**Who the two raters are.** Cohen's Kappa is designed for **exactly two**
raters, and this study has four scorers in play (three judges plus a vet). The
resolution: the jury's three scores are first collapsed into the single panel
average from Part 0.5, and *that* is rater one. The veterinarian is rater two.
So Kappa answers "does the **panel as a whole** agree with the expert?", not
"does judge 2 agree with the expert?"

> ⚠️ **This is a real distinction, not a technicality.** Comparing a vet against
> one judge and calling it "the jury" would overstate what was validated — and
> on this corpus it changes the number: the single-judge score differs from the
> panel average on **196 of 240** reviewed items, by up to 0.67 on a 1-5 scale.
> The panel average is what the code now pairs against the vet.

If you ever add **several** veterinarians alongside the judges, Kappa stops
being the right tool — it cannot take more than two raters. Krippendorff's alpha
handles any number, which is why alpha (not Kappa) is what the project uses for
inter-reviewer agreement.

This is a *different* question from Krippendorff's alpha, even though both are
"agreement" statistics. Alpha treats the 1-5 scores as an ordered number line (a
4-vs-5 barely counts as disagreement; a 1-vs-5 counts a lot) and gracefully
handles missing raters. Cohen's Kappa asks the blunter, more literal question:
*did they pick the same box?* That's the metric this study's human-validation
design specifically calls for when checking whether the AI jury is trustworthy
enough to stand in for a human expert.

**The everyday version.** Two vets independently sort 20 x-rays into "normal,"
"mild," or "severe." **Percent agreement** is just: how many of the 20 did they
sort into the *same* bucket? But raw percent agreement is misleading — even two
vets randomly guessing would land in the same bucket sometimes purely by luck
(with 3 buckets, about 1-in-3 of the time). **Cohen's Kappa subtracts out that
luck**, the same spirit as Krippendorff's alpha:

```
kappa = (agreement you actually saw − agreement expected by pure chance)
        ──────────────────────────────────────────────────────────────
                    (1 − agreement expected by pure chance)
```

`kappa = 1` is perfect agreement; `kappa = 0` is exactly what you'd expect from
two raters guessing randomly; negative means they disagree *more* than random
guessing would.

**Why compute both Kappa and percent agreement?** Percent agreement is the
simple, intuitive number ("they matched 76% of the time"); Kappa is the
defensible one for a methods section (it corrects for chance). Reporting both
lets a reader sanity-check one against the other.

**A necessary wrinkle: Kappa needs categories, not a continuum.** The jury's
panel average is a mean of a mean — five criteria averaged per judge, then three
judges averaged — so it lands on values like 4.07, not whole numbers. Kappa
can't work with that: it needs discrete buckets. So **both** sides are rounded
to the nearest whole 1-5 category before Kappa is computed. This is the one
place in the project where the ordinal score is deliberately coarsened, and it
is worth being able to say why: Kappa's whole premise is "did they pick the same
box," which requires boxes. Pearson and Spearman (reported alongside) work on
the un-rounded scores and don't need this step.

**Why also a *weighted* Kappa?** Plain Kappa treats "vet said 5, jury said 4" as
a total miss — exactly as wrong as "vet said 5, jury said 1." That is harsh for
an ordered scale, so the project also reports **quadratic-weighted Kappa**,
which counts a near-miss as a partial hit and penalises distant disagreements
much more heavily. The weighted figure is the headline in the covariate tables;
the unweighted one is kept beside it as the strict reading.

> **Small-sample honesty.** Covariate cells (per species, per study design, per
> journal) can be tiny. Below `stats_engine.MIN_ITEMS_FOR_KAPPA = 5` items a
> cell is flagged **underpowered** and should be read as illustrative only.

**Where we use it:** [`llm-sum/stats_engine.py`](../llm-sum/stats_engine.py),
via `sklearn.metrics.cohen_kappa_score`, wired into
[`llm-sum/human_review.py`](../llm-sum/human_review.py)'s human-vs-jury
correlation output alongside Pearson/Spearman, and broken out by
species/study_design/journal in the covariate report (see
[`docs/phase6/reporting.md`](phase6/reporting.md)).

## Part 4.6 — TF-IDF and cosine similarity (information density)

**The question it answers:** *"Does an AI summary actually carry as much
information as the paper's own abstract — or did it quietly drop the important
parts?"*

A 2023 study (Appleby et al.) found that AI-written summaries carried *less*
information than the source abstract 79.7% of the time. This project re-runs
that check against its own three providers using two measuring sticks:

**Measuring stick 1 — word count.** The simplest possible check: is the summary
shorter, about the same length, or longer than the abstract? Cheap, but it says
nothing about *content* — a summary could be exactly as long as the abstract
and still say nothing useful.

**Measuring stick 2 — TF-IDF + cosine similarity.** This is the content check.

- **TF-IDF** ("term frequency - inverse document frequency") is a way of
  scoring how *distinctive* a word is. Common filler words ("the," "and," "is")
  get a low score because they show up everywhere and carry no information.
  Rare, specific words ("osteosarcoma," "stifle joint") get a high score
  because they show up in only a few documents and therefore carry real
  meaning when they do. TF-IDF turns a document into a list of
  (word, importance) pairs — its "fingerprint" of meaningful content.
- **Cosine similarity** then compares two fingerprints and gives back a single
  number from 0 to 1: how much do the abstract's important words and the
  summary's important words overlap? 1.0 = identical technical content; 0 =
  completely unrelated.

**The bands this project uses:** cosine similarity **>= 0.85** means the
summary kept almost all the technical meaning; **< 0.50** means it lost key
medical details; in between is "moderate." The **0.50** line is also used for
the headline number — the percentage of summaries that kept "similar or more"
information — compared against Appleby et al.'s 60%/80% benchmarks (60%+ =
meaningful progress since 2023; still failing 80%+ of the time = the problem
persists). That specific cutoff is a documented, tunable assumption (see
`stats_engine.INFORMATION_DENSITY_RETENTION_THRESHOLD`), not a re-derivation of
Appleby et al.'s own exact formula.

**Why not compute TF-IDF from just the two documents being compared?** Because
with only two documents, any word that happens to appear in both gets treated
as "common" (document frequency 2 out of 2) and its importance collapses
toward zero — exactly the meaningful veterinary terms this metric is supposed
to detect. Instead, TF-IDF is fit once over the **whole corpus** — every
abstract and every candidate summary in the study — so a word's "importance"
reflects how rare it really is across hundreds of papers, not just one pair.

**Where we use it:** [`llm-sum/stats_engine.py`](../llm-sum/stats_engine.py),
via `sklearn.feature_extraction.text.TfidfVectorizer` and
`sklearn.metrics.pairwise.cosine_similarity`.

---

## Part 4.7 — ROUGE (word overlap)

**The question it answers:** *"How much of the source's actual wording did the
summary reuse?"*

**The everyday version.** A student summarizes a textbook chapter. ROUGE asks a
narrow, mechanical question: of the phrases in the original, how many reappear
in the student's version? It says nothing about whether the student understood
the chapter — only how much vocabulary carried across.

**How it works.** ROUGE counts overlapping word sequences (*n-grams*):

- **ROUGE-1** — single words. "the dog recovered" vs "the dog improved" shares
  `the`, `dog` → 2 of 3.
- **ROUGE-2** — consecutive word *pairs*. Same example shares only `the dog` →
  1 of 2. Stricter, because word order has to match too.
- **ROUGE-L** — the **longest common subsequence**: the longest run of words
  appearing in the same order in both, not necessarily adjacent. Rewards
  preserved structure without demanding exact phrasing.

**Why recall, not precision?** ROUGE can be measured two ways: *recall* ("how
much of the source made it into the summary?") or *precision* ("how much of the
summary came from the source?"). This project reports **recall only**, because
the research question is about content retention. Precision punishes a summary
for being short — but being short is the entire job. A summary that correctly
omits irrelevant detail would score badly on precision for doing exactly what it
should.

**What it is measured against.** The reference is the paper's **own abstract**
(falling back to the cleaned article text when no abstract is available).

> ⚠️ **Read the numbers in context — they are low by design.** On this corpus
> ROUGE-1 lands around **0.05–0.07**. That is not a failure. A 300-word summary
> physically cannot reuse most of an abstract's wording, and a *good* summary
> rewrites rather than copies. Comparing providers to each other is meaningful;
> comparing the absolute number to some imagined 0.8 target is not.

**Why it is secondary evidence, and must be labelled as such.** ROUGE measures
word overlap, **not correctness**. A summary that copies a sentence and inverts
its meaning ("no significant improvement" → "significant improvement") scores
nearly perfect ROUGE while being clinically dangerous. ROUGE cannot detect that;
the blind judges can. So ROUGE's role in this project is a cheap, deterministic,
recomputable sanity check that anyone can verify without an API key — never a
quality verdict. **The blind jury remains the primary signal.**

**Where we use it:** [`llm-sum/eval_metrics.py`](../llm-sum/eval_metrics.py)
(hand-rolled with a small regex tokenizer, so no external ROUGE package is
needed), computed once per summary and reported per provider in both
`eval-report` and the Phase 6 publication tables (`automatic_metrics.csv`).
Because it is a property of the *summary*, not of any judge, it is de-duplicated
to one value per summary before averaging — otherwise the 3-judge panel would
count each summary three times.

---

## Part 5 — How it all fits together

The tests fall into **three tiers**, and the order matters — each tier only
makes sense if the one above it held up.

**Tier 1 — Is the ruler trustworthy?** *(validate the instrument)*

| The question | The tool | What it operates on | Why this tool | Lives in |
|---|---|---|---|---|
| Do the 3 judges agree with each other? | Krippendorff's alpha | 3 judges' scores for the same summary | Chance-corrected, handles missing judges, and treats 1-5 as *ordered* | [`reliability.py`](../llm-sum/reliability.py) |
| Does the jury track a human vet? | Spearman / Pearson + p | panel score vs vet score | Spearman is rank-based, so it assumes only that both scales are ordered | [`reliability.py`](../llm-sum/reliability.py) |
| Does the jury pick the *same box* as a vet? | Cohen's Kappa (+ weighted, + % agreement) | panel score vs vet, both rounded to 1-5 | The strict categorical test human validation calls for | [`stats_engine.py`](../llm-sum/stats_engine.py) |

**Tier 2 — Which provider is better?** *(the actual research question)*

| The question | The tool | What it operates on | Why this tool | Lives in |
|---|---|---|---|---|
| Is *anyone* different at all? | Friedman | all 3 providers, paired by paper | Non-parametric omnibus gate; run before pairwise tests | [`report_tables.py`](../llm-sum/report_tables.py) |
| Did A beat B? | Wilcoxon signed-rank | two providers, paper by paper | Paired + rank-based; exact p at small n | [`report_tables.py`](../llm-sum/report_tables.py) |
| By how much? | Rank-biserial *r* | the same rank sums | Effect size a p-value cannot give | [`report_tables.py`](../llm-sum/report_tables.py) |
| How precise is that mean? | Bootstrap 95% CI | per-provider item scores | Assumes no distribution shape at all | [`report_tables.py`](../llm-sum/report_tables.py) |
| Am I fooled by running many tests? | Benjamini-Hochberg (FDR) | the family of pairwise p-values | Controls false discoveries without Bonferroni's power loss | [`report_tables.py`](../llm-sum/report_tables.py) |

**Tier 3 — Secondary, automatic checks** *(cheap corroboration, never the verdict)*

| The question | The tool | What it operates on | Why this tool | Lives in |
|---|---|---|---|---|
| How much wording was reused? | ROUGE-1/2/L (recall) | summary vs abstract | Deterministic, reproducible without an API key | [`eval_metrics.py`](../llm-sum/eval_metrics.py) |
| Did it keep the abstract's *meaning*? | TF-IDF + cosine | summary vs abstract | Weights rare clinical terms over filler words | [`stats_engine.py`](../llm-sum/stats_engine.py) |

**The story these tell, in order.** *The three judges agree with each other*
(alpha) — so the scoring is reproducible. *A human vet agrees with the panel*
(correlation + Kappa) — so the scoring is not just self-consistent but
clinically credible. **Only then** do Friedman and Wilcoxon say which providers
differ, with a rank-biserial *r* saying how much and a BH-adjusted p guarding
against luck. ROUGE and TF-IDF corroborate from a different angle.

Reliability first, comparison second. A significant Wilcoxon result sitting on
top of a low alpha would be a precise measurement taken with a broken ruler.

---

## Part 6 — One-page cheat sheet

- **p-value** — "how likely is this by luck?" Below 0.05 = probably real. Small p
  ≠ big/important, just unlikely-to-be-luck.
- **paired data** — same papers scored by each provider, so we compare
  paper-by-paper.
- **rank** — a score's position after sorting; robust to outliers and uneven
  scales.
- **Wilcoxon signed-rank** — *two* providers, paired: did one consistently win?
- **Friedman** — *three+* providers, paired: is anyone a standout? (Run this
  first; it guards against false alarms from testing many pairs.)
- **Benjamini-Hochberg (FDR)** — adjusts a family of p-values upward so running
  several tests doesn't manufacture a false "win." Read the *adjusted* p-value
  to call a pair significant.
- **rank-biserial r** — the effect size beside each Wilcoxon p. `(W⁺−W⁻)/(W⁺+W⁻)`,
  from −1 to +1. p says *whether*, r says *how much*. Bands: 0.1 / 0.3 / 0.5.
- **Krippendorff's alpha** — do the **three judges** agree? 1 = perfect, 0 =
  chance, below 0 = systematic disagreement. Chance-corrected, handles a missing
  judge, and uses the *interval* metric so a 4-vs-5 counts less than a 1-vs-5.
- **correlation** — do two number sets move together? +1 / 0 / −1.
- **Cohen's Kappa** — do the **3-judge panel average** and a human vet pick the
  *exact same category*, more than chance predicts? Needs whole-number
  categories (both sides rounded first); the quadratic-weighted version credits
  near-misses; percent agreement is the simpler, non-chance-corrected cousin.
- **ROUGE-1/2/L** — how much of the abstract's wording reappears in the summary
  (recall). Low values (~0.05) are normal and expected. Word overlap only —
  **not** correctness. Secondary evidence; the blind jury stays primary.
- **TF-IDF + cosine similarity** — does a summary's *meaningful* vocabulary
  (rare, specific terms, not filler words) overlap with the abstract's? 1 =
  same technical content, 0 = unrelated. Fit over the whole corpus, not just
  one pair, so word "importance" reflects the whole study.
- **non-parametric** — assumes only that scores can be *ordered*, not that they
  are bell-curved or evenly spaced. Every comparison test here is one, because
  rubric scores are ordinal, lumpy and bounded (Part 1.5).
- **the jury** — three blind AI judges, averaged per criterion, composite
  recomputed. That average is "the score"; no single judge ever gave it.
- **numpy** — fast number arrays; the foundation.
- **scipy** — validated, citable statistical tests built on numpy; we use
  `scipy.stats`.
- **scikit-learn** — validated, citable Cohen's Kappa and TF-IDF/cosine
  similarity, also built on numpy; we use `sklearn.metrics` and
  `sklearn.feature_extraction.text`.

## Where to go next

- The deeper version of this chapter, with every formula worked by hand:
  [`docs/booklet/07_statistics_explained.md`](booklet/07_statistics_explained.md).
- The publication tables that *use* Wilcoxon and Friedman:
  [`docs/phase6/reporting.md`](phase6/reporting.md).
- Reliability and human validation, where alpha and correlation live:
  [`docs/phase5/human_validation.md`](phase5/human_validation.md).
- The code, which is written to be read — the docstrings in
  [`reliability.py`](../llm-sum/reliability.py),
  [`report_tables.py`](../llm-sum/report_tables.py), and
  [`stats_engine.py`](../llm-sum/stats_engine.py) explain each function in the
  same plain style as this doc.
