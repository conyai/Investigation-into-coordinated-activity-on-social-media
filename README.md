# Coordinated Behavior Analysis

Investigation of possible coordinated inauthentic behaviour (CIB) in a dataset of 1,132 Facebook posts about Iran from 38 accounts (17 Jan - 21 Mar 2026).

The goal is to find out whether accounts behave in a coordinated way, support every flag with measurable indicators, and be explicit about what the data can and cannot show.

## Key findings

- **Strong content overlap.** One slogan ("People of Iran raise their voices for freedom, justice, and human rights") and its variants appear in 471 posts (42%) from 23 accounts.
- **No evidence of coordinated timing.** In the largest template group, 55 posts have a matching post of another account within 10 minutes; shuffled data give 61 on average (p = 0.76). No account pair stays significant after multiple-testing correction.
- **Automation is account-specific.** *Viral Army 01* shows bulk posting (median pause 40 s) and tool placeholder text.
- **Volume is not reach.** Strong and Medium accounts publish 30% of posts but receive 6% of views; the 13 Weak accounts, mostly reposting the slogan, receive 74%.
- **Interpretation.** The data fit a loosely connected set of repost / reach-farming pages rather than a proven campaign. They say nothing about who is behind the accounts.

## Method

1. **Text cleaning** (remove hashtags, emoji and punctuation; fix look-alike spelling) and exact-duplicate search.
2. **Near-duplicate detection:** character n-gram TF-IDF with cosine similarity (threshold 0.85); linked texts form *template groups*.
3. **Posting rhythm:** pauses between consecutive posts of an account (bulk posting).
4. **Synchrony test:** permutation test that reshuffles the time of day of each post, keeping its date and account; repeated for all 231 account pairs with Benjamini-Hochberg correction.
5. **Account scoring:** six yes/no indicators (template reuse, near-simultaneous duplicates, bulk posting, volume without audience, self-repetition, automation placeholder) give the tiers Strong, Medium, Weak and Unflagged; thresholds are checked for sensitivity.
6. **Content and scale:** keyword-based themes; shares of posts, views and engagement per tier, concentration of reach (Gini) and the slogan's footprint.

## Data

`data/posts.csv`: posts with account IDs, timestamps and engagement metrics. The file is not included in the repository; place it in `data/` before running the notebook.

## Outputs

| File | Content |
|---|---|
| `output/flagged_accounts.csv` | 19 flagged accounts with tier, indicators and a text explanation |
| `output/all_accounts_features.csv` | the same features for all 38 accounts |
| `figures/` | charts used in the report (timeline by tier, synchrony test, slogan adoption, engagement by tier, top-10 reach) |
| `report/` | analytical report (3 pages) |

## How to run

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab                        # open trementum.ipynb and run all cells
```

The notebook uses fixed random seeds, so results are reproducible.

## Repository structure

```
├── data/              input data (not tracked)
├── figures/           charts
├── output/            CSV results
├── report/            analytical report
├── README.md
├── requirements.txt
└── trementum.ipynb    full analysis with comments and conclusions
```

## Limitations

- The sample's collection method is unknown, and there is no account metadata (creation date, admins, country) or time zone.
- Tier thresholds are judgement calls, and the indicators partly overlap.
- The theme classifier has not been validated manually yet.
- Views exist only for video posts.
