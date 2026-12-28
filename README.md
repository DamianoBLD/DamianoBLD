# Damiano Baldaccini
**Data Scientist & Machine Learning Engineer**

I turn messy data into forecasts, alerts and tools people can act on,
from raw data to a tested, monitored pipeline.

I'm passionate about energy and supply chains: how power gets its price,
how goods move, and what happens when something breaks. I like working with
alternative data, such as ship transits and news, and trying out new
technologies, like language models that run on a laptop.

[LinkedIn](https://www.linkedin.com/in/damiano-baldaccini) · baldaccini2damiano@gmail.com

---

## 📰 LLM: [Energy News Intelligence](https://github.com/DamianoBLD/Energy-News-Intelligence)
**What is today's news saying about oil, gas and power?**

<p align="center">
  <a href="https://github.com/DamianoBLD/Energy-News-Intelligence">
    <img src="https://raw.githubusercontent.com/DamianoBLD/Energy-News-Intelligence/main/docs/images/dashboard.png" width="450" alt="Energy News Intelligence dashboard">
  </a>
</p>

- A local LLM turns articles into structured data, with no API costs
- Code checks every number before the chat shows an answer
- 71 automated tests

`Python` `Ollama` `Pydantic` `PostgreSQL` `Streamlit`

## 🔋 Forecasting: When Should a Battery Charge?
**What is a better electricity price forecast worth, in euros?**

<p align="center">
  <img src="https://raw.githubusercontent.com/DamianoBLD/DamianoBLD/main/battery.gif" width="600" alt="A battery charging when electricity is cheap and selling when it is expensive (synthetic data)">
</p>

- Forecasts tomorrow's 24 prices in 7 Italian zones and turns them into a battery schedule
- Uses only what is known before the auction, and checks it at every build
- On synthetic data, adds €600 to €3,400 per MW a year over a strong free benchmark

`Python` `LightGBM` `scikit-learn` `Conformal prediction` `Streamlit` · *Code coming soon*

## 🚢 MLOps: [Chokepoint Monitor](https://github.com/DamianoBLD/chokepoint-monitor)
**Is a shipping route disrupted, and where is the cargo going?**

<p align="center">
  <a href="https://github.com/DamianoBLD/chokepoint-monitor">
    <img src="https://raw.githubusercontent.com/DamianoBLD/chokepoint-monitor/main/docs/images/dashboard.png" width="450" alt="Chokepoint Monitor dashboard">
  </a>
</p>

- Tracks 28 maritime chokepoints on IMF PortWatch data and raises alerts
- Catches 94% of simulated 50% drops, in a median of 6 days
- Models are versioned, compared by a fixed rule and retrained on drift

`Python` `LightGBM` `MLflow` `DuckDB` `Docker` `GitHub Actions`
