# CAD/USD and WTI crude oil

A Jupyter notebook ([main.ipynb](main.ipynb)) that studies how the CAD/USD exchange rate moves with WTI crude oil prices, using daily data from January 2001 to November 2026.

## Abstract

Regressions of CAD/USD on WTI in levels give R² values as high as 0.9, but they are spurious: the series trend together without being cointegrated over the full sample. In daily changes, and controlling for the US–Canada 10-year yield spread, a $10 rise in WTI goes with the Canadian dollar strengthening by about 0.8 Canadian cents per US dollar. The effect is highly significant but explains only about 6% of daily moves in the exchange rate. It happens on the same day, with no lead or lag in either direction, and it gets stronger when the March–May 2020 oil crash is excluded. Its strength varies over time: it was strong through most of 2004–2019, weaker in the 2020s, and close to zero in 2025–2026. The full conclusion, with caveats, is at the end of the notebook.

## What the notebook does

- regresses CAD/USD on WTI, with and without the US–Canada 10-year bond-yield spread as a control, and shows why the regressions in levels are spurious;
- tests the series for stationarity (ADF) and cointegration (Engle–Granger, Johansen);
- regresses daily changes in CAD/USD on daily changes in WTI, with HAC standard errors;
- fits ARIMA models and cross-correlates their residuals to look for lead–lag effects;
- tracks a rolling one-year beta over time;
- checks that the results hold when March–May 2020 is excluded.

## Data

| Series | Source | API key |
| --- | --- | --- |
| CAD/USD exchange rate (`DEXCAUS`, CAD per USD) | [FRED](https://fred.stlouisfed.org/series/DEXCAUS) | Yes |
| WTI front-month price (`DCOILWTICO`) | [FRED](https://fred.stlouisfed.org/series/DCOILWTICO) | Yes |
| US 10-year Treasury yield (`DGS10`) | [FRED](https://fred.stlouisfed.org/series/DGS10) | Yes |
| Canada 10-year bond yield (`BD.CDN.10YR.DQ.YLD`) | [Bank of Canada Valet API](https://www.bankofcanada.ca/valet/docs) | No |

The data runs to 30 November 2026 and is saved in [data/](data/), so the notebook gives the same results on every run. To download fresh data, set `REFRESH = True` in the notebook's setup cell (and change `END_DATE` to extend the sample).

## Getting a FRED API key

You only need a key to download the data again. The saved data in `data/` works without one.

1. Create a free account at [fredaccount.stlouisfed.org](https://fredaccount.stlouisfed.org).
2. Log in and request a key on the [API keys page](https://fredaccount.stlouisfed.org/apikeys). It's a 32-character string.

The Bank of Canada data needs no key.

## Setup

Requires Python 3.12.

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# only needed to download fresh data:
cp .env.example .env
# then put your key in .env: FRED_API_KEY=...
```

Open `main.ipynb` in VS Code, select the `venv` kernel and run all cells. To use Jupyter in the browser instead, also run `pip install jupyter`. Your `.env` file is git-ignored, so your key isn't committed.

## Data sources

The files in `data/` are extracts of the series below, cut off at 30 November 2026. Rows with missing values were dropped; the data is otherwise unchanged.

- Board of Governors of the Federal Reserve System (US), Canadian Dollars to U.S. Dollar Spot Exchange Rate [DEXCAUS], retrieved from FRED, Federal Reserve Bank of St. Louis; https://fred.stlouisfed.org/series/DEXCAUS
- U.S. Energy Information Administration, Crude Oil Prices: West Texas Intermediate (WTI) - Cushing, Oklahoma [DCOILWTICO], retrieved from FRED, Federal Reserve Bank of St. Louis; https://fred.stlouisfed.org/series/DCOILWTICO
- Board of Governors of the Federal Reserve System (US), Market Yield on U.S. Treasury Securities at 10-Year Constant Maturity, Quoted on an Investment Basis [DGS10], retrieved from FRED, Federal Reserve Bank of St. Louis; https://fred.stlouisfed.org/series/DGS10
- Source: Bank of Canada, Government of Canada 10-year benchmark bond yield [BD.CDN.10YR.DQ.YLD], retrieved from the Bank of Canada Valet API; https://www.bankofcanada.ca/valet/docs

This project is not affiliated with or endorsed by the Federal Reserve, the U.S. Energy Information Administration or the Bank of Canada.
