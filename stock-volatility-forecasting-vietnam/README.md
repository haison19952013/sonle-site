# Stock Volatility Forecasting in Vietnam

An end-to-end workflow: collect market data, store it, train a GARCH volatility model, and serve predictions through an API.

| File | Role |
|---|---|
| `data.py` | Downloads end-of-day prices and stores them in SQLite (`SQLRepository`) |
| `model.py` | `GarchModel` class that wrangles returns, fits a GARCH model, and predicts volatility |
| `my_api.py` | FastAPI app exposing fit and predict endpoints |
| `config.py` | Settings, loaded from environment variables (see `.env_template.template`) |
| `main.ipynb` | Walkthrough notebook |

**Stack:** Python, Pandas, SQLite, `arch`, FastAPI
