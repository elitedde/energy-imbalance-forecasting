# Forecasting electricity imbalance in southern Norway

How much imbalance remains after trading closes? These notebooks use historical imbalances and scheduled production and consumption in the NO1 bidding zone to forecast the residual imbalance that grid operators need to manage.

![One forecast example from the original experiment](results/normal/test1.png)

[More examples](results/normal/) · [Training curves](results/epochs.png) · [Original problem statement](report.pdf)

## Running the notebooks

Start Jupyter in the repository root. The notebooks use TensorFlow and Keras. A starting environment for the older APIs is Python 3.10 with the following packages.

```sh
python -m pip install jupyterlab "tensorflow==2.15.*" "numpy<2" "pandas<2" matplotlib seaborn tqdm plotly scipy scikit-learn csaps optuna
jupyter lab
```

1. Run [preprocessing.ipynb](preprocessing.ipynb) on the raw NO1 files in [datasets](datasets/). It writes `new_train_altered.csv` and `new_val_altered.csv`. The two similarly named CSVs without the suffix are separate exports.
2. Run [model.ipynb](model.ipynb) to build the sequences, tune the network with Optuna and train the model. The checkpoint callback saves `multivariate_lstm.h5` locally. Train before running the evaluation cells.

The plots above come from the original experiments. Running the notebooks can replace the plots, so use a fresh checkout for comparisons. The original Colab environment and weights are not included.
