# Statistics and A-B tests cheat sheet (Data analysis: SQL, pandas, Power BI, DAX, statistics)

Free cheat sheet by Omar Koryakin. PDF version: [statistics-and-a-b-tests-cheat-sheet.pdf](statistics-and-a-b-tests-cheat-sheet.pdf). Full course: [Data Analyst Bootcamp: SQL, Python & Power BI, Real Projects](https://www.udemy.com/course/data-analyst-bootcamp-sql-python-power-bi-real-projects/?referralCode=BF117AEA4BF3EC14A1E9).

# Statistics and A/B tests cheat sheet

> Spread, intervals, tests, A/B tests, correlation and the quality numbers. Sections 9 and 29 to 31.

Statistics in this course always answers a business question: is the new steel really harder, is the line on target,
did the new checkout work. This sheet has the code we use for each question, with scipy and statsmodels, and the one
sentence I want you to remember next to each result. The table names come from the lessons' first cells: `orders`
(U29L06), `luso` and `nordic` (U9L05), `checks` (U29L07), `defects` (U30L04), `lane` (U31L02) and `discs` (U9L06).

<!-- t:py -->
```python
import math
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats
from statsmodels.stats.proportion import proportions_ztest, confint_proportions_2indep, proportion_confint
from statsmodels.stats.proportion import proportion_effectsize
from statsmodels.stats.power import NormalIndPower
from statsmodels.formula.api import ols
```

## Describe a number before you trust it (U9L02, section 29)

| Question | Code | Read it as |
|---|---|---|
| The centre | `x.mean()`, `x.median()` | a mean far above the median means a few very big values |
| The spread | `x.std()`, `x.var()` | the typical distance from the mean |
| The middle half | `x.quantile([0.25, 0.5, 0.75])` | a quarter of the values sit below the first cut point |
| Everything at once | `x.describe()` | count, mean, std, min, quartiles, max |
| How lopsided | `x.skew()` | 0 is symmetric; order values have a long right tail |
| How unusual one value is | `z = (1.84 - mean) / sd` | how many standard deviations from the mean |
| The share above it, on the bell | `1 - stats.norm.cdf(z)` | check it against a real count: `(two >= 1.84).sum()` |

Variance by hand is the squared gaps from the mean, added up and divided by n minus one: `squares.sum() /
(len(five) - 1)`. pandas does the same with `five.var()` and `five.std()`.

## How sure is an average: intervals and sample size (U29L05 to U29L08)

<!-- t:py -->
```python
y2025 = orders[orders["order_date"].dt.year == 2025]["order_value"]
n, mean, sd = len(y2025), y2025.mean(), y2025.std()
se = sd / n ** 0.5
lo, hi = stats.t.interval(0.95, n - 1, loc=mean, scale=se)
print(round(lo), round(hi))

sd = checks.groupby("press")["thickness_mm"].std()

def discs_needed(sd, margin, z=1.96):
    return (z * sd / margin) ** 2

n = math.ceil(discs_needed(sd["PR-02"], 0.005))
print(n, round(1.96 * sd["PR-02"] / n ** 0.5, 5))
```

| Remember | Why |
|---|---|
| The interval's scale is the standard error, `sd / n ** 0.5` (or `stats.sem(x)`) | with `scale=sd` the interval is far too wide: that is the spread of single orders, not of the average |
| Averages of 30 values are close to a bell even when single values are lopsided | the central limit theorem; it is why intervals work for order values |
| Four times the sample halves the margin | the margin shrinks with the square root of n |
| Always round a sample size up | `math.ceil`, never `int`: 20.9 discs means 21 |
| An interval for a share | `proportion_confint(late, n)` |
| A sample must come from the whole period | a lab sample from one day says nothing about the month |

## Is a difference real? Tests (U9L05, section 30)

<!-- t:py -->
```python
full = stats.ttest_ind(luso, nordic)
print(full.pvalue)

z, p = proportions_ztest(count=[197, 114], nobs=[1947, 1628])
print(round(z, 2), round(p, 4))

table = pd.crosstab(defects["defect_code"], defects["press"])
chi2, p, dof, expected = stats.chi2_contingency(table)
print(round(chi2, 2), round(p, 3))
```

| The question | The test |
|---|---|
| Two averages, such as hardness of two steels | `stats.ttest_ind(nordic5, luso5)` |
| Two averages, spreads not alike | Welch's: `stats.ttest_ind(be, fr, equal_var=False)` |
| Two groups, lopsided values or outliers | `stats.mannwhitneyu(new, old).pvalue` |
| Two shares, such as late orders in two plants | `proportions_ztest(count=[197, 114], nobs=[1947, 1628])` |
| One share against a fair split | `stats.binomtest(n["B"], n.sum()).pvalue` |
| A table of counts, such as defect type by press | `stats.chi2_contingency(table)`; trust it only when every expected count is at least 5 |
| No formula at all | a permutation test: shuffle the labels 10,000 times, `(gaps.abs() >= gap).mean()` |

**The p-value in one sentence.** If there were no real difference, a gap at least this big would turn up by luck this
often. p = 0.03 means 3 times in 100. Below the alpha you chose before you looked, usually 0.05, you call the
difference real. Above it, the difference is not proven, which is not the same as proven absent.

## The A/B test, start to finish (U30L05 to U30L10)

1. **Write the plan before the data:** the one measure (buyers per visitor), the unit (visitors, not visits), the
   alpha, the planned length, and a guardrail such as "the average order value must not fall".
2. **Size it in advance** with power: how many visitors to catch the uplift you care about.
3. **Check the split** is fair before reading any result: `stats.binomtest(n["B"], n.sum()).pvalue`.
4. **Clean the bots** you can name: `clean = visitors[visitors["visits"] <= 100]`.
5. **Test on the unit of the plan** and give the range of the uplift, not only the p-value.
6. **Check the guardrail** and decide on the planned date, never on the first good-looking day.

<!-- t:py -->
```python
z, p = proportions_ztest(count=[63, 46], nobs=[7599, 7766])
print(round(z, 2), round(p, 4))
lo, hi = confint_proportions_2indep(63, 7599, 46, 7766)
print(round(lo * 100, 2), round(hi * 100, 2))

old = 46 / 7766
h = proportion_effectsize(old + 0.01, old)
n = NormalIndPower().solve_power(effect_size=h, alpha=0.05, power=0.8)
print(round(n))
```

| A/B trap | What it does | Do this |
|---|---|---|
| Counting visits or orders instead of visitors | one keen visitor counts many times, p looks smaller than it is | the unit of the plan: `COUNT(DISTINCT s.visitor_id)` |
| Peeking every day and stopping at the first p under 0.05 | many looks find luck sooner or later | test once, on the planned date |
| A test too short for the uplift you hope for | a real quarter-point uplift is caught less than half the time | `NormalIndPower().solve_power(...)` before you start |
| A bot burst in the data | thousands of sessions from a few visitors | find them first, remove them by a rule you can state |
| Testing many measures and reporting the one that won | with twenty measures and nothing behind them, one wins about 64 times in 100 | one main measure, named in the plan; for several tests divide alpha by their number |

## Relationships: correlation and regression (section 31)

<!-- t:py -->
```python
r = lane["weight_kg"].corr(lane["freight_cost_eur"])
rho = lane["weight_kg"].corr(lane["freight_cost_eur"], method="spearman")
model = ols("freight_cost_eur ~ weight_kg", data=lane).fit()
print(model.summary(slim=True))
print(round(r ** 2, 3), round(model.rsquared, 3))
```

| Piece | Read it as |
|---|---|
| `corr()` (Pearson) | how close the points are to a straight line, from -1 to 1 |
| `method="spearman"` | the same on ranks: for curves that only go one way, and for outliers |
| `ols("y ~ x", data=d).fit()` | the straight line with the smallest squared misses |
| `model.params`, `model.conf_int()` | the slope and its 95 percent interval: one more kilo adds this many euros |
| `model.rsquared` | the share of the ups and downs the line explains; with one predictor it is r squared |
| `C(machine)` in a formula | a column of labels, treated as categories, not as numbers |
| `np.log(y) ~ np.log(x)` | percent changes, when costs grow slower than weight |
| `model.resid` | each point's miss; plot it against `model.fittedvalues` to find outliers and curves |

Going up together is not causing. Before a correlation becomes a decision, ask what else differs between the groups
(confounding), whether the mix of products explains it (Simpson's paradox), and never predict far outside the range of
the data you fitted.

## Quality numbers: control charts and capability (U9L06, U9L07)

<!-- t:py -->
```python
daily = discs.set_index("measured_at")["thickness"].resample("D").mean()
daily = daily.dropna()
centre = daily.mean()
step = daily.diff().abs().mean()
ucl = centre + 2.66 * step
lcl = centre - 2.66 * step
daily[(daily > ucl) | (daily < lcl)].round(4)

good = discs[discs["measured_at"] >= "2026-09-21"]["thickness"]
mean = good.mean()
sigma = good.std()
usl = 1.85
lsl = 1.75
cp = (usl - lsl) / (6 * sigma)
cpk = min(usl - mean, mean - lsl) / (3 * sigma)
print(round(cp, 2), round(cpk, 2))
```

| Number | Meaning |
|---|---|
| Control limits, `centre ± 2.66 × average moving range` | what the process does by itself; a point outside says something changed |
| Spec limits, 1.750 and 1.850 mm | what the customer's drawing allows; they come from the drawing, never from the data |
| Cp | could the spread fit inside the spec, if the process were centred |
| Cpk | does it fit, where the process really sits; customers often ask for 1.33 or more |
| Cpk lower than Cp | the process is off centre |

