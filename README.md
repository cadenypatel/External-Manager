# Equity Manager Tracker

Daily volatility, beta and shock-day behavior for eight large cap SMA managers (four growth, four value), tracked through each manager's public mutual fund or ETF.

Live site: https://cadenypatel.github.io/External-Manager/

## Versions

| | Public site | Local dashboard |
|---|---|---|
| Address | https://cadenypatel.github.io/External-Manager/ | http://localhost:8765/External-Manager/ |
| Built by | GitHub Actions, weekdays | `run_tracker.bat` |
| Data | Yahoo Finance | Yahoo + Eikon holdings, trades and ETF NAVs |

The public site's Holdings & trades section can load Eikon data through `start_eikon_helper.bat` running locally. The key and data stay on the local machine. `config/lseg.local.json` and `private_data/` are git-ignored.

## Managers and proxies

| SMA strategy | Proxy | Peer group | Benchmark |
|---|---|---|---|
| JPMorgan Large Cap Growth | JLGMX (R6) | Growth | S&P 500 (manager's own: R1000 Growth) |
| Goldman Sachs Strategic Large Growth | GSGO (ETF) | Growth | S&P 500 (manager's own: R1000 Growth) |
| Alger Focus Equity | ALZFX (Z) | Growth | S&P 500 (manager's own: R1000 Growth) |
| Cantor Fitzgerald LC Focused | FICIX (R6) | Growth | S&P 500 (manager's own: R1000 Growth) |
| Putnam US LCV Equity Concentrated | PVAL (ETF) | Value | Russell 1000 Value |
| MFS Large Cap Value | MEIKX (R6) | Value | Russell 1000 Value |
| Oakmark Large Cap Value | OANMX (Inst) | Value | Russell 1000 Value (Harris U.S. Large Value SMA; the mutual fund uses the S&P 500) |
| BNYM Newton Dynamic Value | DRGYX (Y) | Value | Russell 1000 Value |

**Alger adjustment:** ALZFX holds ~9–10% in private companies the SMA can't own. Their stale marks understate the fund's volatility, so the tracker strips them out using Level 3 weights from SEC N-PORT filings (`config/private_sleeves.json`, refreshed by `python tracker/private_sleeve.py`). The raw NAV is kept as `ALZFX_NAV`.

## Methodology

- Growth and value managers are ranked only against their own peer group.
- Each manager is compared to its stated benchmark, the S&P 500 and its Russell 1000 style index (total-return indexes, not ETFs).
- End-of-day data only: NAV for mutual funds, 4pm close for ETFs. With Eikon connected, GSGO and PVAL use official NAVs.

**Metrics**
- **Shock days:** dates in `EVENTS`, plus any day in the last year the S&P 500 moved 3σ+ vs. its prior 60-day volatility. Shows return vs. benchmark, move in sigmas, pre-event vol/beta/downside capture, beta-explained vs. residual return, and the path from day −5 to +10.
- **Current risk:** 20-day, 60-day and 1-year vol, beta, correlation, tracking error, up/down capture, max drawdown, returns.
- **Time series:** 20-day rolling vol and cumulative return.
- **Holdings & trades (Eikon):** dated Lipper snapshots; adds, trims, new and exited positions, net of fund flows.

## Setup

1. `pip install -r requirements.txt`
2. In Eikon, search `APPKEY`, register an app with **Eikon Data API**, and copy the key.
3. Copy `config/lseg.example.json` to `config/lseg.local.json` and paste in the key.
4. Run `check_eikon.bat` to test which fields your subscription returns (report in `private_data/lseg_check_report.txt`).

## Daily use

Run `run_tracker.bat` with Eikon open (after ~8pm ET or the next morning). It refreshes prices and holdings, rebuilds the data and Excel workbook, and opens the dashboard. `open_dashboard.bat` opens it without refreshing. Without Eikon, everything except holdings still updates.

To change managers or shock days, edit `FUNDS` and `EVENTS` in [`tracker/manager_vol_tracker.py`](tracker/manager_vol_tracker.py). Missing Lipper IDs go under `"ids"` in `config/lseg.local.json`.

## Daily email report

`.github/workflows/daily-email.yml` posts a `daily-report` GitHub issue at 4:00 AM CT each day (weekends and holidays repeat the last close). It covers a market snapshot, notable S&P 500 days, peer tables, the latest shock day and the site's charts, using Yahoo data only.

- A Gmail Apps Script (`tools/forward_reports.gs`) triggers the run, retries if it's late, keeps the public site current, and sends an alert if either falls behind. It needs a fine-grained GitHub token saved as the `GITHUB_TOKEN` script property.
- Chart images are stored on the `report-assets` branch.
- Test: **Actions → Daily email report → Run workflow**. Preview locally: `python tracker/daily_report.py --issue-md report.md`.

## Caveats

- Public funds are proxies. Actual SMA accounts differ in cash, fees, restrictions, tax-loss harvesting and trade timing.
- Daily NAVs miss intraday moves that reverse before the close.
- GSGO history starts Nov 17, 2025 (mutual fund to ETF conversion).
- Eight managers is too few for cross-manager correlations to be statistically meaningful.
- Eikon/Lipper data is licensed and is not published.

For internal research only. Not investment advice.
