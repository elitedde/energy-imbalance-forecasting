# Nordic Energy Imbalance Forecasting

Deep learning model for forecasting tertiary reserve needs (mFRR) in the Nordic energy market. The model predicts the remaining power grid imbalance after day-ahead and intra-day markets are cleared, using production plans and historical imbalance data for the **NO1 bidding zone** (Southern Norway).

This type of system is currently under development for the **Automated Nordic mFRR Energy Activation Market**.

## Problem

After energy is traded on the day-ahead and intra-day markets, there is always a residual imbalance between supply and demand. Transmission System Operators (TSOs) activate **manual Frequency Restoration Reserves (mFRR)** to cover this gap. Accurate forecasting of this imbalance enables better reserve planning and reduces balancing costs.

## Approach

1. **Feature engineering** (`preprocessing.ipynb`) — construct multivariate input features from raw grid data:
   - Estimated imbalances from the recent past
   - Historical and future production/consumption plans
   - Temporal features

2. **Deep learning model** (`model.ipynb`) — train and evaluate a neural network for multi-step imbalance forecasting

3. **Analysis** (`report.pdf`) — detailed report with methodology, experiments, and results

## Project Structure

```
energy-imbalance-forecasting/
├── preprocessing.ipynb    # Feature engineering from raw grid data
├── model.ipynb            # Model training and evaluation
├── report.pdf             # Full project report
├── datasets/              # NO1 bidding zone data
│   ├── no1_train.csv      # Raw training data
│   ├── no1_validation.csv # Raw validation data
│   ├── new_train.csv      # Preprocessed training set
│   └── new_val.csv        # Preprocessed validation set
└── results/               # Training curves and evaluation plots
```

## Data

Real-world grid data from the **NO1 bidding zone** (Southern Norway), including:
- Production plans (scheduled generation)
- Consumption forecasts
- Historical imbalance measurements
- Market clearing data

## Tech Stack

Python · PyTorch · pandas · NumPy · Matplotlib · scikit-learn
