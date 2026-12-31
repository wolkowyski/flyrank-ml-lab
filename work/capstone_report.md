# Capstone report: how many days must a new article be watched?

- **Author:** Braian Wolkowyski
- **Lane:** Freestyle, my own question on the full warehouse
- **Repo:** https://github.com/wolkowyski/flyrank-ml-lab
- **Paper:** https://wolkowyski.github.io/flyrank-ml-lab/
- **Date:** December 2026

This is the short version, in the order of the review axes. The paper has the proofs, the figures and everything I looked at after the tests.

## 0. Abstract

An editor cannot review every new article, and 63 of each 100 get no clicks from Google in their second month. This study follows 118,955 articles of FlyRank clients day by day and asks how long one has to be watched before that can be told. It compares a rule of one division, the impressions per day since an article first appeared, with a model of 32 inputs that never saw the client it scores, and the criteria of the final test were written before its month was opened. In the final month, 28 days of watching let the rule detect 57.9% of the articles that nobody found later, on average with 1% to 20% of the others taken by mistake, against 46.7% with 21 days (11.2 points more, 95% interval from 4.1 to 19.5) and 10.5% in any order, while an early warning of the model on day 7 is not proven (7.5 points more than the rule, from −7.8 to 23.4). The recommendation is to wait 28 days, the longest wait tried, and use the rule alone: of the articles that had been seen, but less than once a day, 97.4% had no clicks later, and of the ones never seen, 88.7%.

## 1. Problem framing

| | |
|:--|:--|
| **Decision** | Which new articles an editor opens first, and on which day |
| **Unit** | One article, from the day it was created to its day 56 |
| **Output** | An ordered list for each client and each week, with a reason code for each article |
| **Action** | A person opens the article and checks what its code says |
| **A wrong call** | Too early, the review goes to an article that was about to be found. Too late, a page stays unseen for another month |

FlyRank publishes articles on the websites of its clients and follows them in search. There are more articles than reviews, so the order matters. Data helps because on day 7 an article that is only late and one that nobody will find look the same.

## 2. Data safety

The data is the FlyRank internship warehouse: daily search counts from January 2025 to June 2026, in `dim_content`, `dim_clients` and `fact_content_daily_performance`.

| Left out | Why |
|:--|:--|
| Visits to the page | Not every client measures them, and a zero can mean "not measured" |
| The 90-day table of searches | It covers the last days of the release and already holds part of the outcome |
| `trend_direction` and `trend_pct` | They belong to the starter data, where they define its label. This question has another outcome, and no input uses them |
| Client and article identifiers | Only to join and to split. The model cannot see them |

For six creation days of the final test, every input was built again from a copy of the data that ends on the day of the decision. The 4,200 articles of those days gave the same inputs after each of the four waits. No client is on both sides of the split. `work/` has totals and a few single articles as examples, with no name, address or identifier, and the clients appear as letters.

## 3. Baseline

The rule divides the impressions of an article by the days since it first appeared in search, and puts the lowest first. It has nothing to fit. It competes with the model on the same articles, the same day, the same outcome and the same measure.

The measure, *D*, is the share of the not found articles that a list detects when it takes from 1% to 20% of the found ones by mistake, on average. Any order gets 10.5. On day 28 of the final test:

| Order | Detects |
|:--|--:|
| Any order | 10.5% |
| Fewest impressions | 54.8% |
| **The rule** | **57.9%** |
| The model | 64.6% |

## 4. Model

**Target:** an article is *not found* if it gets no clicks from Google search between day 29 and day 56.

**Method:** gradient boosting with 600 trees of two levels and a step of 0.05, chosen among 75 variants in months that are not the final test. It is the challenger of the rule, and it had to win by 5 points to replace it.

**Inputs:** 32, in five groups. The full list, with what each one adds, is in [Appendix B of the paper](https://wolkowyski.github.io/flyrank-ml-lab/).

| Group | Inputs | Examples |
|:--|--:|:--|
| The first six | 6 | impressions, clicks, average position, first day seen |
| Pace since it appeared | 3 | impressions a day, share of days seen |
| The last two weeks | 7 | impressions of the last 7 days, days since last seen |
| Normal for the client | 10 | how its earlier articles ended, clicks per impression of the site |
| Known when created | 6 | search volume, competition, type of content |

It cannot see the name of the client, the address or the text of the article, or the month.

## 5. Evaluation

**The split is by client and by time.** The model never sees the client that it scores, or an outcome that ended after April 6, 2026. January 2026 and the final test (articles of April 7 to May 6, with outcomes until June) were opened once each. The criterion of the model was written before January, and the three claims below before June.

**Base rate:** 67.8% of the articles of the final test were not found.

| Claim, written before | What came out | Verdict |
|:--|:--|:--|
| The rule needs the 28 days: 5 points over day 21, with the interval over zero | +11.2 (4.1 to 19.5) | Holds |
| The model can warn on day 7: 5 points over the rule, with the interval over zero | +7.5 (−7.8 to 23.4) | Cannot tell |
| Half of the week on day 28: 0.5 more needed reviews of each 10 than any order, and 95% of what the whole week on day 7 finds | +1.5 (1.1 to 2.0), and 99% | Holds |

The intervals are of 95% and draw the clients again, because the articles of one client are alike.

**What the errors look like.** In January, the model was almost sure about articles that were never seen, or almost never, and that were found later. It was not worried about articles with 6 to 11 clicks in their first month that got none after. In the final test, the rule misses another kind: 8,486 of the 17,274 not found articles had one impression a day or more, or clicks, so they were in the group that waits.

## 6. Interpretation

- **The last week is worth the wait on average.** It adds 13.5 points in the eight months that score, 17.2 in January and 11.2 in the final test. In three of the eight months it adds less than 2.
- **The model leans on clicks and on what is normal for the client.** What is known when an article is created, like the search volume, adds almost nothing.
- **An easy split flatters the model.** In the four months with a past to learn from, it is 20.8 points over the rule with a random split, 8.6 with hidden clients, and 4.9 if it also learns only from the past.
- **My first guess was wrong.** I had said 14 days.
- **Being ahead was not enough.** The model was over the rule in both closed months and passed its criterion in neither, so the rule stays.

## 7. Recommendation

| | What an editor does | Observed in the final test |
|:--|:--|:--|
| 1 | Decide on day 28, from the fewest impressions a day | The rule detects 57.9% of the not found ones |
| 2 | Check that the never seen ones are online, and do not delete them | 88.7% were not found, so about 1 in 9 was |
| 3 | Review the ones seen, but less than once a day: topic, title and text | 97.4% were not found |
| 4 | If an article had clicks, wait for 21 days without one before acting | 83 of 103 were not found when the impressions stopped too |
| 5 | Leave the rest alone | 46.6% were found |

**How sure I am.** The third row is the most stable one: in the nine months before, that group was never under 95%. The percentages change a lot between clients, from 15% to 84% detected, so a new client needs its own past months first.

**What this does not say.** It is decision support. The counts are observed: they do not say why an article is not found, how Google ranks a page, or if a review changes what happens later. That needs an experiment, and the paper proposes one. 28 days is the best of the four waits that I tried, and a longer one could be better.

## 8. Reproducibility

The notebooks can be read with their outputs. To run them again:

```bash
git clone https://github.com/wolkowyski/flyrank-ml-lab
cd flyrank-ml-lab
pip install -r requirements.txt scikit-learn==1.6.1 jupyter
export HF_TOKEN=...   # a read token with access to the FlyRank release
jupyter nbconvert --to notebook --execute work/notebooks/capstone.ipynb --output-dir /tmp
```

In Colab, the badge of each notebook opens it, and the token goes in a secret named `HF_TOKEN`. The final test takes about 12 minutes to read its data there.

- **Seeds:** fixed. 0 for the model, the splits and the intervals, and 1 to choose the days of the leak check.
- **Version:** scikit-learn 1.6.1.
- **Opened once:** the cells that build the final test and the claims written before it are in [`capstone.ipynb`](notebooks/capstone.ipynb), and the numbers that came out are in [`capstone_metrics.json`](outputs/capstone_metrics.json).

## 9. Acknowledgments and data credit

Built on the FlyRank ML Internship dataset, by [FlyRank](https://flyrank.ai).
