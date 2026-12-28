# NIFTY 50 – Fundamental Quality vs Risk-Adjusted Returns

## Project Overview

This project explores the relationship between the fundamental financial quality of NIFTY 50 companies and their historical risk-adjusted stock returns using Python and Power BI.

The objective is to understand whether companies with stronger financial fundamentals exhibit better historical risk-adjusted performance.

The project combines financial data collection, data cleaning, exploratory data analysis, statistical analysis and interactive dashboard development.

## Tools & Technologies

- Python
- Pandas
- Matplotlib
- Yahoo Finance (yfinance)
- Google Colab
- Microsoft Power BI
- Power Query
- DAX
- GitHub

## Project Objectives

- Collect historical stock prices and fundamental financial data for NIFTY 50 companies.
- Calculate annualized returns, volatility and Sharpe ratios.
- Develop a fundamental Quality Score using financial ratios.
- Examine the relationship between fundamental quality and risk-adjusted returns.
- Identify and handle missing financial data.
- Present financial insights through interactive Power BI dashboards.

## Methodology

### 1. Data Collection

Historical stock prices and available fundamental financial metrics were collected using the yfinance Python library.

The dataset covers 50 companies from the selected NIFTY 50 constituent list.

### 2. Data Cleaning

- Identified missing fundamental values.
- Combined historical performance metrics with fundamental financial data.
- Excluded incomplete Quality Scores from correlation and quadrant analysis.
- Prepared structured CSV datasets for Power BI visualization.

### 3. Risk and Return Analysis

The following financial metrics were calculated:

| Metric | Calculation |
|---|---|
| Annualized Return | Average daily return × 252 |
| Annualized Volatility | Daily return standard deviation × √252 |
| Sharpe Ratio | (Annualized return − Risk-free rate) / Annualized volatility |

A constant annual risk-free rate of 7% was assumed for the Sharpe ratio calculation.

### 4. Fundamental Quality Score

The Quality Score was constructed using percentile rankings of four fundamental metrics:

- Return on Equity (ROE)
- Profit Margin
- Earnings Growth
- Debt-to-Equity Ratio

Higher profitability and earnings growth received higher rankings, while lower debt-to-equity ratios received higher rankings.

The four rankings were equally weighted to calculate the overall Quality Score.

### 5. Correlation Analysis

Pearson and Spearman correlations were calculated to examine the relationship between Quality Score and Sharpe Ratio.

Median reference lines were used to divide companies into four quadrants based on their relative fundamental quality and historical risk-adjusted performance.

## Key Findings

| Metric | Result |
|---|---:|
| Total Companies | 50 |
| Valid Quality Scores | 41 |
| Missing Quality Scores | 9 |
| Quality Score Completeness | 82% |
| Average Annualized Return | 21.80% |
| Average Annualized Volatility | 28.09% |
| Average Sharpe Ratio | 0.49 |
| Pearson Correlation | 0.253 |
| Spearman Correlation | 0.204 |

The results indicate a weak positive association between fundamental quality and historical risk-adjusted returns.

Higher fundamental quality does not necessarily guarantee better stock market performance. Other factors, including market conditions, valuation and industry characteristics, may influence returns.

## Power BI Dashboard

The interactive Power BI report consists of three pages.

### Page 1 – Executive Overview

- Total companies and data completeness KPIs
- Quality Score vs Sharpe Ratio quadrant chart
- Dynamic median reference lines
- Top 10 companies by Quality Score

### Page 2 – Risk & Return Analysis

- Average annualized return
- Average annualized volatility
- Average Sharpe ratio
- Risk vs return scatter chart
- Top 10 companies by Sharpe ratio
- Interactive company slicer
- Company performance comparison table

### Page 3 – Fundamental Analysis

- Average Return on Equity
- Average Profit Margin
- Average Earnings Growth
- Average P/E Ratio
- Top 10 companies by ROE
- Top 10 companies by Profit Margin
- Fundamental financial metrics comparison table

## Dashboard and Visualization

- [Power BI Dashboard (.pbix)](nifty50_dashboard.pbix)
- [Dashboard PDF Preview](nifty50_dashboard.pdf)
- [Python Analysis Notebook](Nifty50_quality_vs_return.ipynb)

### Quality vs Risk-Adjusted Returns

![Quality vs Risk-Adjusted Returns](quadrant_chart.png)

## Repository Structure

| File | Description |
|---|---|
| Nifty50_quality_vs_return.ipynb | Python data collection and financial analysis |
| ind_nifty50list.csv | NIFTY 50 constituent list |
| combined_data.csv | Consolidated fundamental and performance dataset |
| risk_return.csv | Calculated risk and return metrics |
| quadrant_chart.png | Quality vs Sharpe Ratio visualization |
| nifty50_dashboard.pbix | Interactive Power BI report |
| nifty50_dashboard.pdf | Dashboard PDF preview |
| README.MD | Project documentation |

## How to Run the Project

1. Download or clone this repository.
2. Open the Python notebook in Google Colab or Jupyter Notebook.
3. Install the required Python libraries:

   `pip install yfinance pandas matplotlib`

4. Ensure the constituent CSV file is available in the working directory.
5. Execute the notebook cells sequentially.
6. Open the Power BI dashboard using Microsoft Power BI Desktop.
7. Update the CSV data source paths if required.

## Project Limitations

- Some companies have missing fundamental financial data.
- Financial ratios may not be directly comparable across different industries.
- The Quality Score uses equal weighting for the selected financial metrics.
- A constant 7% risk-free rate is assumed.
- Current fundamental metrics are compared against historical stock returns, which introduces potential look-ahead bias if interpreted as a historical investment strategy.
- Using a selected current constituent list may introduce survivorship bias.
- Correlation does not establish causation or predictive ability.
- Yahoo Finance data availability and accuracy may vary.

## Skills Demonstrated

- Financial data collection
- Data cleaning and transformation
- Exploratory data analysis
- Financial ratio analysis
- Risk and return analysis
- Statistical correlation analysis
- Power Query and basic DAX
- Interactive dashboard development
- Data visualization and interpretation
- GitHub project documentation

## Conclusion

This project demonstrates the application of data analytics and financial concepts to equity market research. It provides an exploratory comparison of company fundamentals and historical risk-adjusted performance through Python and Power BI.

## Author

**Arnav Vardhani**

B.Com Student | Aspiring Data Analyst | Finance & Investment Enthusiast

## Disclaimer

This project is developed for educational and portfolio purposes only. It does not constitute investment advice.
