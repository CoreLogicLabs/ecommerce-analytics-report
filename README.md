# E-Commerce Automated Reporting Pipeline

Turn raw e-commerce data into a polished, client-ready report — automatically.

This project takes raw order and ad-spend data and, in a single command,
produces **two deliverables**:

1. An **interactive HTML dashboard** (self-contained, opens in any browser — no
   server, no internet connection required).
2. A **professional multi-page PDF report** (print-ready, corporate styling).

It is built as a demonstration of a productized service: *"give me your data,
get back an automated report."* The analytics layer doesn't just crunch
numbers — it **writes the insights for you** in plain English, highlighting
which channels to scale, which to cut, and where the growth is coming from.

---

## ✨ What it produces

| Deliverable | File | Highlights |
|-------------|------|-----------|
| Interactive dashboard | `output/dashboard.html` | KPI cards with half-over-half deltas, dark "Key Insights" panel, 5 interactive Plotly charts, fully responsive |
| PDF report | `output/report.pdf` | Cover band, executive KPI table, auto-insights, all four charts on a single page, channel & category tables, page numbers |

### Key Insights engine

The standout feature is the **automatic insight generator**. Instead of leaving
the reader to interpret the charts, the pipeline inspects the metrics and writes
recommendations. These three are taken verbatim from the bundled demo report:

> - *Email is the most efficient paid channel at 7.8x ROAS -- the strongest
>   candidate to scale budget into.*
> - *Meta Ads is underperforming at 2.6x ROAS, below the 3.9x paid-channel
>   average -- a candidate for budget reallocation toward higher-return channels.*
> - *Beauty has the highest gross margin at 61.8%, while Electronics earns the
>   most gross profit ($94.9K) -- growing Beauty's volume could lift blended
>   margin.*

These sentences are generated dynamically from thresholds and comparisons, so
the wording adapts to whatever the data actually shows.

Paid channels are judged against the **paid-channel average ROAS** (revenue
from paid channels ÷ ad spend), not the blended ROAS, which also counts free
organic and direct sales and would make every paid channel look weak. The ROAS
charts in both deliverables use the same benchmark, so a bar's colour always
agrees with the written recommendation.

---

## 🚀 Quick start

```bash
# 1. (optional) create a virtual environment
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 2. install dependencies
pip install -r requirements.txt

# 3. run the full pipeline (demo: generates synthetic data first)
python main.py

# ...or report on CSVs already in data/ (your own data)
python main.py --skip-generate
```

Then open `output/dashboard.html` in your browser and `output/report.pdf` in any
PDF viewer.

### Console output

```
================================================================
  E-COMMERCE AUTOMATED REPORTING PIPELINE
================================================================
[12:00:01] Step 1/4  Generating synthetic e-commerce data
  - orders.csv     : 4,198 orders (2026-03-23 -> 2026-06-20)
  - ad_spend.csv   : 270 daily channel rows
[12:00:01] Step 2/4  Computing KPIs and generating insights
  - KPIs computed  : $705.9K revenue, 4,198 orders, 6.3x ROAS
  - Insights       : 10 auto-generated statements
[12:00:02] Step 3/4  Building interactive HTML dashboard
  - dashboard.html : 4,791 KB (self-contained, offline-ready)
[12:00:02] Step 4/4  Building professional PDF report
  - report.pdf     : 165 KB (3 pages)
----------------------------------------------------------------
[12:00:02] Done in 0.68s. Open your reports:
...
================================================================
```

---

## 🧱 Architecture

The pipeline is split into focused, independently runnable modules:

```
ecommerce-analytics-report/
├── generate_data.py   # Realistic synthetic data generator (numpy, seed=42)
├── analytics.py       # KPI engine + auto-insight generator  ← the "brain"
├── build_dashboard.py # Interactive HTML dashboard (Plotly)
├── build_pdf.py       # Professional PDF report (ReportLab + Matplotlib)
├── main.py            # Orchestrates all stages, logs each step
├── requirements.txt
├── README.md
├── data/              # Generated CSVs (orders.csv, ad_spend.csv)
└── output/            # Generated dashboard.html and report.pdf
```

Data flows in one direction:

```
generate_data ──▶ data/*.csv ──▶ analytics.run_analytics() ──▶ ReportData
                                                                  │
                                          ┌───────────────────────┴───────────┐
                                          ▼                                   ▼
                                 build_dashboard.build()             build_pdf.build()
                                          │                                   │
                                          ▼                                   ▼
                                 output/dashboard.html                output/report.pdf
```

`analytics.py` computes everything once and returns a single `ReportData`
object, so both builders render from an identical, consistent source of truth.

Every module also runs standalone for quick iteration, e.g.:

```bash
python generate_data.py     # just regenerate the CSVs
python build_dashboard.py   # rebuild only the dashboard
```

---

## 📊 What gets measured

**Headline KPIs:** total revenue, gross profit, profit after ad spend (gross
profit minus ad spend; shipping, returns and payment fees are not modelled),
total ad spend, orders, average order value (AOV), new-customer rate, blended
ROAS (total revenue ÷ total ad spend), paid-channel ROAS, and gross margin.

**Analyses:**

- **Half-over-half** — the second half of the window vs. the first half, with %
  change on the key metrics. KPI values cover the full period; the delta shown
  beside them is this half-over-half change (labelled "2nd vs 1st half").
- **Channel performance** — revenue, orders, AOV and ROAS per channel
  (Google Ads, Meta Ads, Organic Search, Email, Direct). Email's sending and
  platform costs are modelled as spend, so it gets a ROAS like the ad channels.
- **Category breakdown** — revenue, gross profit and margin per category.
- **Geographic split** — revenue by country.
- **Daily trend** — revenue, orders and a 7-day moving average.

---

## 🗂️ The synthetic data

`generate_data.py` produces a realistic 90-day dataset so the demo is
self-contained. The data is engineered to *look real*:

- a weekly purchasing cycle (mid-week peaks, weekend dips),
- a mild upward growth trend,
- random day-to-day noise,
- channels with deliberately different return profiles so the insight engine has
  meaningful findings to report.

Output is fully reproducible: the generator uses a fixed seed (`numpy`, seed
`42`) and a fixed window ending on 2026-06-20 (`DEFAULT_END_DATE` in
`generate_data.py`), so every run produces the same 4,198 orders and the same
report. The window is fixed because weekday seasonality depends on the calendar
— a window ending "today" would shift the numbers daily.

**Swapping in real data:** replace the two CSVs in `data/` with your own
`orders.csv` and `ad_spend.csv` (matching the column schema below) and run
`python main.py --skip-generate`. Without the flag, step 1 would overwrite your
files with synthetic data. No code changes are required. Any channel that
appears in `ad_spend.csv` is treated as a paid channel.

| `orders.csv` | `ad_spend.csv` |
|--------------|----------------|
| `order_id, date, channel, category, country, device, items, revenue, cogs, new_customer` | `date, channel, spend` |

---

## 🛠️ Tech stack

| Concern | Library |
|---------|---------|
| Data generation & wrangling | **NumPy**, **pandas** |
| Interactive dashboard | **Plotly** (embedded inline — no CDN dependency) |
| Static charts for print | **Matplotlib** |
| PDF generation | **ReportLab** |

Pure Python, no database and no external services. The HTML dashboard is fully
self-contained: the Plotly library is embedded directly in the file, so it works
offline and can be emailed as a single attachment.

---

## 💡 Why this matters (for clients)

Most businesses sit on order data they never turn into decisions. This pipeline
shows how that gap is closed automatically: raw export in, branded report out,
with the analysis written for you. It is straightforward to adapt to a real
store's export, schedule on a weekly cadence, or extend with new KPIs and chart
types.

---

## 📄 License

Released under the [MIT License](LICENSE). The bundled data is entirely
synthetic.
