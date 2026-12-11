# Does Holding Longer Reduce the Chance of Losing Money?

**Loss frequency across holding periods in 155 years of U.S. stock market data**

Pawat (Palm) Punnaket · Human Centered Design & Engineering, University of Washington · HCDE 410 Final Project, 2026

People invest for goals with deadlines: tuition next year, a down payment in a few years, retirement in decades. Advice about stocks is usually backed by *average* returns, but someone with a deadline needs to know something different: **how often would I have ended up with less than I put in, and how bad was the worst case?** This project answers that question with historical U.S. stock market data, for holding periods from 1 month to 20 years, before and after inflation.

The full report, with code, figures, discussion, limitations, and reflection, is in **[`final_report.ipynb`](final_report.ipynb)**.

> This is an educational analysis of historical data. It does not predict future returns and is not financial advice.

## Questions and short answers

- **RQ1: How often did a one-time investment end at a loss, by holding period?** --> Less often the longer it was held: **37.9%** after 1 month, **28.5%** after 1 year, **16.0%** after 3 years, **11.0%** after 5 years, **3.1%** after 10 years, and **0%** after 20 years (1,629 start months, Jan 1871 – Sep 2006, total return with dividends reinvested).
- **RQ2: How did the typical and worst outcomes differ?** --> The median value of \$1,000 grew from \$1,106 after 1 year to \$4,809 after 20 years. The worst cases did **not** shrink in step with the loss rate: the deepest loss was over **3 years (−78.6%, \$1,000 → \$214, starting July 1929)**, and every worst case started in 1929–1931. Losses cluster around a few crashes: every losing 10-year period ended in either the 1929 crash or the 2008 financial crisis, and getting back to the old peak took up to **15 years** after 1929 (in dollars) and **12–13 years** after the 1973 and 2000 peaks (in buying power).
- **RQ3: Do inflation or the modern era (1957 onward) change the answers?** --> After inflation, losses were more common at every holding period. At 10 years, about **1 in 8** periods lost purchasing power (**1 in 6** since 1957), versus about 1 in 32 that lost dollars. Including recent start months (2008, 2020, 2022) changed loss rates by 1.3 percentage points or less.
- **Hypothesis (H1): longer holding periods have lower loss rates.** --> **Supported** in the main comparison and in 4 of 5 versions. The exception: 1957 onward after inflation, where the loss rate rose from 3 years (21.3%) to 5 years (24.4%). Dollar losses still fell over that step; the rise came from dollar gains that inflation erased.

![Figure 1: how often a one-time investment ended at a loss, by holding period](figures/fig1_loss_rate_by_holding_period.png)

## Data

| | |
|---|---|
| **Dataset** | *Standard and Poor's (S&P) 500 Index Data including Dividend, Earnings and P/E Ratio*, DataHub core datasets |
| **Source** | https://github.com/datasets/s-and-p-500 (file `data/data.csv`), downloaded December 6, 2026 |
| **Original source** | Robert J. Shiller, *U.S. Stock Markets 1871–Present and CAPE Ratio*, https://shillerdata.com/ |
| **Data file used** | [`data/data.csv`](data/data.csv): monthly, January 1871 – December 2026, 1,872 rows (full dataset, unmodified) |
| **Columns used** | `Date`, `SP500` (average of daily closing prices for the month), `Dividend` (annual rate), `Consumer Price Index` |
| **Period analyzed** | January 1871 – September 2026 (the last month with complete dividend data) |

**License / terms of use:**
- **Data:** Open Data Commons Public Domain Dedication and License ([ODC-PDDL-1.0](https://opendatacommons.org/licenses/pddl/1-0/)), as stated by DataHub. Shiller's own website does not state a license for his spreadsheet. DataHub notes this and says it *believes* the data can be treated as public domain. I use the DataHub copy because it has an explicit open license, credit Shiller as the original source, and do **not** include Shiller's original `ie_data.xls` in this repository. See Section 4.1 of the report.
- **Trademark:** "S&P 500" is a trademark of S&P Dow Jones Indices. This project is not affiliated with S&P.
- **Code:** MIT License (see [`LICENSE`](LICENSE)).

## Method in brief

1. Build a **total-return index** from monthly prices and dividends (dividends reinvested), plus an **inflation-adjusted** version using CPI.
2. Simulate a one-time investment starting in **every month**, held for 1 month, 6 months, 1 year, 3 years, 5 years, 10 years, and 20 years.
3. For each holding period, report how many periods **ended at a loss**, the median, the worst and best outcomes, and what **\$1,000** became.
4. **Main comparison:** only start months where all seven holding periods are complete (Jan 1871 – Sep 2006), so every holding period is judged on the same entry dates. **Sensitivity checks:** all available start months, inflation-adjusted, and 1957 onward (nominal and inflation-adjusted).
5. **Which crashes drive the losses:** find every drop of 20% or more from a previous peak, measure how long it took to get back to that peak, and match each losing period to the drop it ended in.
6. **Descriptive statistics only.** Overlapping periods are not independent, so there are no significance tests. The report shows how few non-overlapping periods the long holding periods rest on (for example, only 7 separate 20-year periods).

My total-return calculation matches the *Real Total Return Price* column in Shiller's own spreadsheet (correlation ≥ 0.99998 for every holding period; see Section 4.5 of the report).

## Repository contents

| Path | What it is |
|---|---|
| [`final_report.ipynb`](final_report.ipynb) | **Final report (A7):** all text, code, tables, and figures |
| [`data/data.csv`](data/data.csv) | Full dataset used in the analysis (DataHub copy of Shiller's data) |
| [`figures/`](figures/) | The four report figures as PNGs, generated by the notebook |
| [`A4 Final Project Preliminary Proposal.ipynb`](A4%20Final%20Project%20Preliminary%20Proposal.ipynb) | My proposal (A4) and project plan (A5). These used a Kaggle SPY dataset (2005–2017); the report explains why I switched data. |
| [`requirements.txt`](requirements.txt) | Python packages needed to run the notebook |
| [`LICENSE`](LICENSE) | MIT License for the code |

## How to re-run

1. Use Python 3 and install the packages (plus Jupyter, to open the notebook). Tested with Python 3.14.2, pandas 3.0.6, numpy 2.5.4, and matplotlib 3.11.2:
   ```bash
   pip install -r requirements.txt jupyter
   ```
2. Open `final_report.ipynb` from the repository's main folder (the notebook reads `data/data.csv` using a relative path) and choose **Run All**.
3. Every table and figure is recalculated from `data/data.csv`, and the figures are saved again to `figures/`. All analysis settings (end date, holding periods, \$1,000 investment) are in one setup cell near the top of Section 4.
4. *Optional:* the cross-check against Shiller's spreadsheet (Section 4.5) runs only if you download `ie_data.xls` from https://shillerdata.com/, save it as `data/ie_data.xls`, and install `xlrd`. Without it, that cell prints a message and skips; the rest of the notebook is unaffected.

## Main limitations

U.S. market only (one of the best-performing markets of the period, so results likely look better than markets in general); monthly *average* prices smooth short-term drops; data before 1957 is reconstructed and was not investable through index funds; no taxes, fees, or trading costs; a one-time investment rather than regular contributions; only the end value is measured, not drops along the way; and the past does not predict the future. See Section 6.3 of the report for the full list.

## Use of AI

I used Claude to help plan and structure this report before I began writing or analyzing the data. I made all design decisions myself, including how to present the data visually, and used Claude to help write the Python code that produced the graphs and charts. I wrote all of the report’s Markdown content myself. Before submitting, I also used Claude to check my spelling, grammar, and Markdown syntax.
