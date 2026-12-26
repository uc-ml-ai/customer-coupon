# Customer Coupon Acceptance

## Project Overview

This project analyzes whether drivers accept mobile driving coupons. The data contains survey responses for five coupon types, along with contextual details such as destination, passenger, weather, time, and the respondent's usual restaurant and bar behavior. The target is `Y`: 1 means the respondent accepted the coupon by saying “right away” or “later,” and 0 means they declined.

## Data Preparation

- Removed the `car` column because it was over 99% missing and did not provide enough information for analysis.
- Replaced missing `Bar` and `CoffeeHouse` values with `never`.
- Replaced missing `CarryAway`, `RestaurantLessThan20`, and `Restaurant20To50` values with `0`.
- Investigated exact duplicate rows across every column, but did not remove them because the dataset has no person identifier and repeated combinations may represent different respondents.
- Created `bar_coupons` by filtering `data_clean` to observations where `coupon == "Bar"`.

These replacements treat missing frequency responses as no reported visits. This is a transparent analytical assumption, not evidence that the respondent truly never visited the venue.

## Key Findings

- The overall acceptance rate is 56.8% across 12,684 observations.
- Bar coupons are accepted at 41.0%, the lowest rate among the coupon groups examined in detail.
- For bar coupons, respondents who visit bars more than 3 times per month accept at 76.9%, compared with 37.1% for those who visit 3 or fewer times.
- Bar visitors over 25 accept at 69.5% versus 33.5% for all other respondents in the bar-coupon group.
- Coffee-house coupons are accepted at 49.9%. Acceptance is highest with friends (59.7%), partners (57.0%), and at 10 AM (64.1%).

## Recommendations

1. Target bar coupons toward drivers with demonstrated frequent bar visitation.
2. Avoid heavy bar-coupon targeting among respondents with low or no bar frequency.
3. Prioritize coffee-house coupons for friend or partner passengers and daytime situations.
4. Validate these survey findings with a real campaign and monitor acceptance by coupon type and context.

## Repository Contents

- `coupon_acceptance.ipynb`: Complete analysis, visualizations, findings, recommendations, and next steps
- `data/coupons.csv`: Survey dataset used by the notebook
- `README.md`: Nontechnical summary of the project

## Notebook

Open the complete analysis here: [coupon_acceptance.ipynb](coupon_acceptance.ipynb)

The notebook includes data quality checks, descriptive visualizations, bar-coupon comparisons, an independent coffee-house investigation, findings, and next steps.

## Data

The source survey data is stored at `data/coupons.csv`.

## Run Locally

```bash
python -m pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook coupon_acceptance.ipynb
```
