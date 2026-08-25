# Road Safety Insights: A Data-Driven Look at When, Where, and Why Accidents Happen

An end-to-end exploratory analysis and modeling project on road traffic accidents,
built to surface patterns that could inform enforcement, infrastructure, and
public-awareness decisions. The pipeline covers data generation, EDA,
geospatial clustering, and a decision-tree severity model.

> **On the data:** this repo ships with a synthetically generated dataset
> (`scripts/generate_dataset.py`, fixed seed) rather than a redistributed
> copy of a licensed dataset. Its distributions are anchored to widely
> reported real-world patterns (weekend/alcohol spikes, two-wheeler
> over-representation, driver error as the dominant fault category, etc.)
> so the analysis techniques and takeaways below are representative, while
> keeping the repo fully self-contained and reproducible — clone it, run
> the generator, and every chart regenerates from scratch.

## Project structure

```
road_safety_project/
├── data/
│   └── accidents.csv              # generated dataset (8,000 records, 2018-2023)
├── scripts/
│   ├── generate_dataset.py        # builds data/accidents.csv
│   └── analysis.py                # EDA, clustering, decision tree, all charts
├── output/                        # all generated charts + model report
└── README.md
```

## How to run

```bash
pip install -r requirements.txt
python scripts/generate_dataset.py   # rebuilds data/accidents.csv
python scripts/analysis.py           # rebuilds every chart in output/
```

## Key findings

### 1. Alcohol-related accidents cluster hard on weekend nights
![weekend alcohol](output/01_weekend_alcohol_share.png)

Over **80% of alcohol-flagged accidents in the dataset occur Friday through
Sunday**, and within those days they concentrate late at night rather than
spreading evenly through the day. Combined with the hour × day heatmap below,
this points to a fairly narrow enforcement window — Friday/Saturday nights
into the early hours — where targeted checkpoints near nightlife districts
would plausibly capture a disproportionate share of preventable incidents.

### 2. Two-wheelers are the single most over-represented vehicle type
![vehicle type](output/02_vehicle_type_share.png)

Two-wheelers account for roughly a third of all recorded accidents — more
than cars, despite typically making up a smaller share of total vehicle
miles traveled in mixed-traffic conditions. This is consistent with their
lower crash protection and higher exposure in congested lane-splitting
traffic, and it argues for infrastructure responses (dedicated two-wheeler
lanes, better junction visibility) rather than purely behavioral ones.

### 3. Driver error dominates, but it's not the whole story
![fault share](output/03_fault_share.png)

Driver error is attributed in the large majority of cases, echoing the
common finding that most crashes trace back to a human decision in the
moment. Still, a meaningful minority stem from road condition, weather, or
vehicle defects — categories that are addressable through maintenance and
infrastructure investment rather than driver education alone.

### 4. Severity is trending up faster than raw accident counts
![severity trend](output/04_severity_trend.png)

Tracking a simple severity index (fatal or serious outcomes per 100
accidents, by year) shows an upward drift over the observation window. Total
accident counts and total fatal/serious counts don't move in lockstep — the
rate is what's rising — which is more consistent with the *consequences* of
each accident getting worse (higher speeds, denser mixed traffic) than with
simply "more cars, more accidents."

### 5. Time-of-day patterns reveal three distinct risk windows
![heatmap](output/05_hourly_heatmap.png)

The hour × day heatmap surfaces three separate peaks: the morning commute,
the evening commute (the sharpest of the three), and a weekend-night bulge
driven largely by the alcohol-related cases above. These aren't the same
type of accident and likely warrant different interventions — congestion
management for the commute peaks, enforcement for the weekend-night peak.

### 6. Higher posted speed limits correlate with worse outcomes
![speed vs severity](output/06_speed_vs_severity.png)

The share of accidents classified serious-or-fatal rises fairly steadily
with the posted speed limit of the road. This is the expected physical
relationship (kinetic energy scales with the square of speed) showing up
directly in the outcome data, and it's a useful sanity check on the rest of
the dataset's internal consistency.

### 7. Geospatial clustering surfaces accident hotspots
![kmeans](output/07_kmeans_clusters.png)

Running k-means (k=5) on accident coordinates recovers clusters that
correspond closely to the underlying regional zones, with visibly denser
concentrations in the metro-core and highway-corridor areas. In a real
deployment this same approach — run against actual GPS-tagged accident
records — is a practical way to prioritize where a limited traffic-policing
budget should go first.

### 8. What actually predicts severity? A decision tree says: speed, light, alcohol
![feature importance](output/08_feature_importance.png)
![decision tree](output/09_decision_tree.png)

A depth-limited decision tree trained to classify accident severity
(Slight / Serious / Fatal) ranks **posted speed limit, alcohol involvement,
and lighting conditions** as the strongest predictors — ahead of vehicle
type or region. The full classification report is in
`output/model_report.txt`. The model is intentionally shallow (max depth 5)
to stay interpretable rather than to chase accuracy; the point of this
component is to identify *which levers matter most*, not to build a
production risk-scoring system.

## Possible extensions

- Swap in a real licensed dataset (e.g. UK DfT STATS19, India MoRTH data)
  using the same schema — `generate_dataset.py`'s column names were chosen
  to make that swap close to a drop-in replacement.
- Replace the decision tree with a gradient-boosted model and compare
  feature importances.
- Build a small Streamlit dashboard over `output/model_report.txt` and the
  charts for interactive filtering by region/year.

## Requirements

See `requirements.txt`. Built and tested with Python 3.12, pandas, numpy,
matplotlib, seaborn, and scikit-learn.
