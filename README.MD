# Major League Baseball Multi-Out Play Mechanics (2019–2026)

End-to-end data mining analysis of 25,000 Major League Baseball (MLB) multi-out plays collected from MLB Baseball Savant (Statcast optical tracking) between September 6, 2019 and September 23, 2026.

## Repository Contents

* `MLB_Multi_Out_Play_Mechanics.ipynb`: Reproducible Jupyter notebook containing data auditing, cleaning, feature engineering, exploratory data analysis, K-Means++ clustering, Apriori association rule mining, Isolation Forest anomaly detection, MLB Stats API video verification, and sensitivity analysis.
* `savant_data.csv`: Raw Statcast dataset (25,000 rows x 119 columns).
* `data_dictionary.csv`: Attribute descriptions, data types, measurement scales, missingness rates, and unique value counts for the 17 core Statcast attributes.
* `requirements.txt`: Python package dependencies required to execute the notebook.

## Setup and Reproduction

1. Clone the repository:
   ```bash
   git clone [https://github.com/cperkins22/mlb-multi-out-mechanics.git](https://github.com/cperkins22/mlb-multi-out-mechanics.git)
   cd mlb-multi-out-mechanics