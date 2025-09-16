# Feature Store Demo

**TL;DR:** Simple demo of feature engineering for ML. Generates synthetic user events and builds recency, frequency, and rolling features.

## How to run
Open in Google Colab:  
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ibrahimasifali94/feature_views_demo/blob/main/GH_feature_store_demo.ipynb)

## Results
Example features:
- `num_events`: total events per user
- `days_since_last`: recency in days
- `avg_events_last7`: rolling average

## Screenshot
![Feature Table](assets/feature_table.png)

## Next ideas
- Add time-based leakage checks
- Store features in Parquet
- Connect to ML training pipeline
