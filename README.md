# Rates Portfolio VaR & Stress Testing Model

**Project for JPMorgan Chase – North America Rates Market Risk Associate Role**

Developed a Python-based Market Risk model to quantify **Value at Risk (VaR)**, **Expected Shortfall**, and **stress scenario analysis** for a fixed-income / Rates portfolio consisting of U.S. Treasury ETFs (TLT, IEF, SHY). This simulates a simplified Rates trading book.

### Key Features
- Historical VaR and Expected Shortfall at 95% and 99% confidence levels
- Multiple stress scenarios simulating realistic rate shocks (+50bps, +100bps parallel shifts, 2022-style rate hike)
- Portfolio P&L visualization and risk sensitivity analysis
- Return distribution and cumulative P&L charts

### Technologies
- Python, yfinance, pandas, numpy, matplotlib, plotly

### Results (April 2026)
- **95% 1-day VaR**: -0.82%
- **99% 1-day VaR**: -1.28%
- **95% Expected Shortfall**: -1.10%
- Under **+100bps parallel rate shock**: VaR worsened to -1.24%
- Under **2022-style rate hike shock**: VaR increased to -1.65%

## Visualizations

### Return Distribution with VaR
![Return Distribution](return_distribution.png)

### Cumulative Portfolio P&L
![Cumulative P&L](cumulative_pnl.png)

### Stress Scenario Comparison
![Stress Scenarios](stress_scenarios.png)

### Key Insight
The portfolio shows asymmetric downside risk, primarily driven by long-duration exposure (TLT). Losses amplify non-linearly under rising rate environments, highlighting **duration sensitivity** as the main risk driver.

### Why This Project?
Directly addresses core responsibilities in the JPMorgan North America Rates Market Risk job description:
- Building enhanced **risk monitoring frameworks**
- Performing **scenario analysis** and proactively identifying threats/weaknesses in the risk profile
- Understanding factors driving **Profit & Loss**, **risk sensitivity**, and **portfolio analysis**

Demonstrates ability to rapidly apply quantitative analytics skills to real Market Risk concepts (VaR, stress testing, P&L explanation).

**Live Repository:** https://github.com/nishtha-sood/rates-portfolio-var-stress-testing
