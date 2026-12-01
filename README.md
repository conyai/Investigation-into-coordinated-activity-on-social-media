# Coordinated Behavior Analysis

Investigation of possible coordinated inauthentic behaviour (CIB) in a
dataset of Facebook posts about Iran.

## Goal
Identify groups of accounts whose activity looks coordinated rather than
organic, and support each flag with measurable indicators.

## Data
`posts.csv`: posts with account IDs, timestamps and engagement metrics
(38 accounts).

## Approach
- Exploratory analysis of the dataset with pandas
- Posting-time patterns: bursts and synchronized publishing
- Content similarity: repeated or near-identical posts
- Engagement anomalies across accounts
- Scoring accounts by combined indicators

## Outputs
- `report/`: analytical report
- `output/flagged_accounts.csv`: suspicious accounts with supporting indicators
- `figures/`: charts used in the report

## Structure
```
├── data/
├── figures/
├── output/
├── report/
├── README.md
└── trementum.ipynb
```
