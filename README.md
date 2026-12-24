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

# Data description

The analysis uses one file, `posts.csv`, which is **not included in this repository**: the dataset was provided separately and is not mine to redistribute. To run the notebook, place the file at `data/posts.csv` (the folder is listed in `.gitignore`). No rows of the data are copied into this repository.

## Overview

| | |
|---|---|
| Content | public Facebook posts about Iran, collected by a research team |
| Rows | 1,132 posts (one row per post, no duplicate URLs) |
| Accounts | 38 pages/profiles (1 to 162 posts each, median 26.5) |
| Period | 17 Jan 2026 to 21 Mar 2026 (most posts from March) |
| Format | CSV, 14 columns |
| Post types | 93.6% reels (video), the rest other post types |

## Columns

| Column | Type | Description and notes |
|---|---|---|
| `User ID` | integer | ID of the posting page/profile; the account key used throughout |
| `User Name` | text | display name; some names use stylised Unicode letters or look-alike characters |
| `User URL` | text | link to the page/profile (not used) |
| `Post ID` | float | loses precision when read as a number, so it is **not** used as a key |
| `Post URL` | text | unique link to the post; `/reel/` in the link marks a reel |
| `Text` | text | caption with hashtags and emoji; 20 posts have no text; some captions contain tool placeholder text |
| `Post Created Time` | datetime | publication time; **no time zone is given** |
| `Comments Count` | integer | number of comments (median 15, max 13,862) |
| `Share Count` | integer | number of shares (median 16, max 18,101) |
| `Reaction Total Count` | integer | total reactions (median 235.5, max 242,764); equals the sum of the `Reactions` field in every row |
| `Reactions` | JSON text | counts per reaction type (Like, Love, Wow, Care, Haha, Sad, Angry); `{}` in 67 posts |
| `Video View Count` | integer | video views; 0 for non-video posts (median 1,071, max 1.6 million) |
| `Play Count` | integer | video plays; higher than views |
| `Video Post View` | integer | views as recorded for the post; equals `Video View Count` in 92.6% of rows (the notebook uses `Video View Count`) |

## Things to know before interpreting results

- The collection method is unknown (for example keyword search), so the sample may not represent the whole conversation.
- There is no account metadata: creation date, followers, admins or country.
- Views exist only for videos, so reach figures describe video posts.
- Engagement counts were recorded once, at collection time.

## Columns added in the notebook

| Column | Meaning |
|---|---|
| `norm` | cleaned text (no hashtags, emoji or punctuation; lower case) |
| `eng` | reactions + comments + shares |
| `group` | template group of similar texts |
| `theme` | keyword-based content theme |
| `tier` | account tier from the indicator score (Strong, Medium, Weak, Unflagged) |.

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
