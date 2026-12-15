Do Financially Strong Companies Give Better Risk-Adjusted Returns? A Nifty 50 Analysis (2021-2026)
Business question
Do financially strong companies actually deliver better risk-adjusted returns? Using the Nifty 50 over 2021-2026, which stocks combined strong fundamentals with strong returns, and which were underdelivering or rewarded more than their fundamentals suggest?
One-line answer
There is only a weak positive link. The correlation between a company's Quality Score and its Sharpe ratio is about 0.18, so quality explains very little of the difference in risk-adjusted returns over this period.
Data
• Stock list: Nifty 50 constituents from the official NSE Indices CSV (includes BSE Ltd, which replaced Wipro on 30 September 2026).
• Prices: Daily closing prices from Yahoo Finance via the yfinance library, January 2021 to December 2026 (about 1,460 trading days).
• Fundamentals: P/E, ROE, debt to equity, profit margin, revenue growth and earnings growth, also pulled through yfinance.
Method
1.  Calculated daily returns for all 50 stocks, then annualized return (mean daily return x 252) and volatility (daily standard deviation x square root of 252).
2.  Calculated the Sharpe ratio using a 7% risk-free rate assumption.
3.  Built a Quality Score as the average percentile rank of four measures: ROE, profit margin, earnings growth, and low debt to equity (lower debt ranks higher). Stocks with a missing measure were scored on the remaining ones.
4.  Tested the relationship between Quality Score and Sharpe ratio using correlation.
5.  Plotted a quadrant chart of Quality Score against Sharpe ratio, split at the median of each.
6.  Built a Power BI dashboard with the scatter chart and headline figures.
Key findings
• Weak link: correlation between Quality Score and Sharpe is about 0.18. Higher-quality stocks did slightly better on average, but quality is not a strong predictor on its own.
• BSE Ltd had the highest Sharpe ratio in the sample, driven largely by a very strong run-up in its share price.
• InterGlobe Aviation (Indigo) scored low on quality but high on Sharpe, so the market rewarded it more than its fundamentals alone would suggest.
• The average Sharpe ratio across the 50 stocks was about 0.49.
Limitations
• Survivorship bias: the analysis uses today's Nifty 50 list for the whole period, so companies that left the index earlier are not included.
• One market cycle: five to six years captures a single cycle and may not hold in other periods.
• Fundamentals are a snapshot: ratios come from current data, not from each year of the period.
• Missing data: debt to equity is missing for 6 companies, P/E for 2 and earnings growth for 3. Banks and financial firms are not well measured by debt to equity.
• Simple scoring: the Quality Score weights all four measures equally, which is a judgement call.
• This is an analysis of past data, not investment advice.
Repository contents
• notebooks/ - Colab notebook with the full analysis
• data/ - risk and return table and combined dataset
• dashboard/ - Power BI dashboard file
• quadrant_chart.png - Quality vs Sharpe quadrant chart
Tools
Python (pandas, yfinance, matplotlib), Google Colab, Power BI, GitHub.
