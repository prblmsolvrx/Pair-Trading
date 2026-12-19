# Pair Trading — Quantitative Research Study

Statistical arbitrage pair-trading analysis in Python and Jupyter Notebook, including visual correlation diagnostics and a written final report.

## Contents

| Artifact | Description |
| :--- | :--- |
| `Pair_Trading_Project.ipynb` | Full analysis notebook covering data exploration, pair selection, and strategy evaluation. |
| `Final_Project.pdf` | Written summary report documenting methodology, assumptions, and results. |
| `Heatmap.png` | Correlation heatmap across the asset universe. |
| `Stocks_Chart.png` | Historical price series chart for selected tickers. |

## Visuals

![Correlation Heatmap](./Heatmap.png)
![Price Series](./Stocks_Chart.png)

## Reproducing Locally

```bash
git clone https://github.com/prblmsolvrx/Pair-Trading.git
cd Pair-Trading
python -m venv .venv && source .venv/bin/activate
pip install jupyter pandas numpy matplotlib seaborn scipy statsmodels
jupyter notebook Pair_Trading_Project.ipynb
```

## Next Improvements

- Populate the currently empty `LICENSE` file (flagged `NOASSERTION` by GitHub) with a valid MIT license.
- Add a pinned `requirements.txt` and extract key out-of-sample metrics (Sharpe, max drawdown, turnover, transaction-cost sensitivity) into a summary table at the top of this README.

## License

MIT *(pending valid `LICENSE` file text)*.
