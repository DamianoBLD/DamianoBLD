# Damiano Baldaccini

Statistician and data scientist. I build models that forecast time series, flag what is out of the ordinary and measure the effect of events and policies, mostly on energy data.

- PhD candidate in Statistics at the University of Milano-Bicocca and the University of Florence
- Visiting PhD researcher at the University of Southern Denmark, Econometrics and Data Science group (2026)
- Data scientist at IRPET, Florence (2023–2026, after an internship in 2022): estimated the exposure of 50M Italian consumers to energy price shocks for a PNRR policy report, and built Python and SQL pipelines on 40M tax records

**Open to data scientist and quantitative analyst roles in energy, in Milan and Northern Italy.**

## Projects

### [Chokepoint disruption monitor](https://github.com/DamianoBLD/chokepoint-monitor)
`Python` `PySpark` `Databricks` `MLflow`

How much volume is each maritime chokepoint losing, since when, and how much of it reappears on alternative routes? A daily pipeline on IMF PortWatch data answers in tonnes, with a seasonal baseline, prediction bands calibrated by backtest and Monte Carlo intervals for rerouting.

On eight years of synthetic data with known disruptions, it recovers a 95% Hormuz closure (estimate 5% of normal volume, truth 5%) and the Red Sea rerouted share (79%, truth 81%), with no alarms outside known episodes.

### [Energy News Intelligence](https://github.com/DamianoBLD/Energy-News-Intelligence)
`Python` `Ollama` `PostgreSQL` `Streamlit` `Pydantic`

Energy market news annotated by a small language model running on a laptop CPU. The model explains what the news does to supply or demand, and the code derives the price direction from that. A chat answers questions about the news with numbers computed by code, and checks every number before showing the answer.

On 25 test questions written in advance, it reads the period and the commodities right in about nine cases out of ten. 61 tests run in CI.

### [Announcement vs. implementation effects](https://github.com/DamianoBLD/Disentangling-Anticipatory-Effects-and-Intervention-Impacts-in-Policy-Evaluation-Studies)
`R` `Causal ARIMA`

Replication package of a PhD paper on separating the effect of announcing a policy from the effect of implementing it. Applied to Italy's 2019 Ecobonus/Ecomalus car feebate, it estimates average CO2 emissions of new cars above the no-policy counterfactual in every month between the announcement and the start of the malus, in all three macro-areas.

## Research

- Anomaly detection in time series, with an R and Python package in development
- Separate estimation of the effects of several interventions close in time
- Impact of specific events on the energy mix, measured against expected scenarios

## Toolbox

- **Languages:** Python, R, SQL, C++
- **Time series:** state-space models and Kalman filter, (S)ARIMA, VAR, GARCH, backtesting
- **Machine learning:** scikit-learn, XGBoost, LightGBM, PyTorch, local LLMs with Ollama, structured output with Pydantic
- **Data and engineering:** pandas, PySpark, Databricks, MLflow, PostgreSQL, Docker, GitHub Actions, AWS

## Contact

[LinkedIn](https://www.linkedin.com/in/damiano-baldaccini) · baldaccini2damiano@gmail.com
