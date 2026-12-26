# How big is Bitcoin compared with other coins?

**About:** I am Mehrdad, a computer science student in Łódź. This is part of my data analytics portfolio.

## 1. My question
How much of the value of nine big coins belongs to Bitcoin, and has that changed?

- When was Bitcoin's share the lowest?
- What happened to each coin in 2026?

## 2. Data and source
[Coin Metrics community data](https://github.com/coinmetrics/data) (CC BY-NC 4.0), January 2021 to May 2026. The files are not in this repository. The notebook reads them from the source.

## 3. Tools
Python, pandas, Matplotlib

## 4. What I did
- Read nine files in a loop and joined them by date.
- Calculated the share of each coin on every day.
- Compared the value at the start and the end of the 2026 data.

## 5. What I found
**Share:** on 23 May 2026 Bitcoin was 68.8% of the value of these nine coins. The lowest point was 50.0% in November 2022.

![Share](images/share.png)

**Total:** the value was highest in October 2025 and lost about 41% until May 2026.

![Total](images/total.png)

**2026:** Bitcoin lost 13.3%, less than the other coins that are not stablecoins.

![Change](images/change_2026.png)

This is a study project, not financial advice.

## 6. What was tricky in this project
- The files have two market values. One is missing for Solana and stops in 2019 for BNB, so the other one is used for all coins.
- The numbers are very large. Dividing by one trillion makes the chart readable.

## 7. Limits
- These are nine chosen coins, not the whole market. Bitcoin's real share of all coins is lower.
- The market value is an estimate.

## 8. How to run it
```
pip install -r requirements.txt
jupyter notebook bitcoin_share.ipynb
```
Then choose Run All. It also works in Google Colab.

Credit: project idea from [DataCamp](https://www.datacamp.com/blog/data-analytics-projects-all-levels).
