# AdaBoost Credit Card Fraud

DATA 2060 final project. We implement AdaBoost (SAMME) with weighted decision stumps in NumPy and compare it with scikit-learn on the ULB / Worldline credit card fraud dataset.

## Authors

Mofei Chen, Yen Chu, Nikita Redkar, Esra Taner.

Repository: https://github.com/ychu12/ds_final  
Project contact: [GitHub issues](https://github.com/ychu12/ds_final/issues).

## Files

- `data/`: download `creditcard.csv` here; see [data/README.md](data/README.md).
- [Notebook](src/AdaBoost_CreditCard_consolidation_final.ipynb): implementation, tests and results.
- [Report](report.pdf): separate written report with explanations, equations and references; [LaTeX source](src/report.tex).
- `figs/`: the notebook's three saved figures.

## Run

```bash
conda env create -f environment.yml
conda activate adaboost-fraud
cd src
jupyter lab AdaBoost_CreditCard_consolidation_final.ipynb
```

Run all cells from a fresh kernel. The five train/test splits take several minutes. The notebook loads `../data/creditcard.csv` and saves figures in `../figs/`.

Versions used: Python 3.12.11, NumPy 2.3.5, pandas 2.2.3, scikit-learn 1.8.0, Matplotlib 3.10.8. These are pinned in `environment.yml`. Tests compare labels exactly and floating-point scores and weights with an absolute tolerance of `1e-12`.

## License

Project code: [MIT](LICENSE). The dataset has its own terms on Kaggle.
