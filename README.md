# Settlement Obligations and the Weekday Effect: Evidence from India's T+1 Transition and Peak Margin Phases

#### Did Peak Margin and T+1 Reshape the Weekday Rhythm of Settlement Obligations?

Replication package for the paper analyzing whether NSE cash-market settlement obligations, funds pay-in and securities pay-in, follow a day-of-the-week pattern, and whether SEBI's peak margin phases (2020–21) and India's migration from T+2 to T+1 settlement (2022–23) changed their level, volatility and weekday rhythm. It also tests whether these effects differ by stock liquidity and investor type (FII vs non-FII), over January 2020 to June 2026.

---

## What this project does

- **Data checks:** merges the three data sheets, runs cross-sheet consistency checks, and screens out impossible values. For example, CM volume on 14 Mar 2023 implies an FII share above 1, so that value is set to missing.
- **Choice of transformation:** compares level, square root and log on residual diagnostics and the Taylor power law, and picks **log**. The same transform is used for every variable.
- **Stationarity:** runs ADF, KPSS, Phillips–Perron and Zivot–Andrews tests to find the order of integration and choose the main specification (levels with break dummies, or first differences).
- **Structural breaks:** finds breaks with a sequential Bai–Perron-type procedure using block-bootstrap p-values, and selects the number of breaks globally by BIC/LWZ. Reports bootstrap confidence intervals for the break dates and runs a separate test for a break in the weekday pattern itself.
- **RQ1, T+1:** tests the effect of T+1 on the level, volatility and weekday pattern of pay-ins with event windows, interrupted time series and placebo events. Also tests the T+1 mechanics: trade-date alignment, double-settlement days at the batch switches, and the weekday pattern mapped back to trade weekdays.
- **RQ2, peak margin:** estimates step and dose-response (0→100%) effects of the four peak-margin phases, and tests whether funds and securities obligations respond differently.
- **RQ3, heterogeneity:** looks at stock liquidity (traded value of HDFC Bank, Reliance, Infosys, Sun Pharma and Bajaj Auto) and investor type (FII share of CM volume).
- **Weekday OLS with structural breaks:** estimates models M0–M3 with Newey–West (HAC) standard errors, pairwise contrasts with Holm correction, an F-vs-S stacked system, residual diagnostics, AR(1)-GARCH(1,1)-t robustness, a first-differenced model, volatility controls, and a 54-specification robustness grid with Holm and BH adjustment.

The expiry-day analysis has been **removed** on the supervisor's advice, because no verified NSE/BSE expiry calendar is available.

## Main findings

- **Securities pay-in (S) and combined pay-in (F+S)** show a modest weekday pattern. The only contrast that survives Holm correction is **Monday > Wednesday, about 5–6%** (S: +0.053 log points, Holm p = 0.011; Comb: +0.055, Holm p = 0.014). Break-adjusted weekday Wald p-values are 0.016 for S and 0.023 for Comb.
- **Funds pay-in (F)** shows weaker evidence in the main model (break-adjusted p = 0.079), and no pairwise contrast survives Holm correction.
- **Robustness is mixed.** Across the 54-specification grid, the share of specifications that reject "no weekday effect" at 5% is F 68%, S 37% and Comb 37%. After BH adjustment it is F 59%, S 2% and Comb 0%. Under AR(1)-GARCH(1,1)-t, only the Tuesday coefficients for S and Comb remain significant.
- **The weekday pattern is not stable over time.** Data-driven regime breaks fall on **19 May 2022, 30 Nov 2023 and 9 Dec 2024**. The weekday × regime interactions are jointly significant, and the pattern changes after T+1 was completed.
- **Peak margin:** pay-ins rise with peak-margin intensity (log F +0.28 and log S +0.26 from 0% to 100% enforcement). The placebo derivatives-only margin events also shift pay-in levels, so these effects are **associations, not causal effects**.
- All inference treats the estimated break dates as known, so it is approximate (see the bootstrap confidence intervals for the break dates).

## Repository structure

```
.
├── code/
│   ├── Shireen_Revised_Analysis_v7.ipynb   <- FINAL analysis notebook (run this)
│   └── earlier_versions/                   <- superseded notebooks, kept for the record
│       ├── 01_data_integrity_diagnostics.ipynb
│       └── 02_main_analysis.ipynb          (includes the dropped expiry analysis)
├── data/
│   ├── README.md                           <- data sources and how to rebuild the input file
│   └── raw/                                <- put Dataset_Final.xlsx here (not distributed)
├── outputs/                                <- created by the notebook
│   ├── Consolidated_Results.xlsx           <- every table, one sheet per section + INDEX
│   ├── run_log.txt                         <- full printed log of the run
│   ├── plots/                              <- every figure (PNG)
│   └── model_summaries/                    <- full regression outputs (TXT)
├── paper/                                  <- dissertation draft, assignment, skeleton
├── requirements.txt
├── CITATION.cff
├── LICENSE
├── .env.example
├── .gitignore
└── README.md
```

### Notebook sections

| Part | Sections | Content |
|---|---|---|
| A. Data and preliminaries | 1–8 | Loading and quality checks, raw plots, descriptive statistics, transformation, stationarity, structural breaks and regimes, weekday descriptives |
| B. Policy effects | 9–12 | Common policy model, **RQ1** (T+1), T+1 mechanics, **RQ2** (peak margin) |
| C. Heterogeneity | 13–14 | **RQ3**: stock liquidity, investor type |
| D. Weekday effect | 15–21 | Weekday OLS with breaks, F vs S, diagnostics and GARCH, robustness, differenced model, volatility, full model and robustness grid |
| E. Conclusions | 22–24 | Hypothesis table, summary, Excel export |

## Data

**The raw data are not distributed with this repository.** The series come from NSE, NSE Clearing, NSDL and SEBI publications, which are subject to the publishers' terms of use. [`data/README.md`](data/README.md) lists the exact source of every variable, the column layout the code expects, and how to rebuild the input file.

| Variable | Description | Source |
|---|---|---|
| Funds pay-in (F), securities pay-in (S) | Daily NSE cash-market settlement obligations, ₹ crore | NSE Clearing Ltd: settlement statistics |
| CM volume | Cash-market turnover, ₹ crore | NSE |
| NIFTY volatility, India VIX | Daily NIFTY 50 volatility; India VIX close | NSE |
| Stock traded value | HDFC Bank, Reliance, Infosys, Sun Pharma, Bajaj Auto | NSE |
| FII gross activity and FII share of CM volume | FII/FPI buys + sells; share of CM volume | NSE FII/FPI & DII trading activity |
| Policy dates | Peak margin phases, cash-margin penalty, T+1, T+0 | SEBI circulars; NSE–BSE joint release |

Sample: **1 January 2020 to 12 June 2026, 1,558 trading days**. The `outputs/` folder holds every result from the dissertation run, so the findings can be checked without the raw data.

## Getting started

### Requirements

- Python 3.10 or later
- The packages in `requirements.txt`: numpy, pandas, scipy, statsmodels, arch, matplotlib, seaborn, openpyxl, jupyter

### Reproduce everything

First rebuild `data/raw/Dataset_Final.xlsx` as described in [`data/README.md`](data/README.md). Then:

```bash
git clone https://github.com/<github-username>/<repo-name>.git
cd <repo-name>
python -m venv .venv
# Windows: .venv\Scripts\activate      macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt

cd code
jupyter nbconvert --to notebook --execute --inplace Shireen_Revised_Analysis_v7.ipynb
```

You can also open the notebook in Jupyter or VS Code and choose **Run All**. All results are written to `outputs/`.

### Reproducibility notes

- **Paths are relative.** The notebook reads `../data/raw/Dataset_Final.xlsx` and writes to `../outputs/`, so it runs on any computer after cloning, with nothing to edit.
- **Fixed random seed** (`RANDOM_SEED = 12345`) and **499 bootstrap draws** in every bootstrap step (break tests, block-bootstrap Wald test, break-date CIs). Rerunning gives identical numbers.
- **Run time** is about 2–5 minutes on a laptop. For a quick check, set `N_BOOT = 49` and `RUN_ZA = False` in Section 0b.
- **No API keys or passwords are needed.** The code only reads the local Excel file.

## Where to get help

Open a [GitHub issue](../../issues) and include the notebook section, the error message and your package versions (`pip freeze`).

## Who maintains this project

**Shireen Qulsum**, M.Sc. Economics, XIM University, Bhubaneswar.
Supervisor: **Prof. Golaka C. Nath**.

## Citation

> Qulsum, S. (2026). *Settlement Obligations and the Weekday Effect: Evidence from India's T+1 Transition and Peak Margin Phases* [Replication package]. M.Sc. Economics dissertation, XIM University, Bhubaneswar. https://github.com/<github-username>/<repo-name>

See `CITATION.cff` for machine-readable citation details. GitHub shows a "Cite this repository" button from it.

## License

- **Code:** MIT License (see `LICENSE`).
- **Outputs and dissertation draft:** CC BY 4.0.
- **Data:** remain subject to the terms of the original publishers (NSE, NSDL, SEBI).
