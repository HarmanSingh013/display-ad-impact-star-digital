## Measuring Display Ad Impact: A Causal Analysis of Star Digital's Campaign

Digital display advertising is commonly evaluated using last-touch attribution or simple conversion comparisons, both of which conflate ad effectiveness with pre-existing user intent. This project applies causal inference methods to Star Digital's randomized advertising experiment to estimate the true incremental impact of display ad exposure on purchase behavior.

---

## Problem Statement

Star Digital ran a randomized controlled experiment where users were assigned to either see the company's display ads (treatment) or a charity ad placebo (control). The question is whether exposure to Star Digital's ads caused a statistically significant increase in subscription purchases, and whether the effect varied by the number of impressions shown.

---

## Scope of Work

- Analyze the randomized experiment data to estimate the Average Treatment Effect (ATE) of display ad exposure
- Conduct balance checks to validate randomization quality across treatment and control groups
- Apply regression analysis to estimate the ad's effect on purchase probability
- Investigate whether more ad impressions (frequency) increased purchase likelihood
- Assess the statistical significance and practical magnitude of estimated effects

---

## How I Achieved It

The analysis leveraged the experimental design to establish a clean causal identification strategy. Balance checks confirmed that the randomization successfully equalized pre-treatment characteristics across groups. OLS regression was used to estimate the treatment effect, with controls added to improve precision. Heterogeneous effects by impression frequency were examined to test whether marginal impressions had diminishing or increasing returns.

The full analysis is documented in `star_digital_display_ad_analysis.pdf`.

---

## Technical Stack

- Analysis: Randomized controlled experiment, OLS regression, hypothesis testing, balance checks
- Documentation: `star_digital_display_ad_analysis.pdf`

---

## Results

Display ad exposure had a statistically significant positive effect on purchase probability. The effect was robust across multiple model specifications. Analysis of impression frequency suggested that additional exposures beyond a threshold had diminishing marginal returns on conversion, providing actionable guidance for ad frequency capping decisions.
