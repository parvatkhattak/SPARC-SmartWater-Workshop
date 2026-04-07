## Data Breakdown

| Field | Details |
|-------|---------|
| **Theme** | Water Quality & Potability |
| **Source** | Kaggle — adityakadiwal/water-potability |
| **Location & Size** | Global dataset — 3276 samples, 10 features |
| **Quality** | Moderate — 3 columns have missing values (pH: 14%, Sulfate: 23%, Trihalomethanes: 4%) |
| **Challenge** | Class imbalance (non-potable > potable), missing values in key parameters |
| **Research Question** | Can we predict water potability from physicochemical parameters using machine learning with >70% accuracy? |
| **Preprocessing / Merging / Derived Features** | Median imputation grouped by Potability class; feature importance ranking via Random Forest; no merging needed (single source) |