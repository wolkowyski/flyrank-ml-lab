<div align="center">

<h1 align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/img/name-dark.svg"><img src="docs/img/name-light.svg" alt="FlyRank ML Lab" height="165"></picture></h1>

### How many days do you have to watch a new article to know if anyone will find it?

28.<br>One division says which articles to review first, and a model with 32 inputs did not earn its place.

<a href="work/notebooks/capstone.ipynb"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/img/en/test-link-dark.svg"><img src="docs/img/en/test-link-light.svg" alt="Read the test" height="46"></picture></a>
<a href="https://colab.research.google.com/github/wolkowyski/flyrank-ml-lab/blob/main/work/notebooks/w01_research_question.ipynb"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/img/en/colab-dark.svg"><img src="docs/img/en/colab-light.svg" alt="Open in Colab" height="46"></picture></a>

118,955 articles, 75 variants of the model and two closed months, opened once each.<br>The whole study is in [the paper](https://wolkowyski.github.io/flyrank-ml-lab/), also as a [PDF](docs/paper.pdf).

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/img/stack/python-dark.svg"><img src="docs/img/stack/python-light.svg" alt="Python" height="34"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/img/stack/jupyter-dark.svg"><img src="docs/img/stack/jupyter-light.svg" alt="Jupyter" height="34"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/img/stack/duckdb-dark.svg"><img src="docs/img/stack/duckdb-light.svg" alt="DuckDB" height="34"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/img/stack/pandas-dark.svg"><img src="docs/img/stack/pandas-light.svg" alt="pandas" height="34"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/img/stack/numpy-dark.svg"><img src="docs/img/stack/numpy-light.svg" alt="NumPy" height="34"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/img/stack/scikitlearn-dark.svg"><img src="docs/img/stack/scikitlearn-light.svg" alt="scikit-learn" height="34"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/img/stack/matplotlib-dark.svg"><img src="docs/img/stack/matplotlib-light.svg" alt="Matplotlib" height="34"></picture>&nbsp;<picture><source media="(prefers-color-scheme: dark)" srcset="docs/img/stack/huggingface-dark.svg"><img src="docs/img/stack/huggingface-light.svg" alt="Hugging Face" height="34"></picture>

<a href="https://github.com/wolkowyski/flyrank-ml-lab/actions/workflows/smoke-test.yml"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/img/en/tests-dark.svg"><img src="docs/img/en/tests-light.svg" alt="Tests" height="34"></picture></a>
<a href="LICENSE"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/img/en/license-dark.svg"><img src="docs/img/en/license-light.svg" alt="MIT license" height="34"></picture></a>

**English** · [Español](README.es.md)

</div>

<p><picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/en/rule-phone-dark.svg">
  <source media="(max-width: 600px)" srcset="docs/img/en/rule-phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/en/rule-dark.svg">
  <img src="docs/img/en/rule-light.svg" alt="Three articles in their first 28 days. The first got 28 impressions since day 1, so 1 a day, and goes second in the review. The second got the same 28 since day 22, so 4 a day, and goes third. The one never seen goes first" width="100%">
</picture></p>

## The rule

> Divide the impressions of the first 28 days by the days since the article first appeared in search. The lowest go first.

An impression is one time that Google shows the article to someone. The first two articles above have the same 28, and the rule tells them apart.

| In its first 28 days | What to do | Articles, March 2026 | Not found later |
|---|---|:---:|:---:|
| It was never seen | Check that it is online | 3,728 | 88.8% |
| Less than one impression a day | Review the topic, the title and the text | 3,916 | 97.6% |
| One or more a day | Wait | 16,759 | 55.4% |

*Not found* means no clicks from Google between day 29 and day 56. It happened to two out of three articles of that month. The rule detects 52.9% of them, and ordering by impressions alone, 46.8%. Its reasons and its mistakes are in [ML‑07](work/notebooks/w04_baseline_score.ipynb). In the nine months that I checked, and in the final test, the second group stays between 95% and 98%, and the first one moves more, from 74% to 96%.

## Why 28 days

<p><picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/en/days-phone-dark.svg">
  <source media="(max-width: 600px)" srcset="docs/img/en/days-phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/en/days-dark.svg">
  <img src="docs/img/en/days-light.svg" alt="Lost articles that the model detects: 34% after 7 days, 44% after 14, 48% after 21 and 54% after 28" width="100%">
</picture></p>

In the eight months used to choose the model, each week of waiting detects more. I had guessed 14 days, and it did not hold. The rule needs the wait too: on day 28 it detects 13.5 points more than on day 21. That is an average: in three of the eight months the last week added less than 2 points, and 28 days are the longest wait I tried.

June 2026 was the last closed month. There the rule gained 11.2 points in the last week, so the wait holds. It is the only month with that criterion written before opening it. After 7 days the model was 7.5 points ahead of the rule, with an interval from -7.8 to 23.4, so a first warning is not proven. Both tests are in the [capstone](work/notebooks/capstone.ipynb).

## The model that fell short

I chose it among 75 variants, and in the eight months used to choose it, it detected more than the rule. Before opening January 2026, I wrote what it needed to stay: 5 points more.

<p><picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/en/test-phone-dark.svg">
  <source media="(max-width: 600px)" srcset="docs/img/en/test-phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/en/test-dark.svg">
  <img src="docs/img/en/test-light.svg" alt="In the eight months used to choose it, the model detects 9.8 points more than the rule, with an interval from 4.6 to 16.2. In January 2026, opened once, 2.4 points, from -5.1 to 17.1. 5 were needed" width="100%">
</picture></p>

It got 2.4, so the rule stays. And it had an advantage, because it could learn from later months of other clients: with only what was known on January 28, the day of the first decision, the two are level. The bars show how much each result can change with other clients. The whole test is in [ML‑08](work/notebooks/w05_model.ipynb).

## The notebooks

| Task | Notebook | What came out |
|---|---|---|
| ML‑01 | [First look](notebooks/01_first_look_and_discovery.ipynb) and [a model that can be read](notebooks/02_your_first_readable_model.ipynb) | Small pages set off 32% of the alerts and lose 0.7% of the traffic |
| ML‑02 | [The question](work/notebooks/w01_research_question.ipynb) | Under 100 impressions in the first month, 89% had no clicks in the second |
| ML‑03 | [The question as a task](work/notebooks/w02_ml_task_framing.ipynb) | A ranked list, with a cap on its mistakes |
| ML‑04 | [The data contract](work/notebooks/w03_data_contract.ipynb) | What is known on day 28, and what a leak from the future looks like |
| ML‑07 | [The rule](work/notebooks/w04_baseline_score.ipynb) | Three actions, and the ten groups of articles to check first |
| ML‑08 | [The model against the rule](work/notebooks/w05_model.ipynb) | 9.8 points ahead where it was chosen, 2.4 in the closed month |
| ML‑09 | [The audit](work/notebooks/w06_validation_audit.ipynb) | 28 days to decide, and maybe 7 for a first warning |
| ML‑10 | [The weekly plan](work/notebooks/w07_action_playbook.ipynb) | What an editor opens first, with 8.4 needed reviews of each 10 in the past months |
| Capstone | [The final test](work/notebooks/capstone.ipynb) | 28 days held in June, and the warning of day 7 was not proven |
| ML‑11 | [The paper](https://wolkowyski.github.io/flyrank-ml-lab/) | The whole study, with the theory, the proofs and what was looked at after the tests |
| ML‑12 | [For other readers](work/notebooks/capstone.ipynb) | A demo of five minutes, a short post and a summary for an employer, at the end of the capstone |
| Supplement | [A second look](work/notebooks/supplement.ipynb) | Where the last week comes from, and what the model leans on |

## How it was measured

- 118,955 articles, and each one is scored by a model that never saw its client.
- The inputs are built twice, the second time with a copy of the data that ends on day 28. If one article changes, the notebook stops.
- Every order may take the same share of good articles by mistake, from 1% to 20%, and the result is the average. Any order gets 10.5.

## What it does not say

- The data has the day an article was created, and not the day it went online. One published late looks the same as one that nobody finds.
- 11% of the never seen articles were found later. That is why the action is to look at the page, and not to delete it.
- The model almost never finds the articles that had clicks and stopped getting them.
- These are observed counts. They do not say why an article is not found, or how Google ranks a page.

## Run it

The notebooks of ML‑01 to ML‑03 use a sample that comes with the repository, and need no account.

```bash
git clone https://github.com/wolkowyski/flyrank-ml-lab.git
cd flyrank-ml-lab
python -m pip install -r requirements.txt jupyterlab
python -m jupyter lab
```

The others read the full release, with a token from Hugging Face: the steps are in [SETUP.md](SETUP.md). Their saved outputs come from scikit-learn 1.6.1, and another version can change some numbers.

## Who made what

I am Braian Wolkowyski, Information Systems Engineering student at UTN FRRe, Argentina. This is my work for the machine learning track of the FlyRank internship. I chose the question and the criteria, and ran every notebook that reads the full release.

`scripts/`, `data/`, `skills/` and the guides in `docs/` come from the [FlyRank template](https://github.com/flyrank-bih/flyrank-ml-internship-starter), under [MIT](LICENSE). The data is not under MIT: it follows [DATA_USE.md](DATA_USE.md).
