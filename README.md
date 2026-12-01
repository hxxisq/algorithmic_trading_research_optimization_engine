# Algorithmic Trading Research & Optimization Engine

Five versions of one trading strategy, backtested on NQ and ES futures (March 2018 to March 2026). Each version adds a stricter filter.

## Results

| Version | Change | Trades | Win rate | Avg per trade (pts) | Total (pts) | Max drawdown (pts) |
|---|---|---|---|---|---|---|
| v1 | Baseline | 187 | 19.8% | 34.3 | 6,407 | -1,540 |
| v2 | Stop loss and exit rules | 138 | 32.6% | 41.0 | 5,659 | -896 |
| v3 | Time-of-day filter | 80 | 41.2% | 75.1 | 6,010 | -609 |
| **v4** | **Minimum reward-to-risk of 4, cleaner news data** | **67** | **43.3%** | **95.3** | **6,382** | **-384** |
| v5 | Minimum reward-to-risk of 6 | 67 | 35.8% | 89.1 | 5,973 | -384 |

v4 makes about the same total as the baseline with a third of the trades and a 75% smaller drawdown. v5 filters too much, and the win rate drops.

The notebook also runs 10,000 Monte Carlo simulations per version. They resample the backtest's own trades, so read them as directional.

## Run it

```bash
git clone https://github.com/hxxisq/algorithmic_trading_research_optimization_engine.git
cd algorithmic_trading_research_optimization_engine
cp data/*.csv .
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook "Algorithmic_Trading_Research_&_Optimization_Engine.ipynb"
```
