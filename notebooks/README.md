# benchmark

Compare our scNODE model with baselines on three scRNA-seq datasets.

The preprocessed data can be downloaded from [here](https://doi.org/10.6084/m9.figshare.25601610.v1).
You can put preprocessed data in the `data` directory, otherwise, you should specify the data file path in [./BenchmarkUtils.py](./BenchmarkUtils.py).

## Model running

- [SingleCell_scNODE.py](./SingleCell_scNODE.py): Run scNODE model.
- [1_SingleCell_PRESCIENT.py](./1_SingleCell_PRESCIENT.py): Run PRESCIENT model.
- [2_SingleCell_MIOFlow.py](./2_SingleCell_MIOFlow.py): Run MIOFlow model.
- [3_SingleCell_TrajGPT.py](./3_SingleCell_TrajGPT.py): Run TrajGPT model.
- [SingleCell_TimelyGPT.py](./SingleCell_TimelyGPT.py): Run TimelyGPT model.
- [scTimelyGPT.py](./scTimelyGPT.py): Spatiotemporal TimelyGPT (autoregressive, spatial coordinates).

Comparison of predictions are provided in [../plotting/Compare_SingleCell_Predictions.py](../plotting/Compare_SingleCell_Predictions.py).
