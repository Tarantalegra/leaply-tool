# Leaply adset decisions: SCALE / KEEP / WATCH / STOP

A small single-page tool that reads an ad-spend export and labels every adset **SCALE**, **KEEP**, **WATCH** or **STOP**, with the rule that fired and the numbers behind it.

It is one self-contained `index.html`: no build step, no dependencies, no server. Everything is calculated in your browser. Your data is not uploaded anywhere (a Google Sheet, if you use the link option, is fetched directly from Google by your browser).

Live page: open the GitHub Pages site of this repository.

## What it expects

Two tables (tabs or CSV files):

- `daily_by_adset`: `date, channel, account, adset, campaign_objective, spend_usd, impressions, clicks, installs, payers, revenue_gross_usd, revenue_net_usd`
- `country_breakdown` (optional): `date, account, country, spend_usd`. It is used only for the compliance check (spend in a country that must stay at zero) and to reconcile spend with the daily table. There is no revenue by country, so ROI by country cannot be calculated.

Column order does not matter, extra columns are ignored, and other column names can be mapped by hand on the page.

## How to load data

The built-in example is **synthetic** and is loaded on start. To use your own data, open the "Data" block on the page and use any of:

1. **CSV files.** Drag `daily_by_adset` and `country_breakdown` into their zones, or click "Choose file". Comma, semicolon or tab separators, decimal comma, UTF-8 with BOM and windows-1251 are all read.
2. **Paste.** Copy the table from Google Sheets or Excel (with the header row) and press `Ctrl+V` on the page.
3. **Google Sheet link.** Paste the sheet URL and press "Load by link". The sheet must be shared as **"Anyone with the link" → Viewer**, and its tabs must be named `daily_by_adset` and `country_breakdown` (the second is optional). The table type is detected from the columns, so a missing tab is reported instead of silently replaced by another one. This works only when the page is opened over `http(s)://` (for example the GitHub Pages site), not from a local `file://` copy, because Google does not allow cross-origin reads from `file://`.

## How the metrics are calculated

All aggregates are sum / sum over the selected period (never an average of daily percentages). A zero denominator is shown as "n/a", not as 0.

- Net ROI = net revenue / spend - 1
- CPA (cost per payer) = spend / payers
- CPI = spend / installs of `campaign_objective = app_install` rows only. For web-funnel adsets it is "n/a" (payment happens before the install); in the totals it is calculated from the app_install rows only, and "n/a" if there are none
- Target CPA (for +30% net ROI) = (net revenue per payer) / 1.3. Each adset with at least 10 payers in the period gets its **own** target from its own net revenue per payer; adsets with fewer payers use the **average** target (all adsets together, for the period). The CPA bands below (1.3x and 2.0x) are measured against whichever target was used, and the table shows which one ("own" / "average"). The zero-payer stop-loss and the minimum learning budget always use the average target.
- Dynamics compare the period with the previous period of the same length

## Status rules in plain words

Checks run in this order: **STOP → WATCH → SCALE → KEEP**. The first rule that matches wins, and the page shows which rule fired and which numbers were compared with which thresholds. All thresholds are editable on the page.

The optimisation event is *payers* for `web_quiz_purchase` campaigns and *installs* for `app_install` campaigns. An adset needs at least **50 events** in the period before it can be judged.

- **STOP**
  - CPA is at least **2.0 × the target CPA** and there are at least 50 events; or
  - there are no payers and the spend is already at least 2 × the target CPA.
- **WATCH**
  - fewer than 50 events: still learning; or
  - 50 or more events but no payers yet, and spend is below 2 × the target CPA: too early to judge; or
  - CPA is between **1.3 × and 2.0 ×** the target, or forecast ROI is below 0: optimise (cut the budget, refresh creatives).
- **SCALE**
  - forecast net ROI is at least **+30%**, at least 50 events, and the adset is not flagged ↓. Suggested step: +20% budget, faster if CPA stays stable for 2-3 days, slower if it rises.
- **KEEP**
  - everything else with at least 50 events: in profit but below the target, or above the target but flagged ↓.

**↓ flag (trend).** An adset gets ↓ when its ROI fell by at least 10 percentage points more than the median of the other active adsets, or its CTR fell by 30% or more. The flag never creates a STOP; it only blocks SCALE.

**Inactive adsets** have no spend on the last day of the period or none in the period at all; they get no status and are shown in a separate block. That covers adsets with rows in the period but none on its last day, and those with no rows at all in the period (for example spend only in the previous period). For the latter the block shows the channel, the last date they spent, and spend and net ROI for the previous period. An adset that starts only after the period ends is not shown as inactive.

**LTV multiplier.** Two choices: "1.0x" and "own" (a custom value).

1,0 — лише перша оплата (базове припущення). "Свій" — якщо знаєте реальний множник доходу з продовженнями. Скільки потрібно кожному адсету до +30% — колонка "Потрібний множник".

**Compliance.** Any spend in the US inside an account that must have none is shown as a red banner with the amount, regardless of the status. Such accounts are found by name (the name contains "noUS", case-insensitive); you can also list accounts by hand (comma-separated) in the thresholds panel. If there are no such accounts the page says "no accounts with a US ban found - the check does not apply" instead of claiming there is no spend; an account you typed that is not in the data is reported as missing, never as clean.

Statuses are recommendations for a human, not automatic actions.

## Limits

- Guides, not exact lines: even with 50 events CPA varies by roughly ±14% by chance, so the 1.3x and 2x bands are guides; that is why there is a WATCH band between KEEP and STOP.
- Small samples: the 50-event threshold is a rule of thumb, not a statistical test.
- No rebills or LTV in the data; the multiplier is an assumption you set.
- No revenue by country; platform attribution is taken as reported.
- Data comes in through CSV, a paste from a spreadsheet, or a Google Sheet link (access "Anyone with the link"), not through ad-platform APIs.
