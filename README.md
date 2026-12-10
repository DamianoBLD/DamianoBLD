# Damiano Baldaccini

Statistician and Data Scientist. I build models for Time Series Causal Inference

- PhD candidate in Statistics at the University of Milano-Bicocca and the University of Florence
- Visiting PhD researcher at the University of Southern Denmark, Econometrics and Data Science group (2026)
- Data scientist with 3 years of experience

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

## Toolbox


## Contact

[LinkedIn](https://www.linkedin.com/in/damiano-baldaccini) · baldaccini2damiano@gmail.com
