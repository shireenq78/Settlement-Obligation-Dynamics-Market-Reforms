# Data

**The raw data are not included in this repository.** They were compiled from NSE, NSE Clearing, NSDL and SEBI publications, which are subject to their publishers' terms of use. This file explains where each series comes from and how to rebuild the input file. Once the file is in place, the notebook reproduces every result in `outputs/`.

## Input file the code expects

```
data/raw/Dataset_Final.xlsx
```

- One row per trading (settlement) day, **1 January 2020 to 12 June 2026**: 1,558 rows after weekend special sessions are removed.
- All values in **₹ crore**, except the two volatility series.
- Three sheets with the column names shown below. The names must match exactly; otherwise, edit Section 0b of the notebook.

### Sheet `Data`

| Column | Notebook name | Description | Source |
|---|---|---|---|
| `SettlementDate` | Date | Settlement (pay-in) date | NSE Clearing settlement calendar |
| `FundsPayin` | F | Funds pay-in, NSE cash market, ₹ crore | NSE Clearing Ltd (NCL): daily settlement statistics, Capital Market segment |
| `SecuritiesPayin` | S | Securities pay-in, NSE cash market, ₹ crore | NSE Clearing Ltd (NCL): daily settlement statistics, Capital Market segment |
| `CMVolume` | V | Cash-market turnover, ₹ crore | NSE: Capital Market segment daily turnover (market turnover / historical reports) |
| `NIFTYVols` | NV | Daily volatility of the NIFTY 50 | NSE: daily volatility report, Capital Market |
| `VIX` | VIX | India VIX closing value | NSE: Historical Data – India VIX |

### Sheet `Stock Liquidity`

The same columns as `Data` (with `Date` instead of `SettlementDate`, plus a `Day` column), and the following:

| Column | Description | Source |
|---|---|---|
| `HDFC Value` | Daily traded value, HDFC Bank, ₹ crore | NSE: security-wise historical data / CM bhavcopy |
| `Reliance Value` | Daily traded value, Reliance Industries, ₹ crore | " |
| `Infosys Value` | Daily traded value, Infosys, ₹ crore | " |
| `Sun Pharma Value` | Daily traded value, Sun Pharmaceutical, ₹ crore | " |
| `Bajaj Auto Value` | Daily traded value, Bajaj Auto, ₹ crore | " |

These five Nifty-50 stocks come from different sectors and were chosen on the supervisor's advice. Their sum (**LIQ**) is the stock-liquidity proxy for RQ3.

### Sheet `Investor Type`

| Column | Description | Source / construction |
|---|---|---|
| `Daily Settlement Date` | Settlement date | |
| `CMVolume` | Same as in `Data` | |
| `FII_Gross` | FII/FPI gross purchases + gross sales, cash market, ₹ crore | NSE: FII/FPI & DII trading activity, Capital Market segment (FPI classification based on NSDL PAN data) |
| `FII_Ratio` | `FII_Gross / CMVolume` | Constructed |
| `Non_FII_Ratio` | `1 − FII_Ratio` | Constructed |

### Optional sheet `Policy_Dates`

This sheet is not needed. If it is missing, the notebook uses the same dates, which are written into Section 0b (`MARGIN_FALLBACK`, `OTHER_POLICY_DATES`).

| Event | Effective date | Source |
|---|---|---|
| Penalty for short collection of upfront margin, cash segment | 2020-09-01 | SEBI circular SEBI/HO/MIRSD/DOP/CIR/P/2020/146 |
| Peak margin Phase 1 / 2 / 3 / 4 (25% / 50% / 75% / 100%) | 2020-12-01 / 2021-03-01 / 2021-06-01 / 2021-09-01 | SEBI circular SEBI/HO/MRD2/DCAP/CIR/P/2020/127 |
| Derivatives-only margin change (placebo) | 2022-08-01 | SEBI/HO/MRD2/DCAP/P/CIR/2022/60 |
| Derivatives-only margin change (placebo) | 2023-05-02 | SEBI/HO/MRD/MRD-PoD-2/P/CIR/2023/016 |
| T+1 phase-in starts / T+1 complete | 2022-02-25 / 2023-01-27 | NSE–BSE joint press release on T+1 implementation (Nov 2021) |
| Optional T+0 beta | 2024-03-28 | SEBI circular on the beta version of T+0 settlement (21 Mar 2024) |

## Where to download

| Source | Website |
|---|---|
| NSE Clearing – settlement statistics | https://www.nseclearing.in and NSE → Resources → Historical reports (Capital Market) |
| NSE – historical reports, Capital Market (turnover, daily volatility, bhavcopy) | https://www.nseindia.com/static/resources/historical-reports-capital-market-daily-monthly-archives |
| NSE – India VIX historical data | https://www.nseindia.com/static/products-services/indices-indiavix-index |
| NSE – FII/FPI & DII trading activity | https://www.nseindia.com/reports/fii-dii |
| SEBI – circulars | https://www.sebi.gov.in/legal/circulars |

## How to rebuild the file

1. Download each series for 1 Jan 2020 – 12 Jun 2026 from the sources above.
2. Put them in one workbook with the three sheets and the column names shown above, all dated by **settlement date**.
3. Save it as `data/raw/Dataset_Final.xlsx`.
4. Run `code/Shireen_Revised_Analysis_v7.ipynb`. Section 1 checks that the sheets agree (same dates, `FII_Ratio = FII_Gross / CMVolume`, and so on), and flags implausible values.

## Known data issue

On 2023-03-14, `CMVolume` is about 10× below its 21-day median, which gives an FII share of 3.22. That is impossible, because the share must lie between 0 and 1. With `DQ_FIX = True` (the default), the notebook sets V and the FII share for that day to missing.

## Data access

For access to the exact compiled file used in the dissertation, contact the author (see the main README). The file is shared for academic replication only, subject to the publishers' terms.
