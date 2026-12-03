# Can money numbers predict unemployment?
Data Science Bootcamp, Fall 2026 · Finance & Economics Time-Series Analysis

## The question
Can 4 numbers about the economy help us guess the US unemployment rate, month by month, from 2000 to 2008?

1. **Inflation (CPI):** how fast prices go up.
2. **Fed funds rate:** the interest rate the central bank sets.
3. **S&P 500:** the price of 500 big US stocks.
4. **Real GDP:** how much stuff the whole country makes.

## The answer
**Yes, a little.**

* Our best model is a **VAR**. It predicts all 5 numbers together.
* 6 months ahead, it misses by **0.52 points** on average.
* Just guessing "same as today" misses by **0.64 points**.
* So VAR is about **19% better**. It is also better 1 month ahead (23%) and 3 months ahead (33%).

**Falling stocks are a warning sign.**
* Normally, unemployment is higher 6 months later **46%** of the time.
* If stocks fell over the past year, it is **79%**.

**Fed rate cuts are the strongest warning.**
* The link is strongest about **5 months** ahead.

## How we did it
1. **Get real data.** We used FRED and Yahoo Finance.
2. **Clean it.** We checked for missing values, repeated dates, gaps and outliers. We found 6 strange months. All were real events, like the 2008 crash, so we kept them.
3. **Line it up.** Some data is daily, some monthly, some every 3 months. We made one row per month.
4. **Make features with SQL.** For example, how much prices or stocks grew in the last 12 months.
5. **Explore.** Charts, correlations, probability, and lead-lag (how far ahead each number warns us).
6. **Split by time.** Learn from 2001 to 2006. Test on 2007 to 2008, the financial crisis.
7. **Predict.** Linear regression, polynomial regression and VAR for the rate. Naive Bayes, logistic regression and perceptron for "will it go up?"
8. **Score.** MAE, RMSE and MAPE. Every model must beat the lazy "same as today" guess.

## What did not work
* **The curvy polynomial model overfit.** It missed by twice as much as a straight line.
* **All models were too sure of themselves in 2008.** The crisis was worse than anything they learned from.

## Files
| File | What it is |
|---|---|
| `UnemploymentForecast.ipynb` | **The main notebook.** Start here. |
| `SLIDE_NOTES.txt` | Short slide notes. |
| `data/` | The 5 raw data files. |
| `figures/` | All 8 charts from the notebook. |

## Run it
Open the notebook in Jupyter or Google Colab. Run all cells.
It needs: `pandas numpy matplotlib seaborn scipy scikit-learn statsmodels`.
