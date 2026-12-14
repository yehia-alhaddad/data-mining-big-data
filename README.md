# Big Data & Data Mining Pipeline

A data mining and predictive analytics project analyzing large-scale traffic telemetry (`data/traffic_2.csv`) using RapidMiner Studio workflows for Decision Tree and Random Forest modeling, alongside regression, association rule mining, and clustering.

## Implemented Workflows
- **Decision Tree Model (`processes/decision_tree_model.rmp`):** RapidMiner process for supervised tree-based classification/prediction and rule extraction on traffic records.
- **Random Forest Model (`processes/random_forest_model.rmp`):** Ensemble RapidMiner workflow for improved generalization and feature importance analysis.
- **Dataset (`data/traffic_2.csv`):** Traffic dataset (~24 MB) used for training and evaluation.

## Repository Structure
``text
├── processes/
│   ├── decision_tree_model.rmp
│   └── random_forest_model.rmp
├── data/
│   └── traffic_2.csv
├── docs/
│   └── BDA-Group-Report-G26.pdf
└── README.md
``

## Tech Stack
- RapidMiner Studio, CSV Data Processing, Decision Trees, Random Forest, Association Rules, Clustering