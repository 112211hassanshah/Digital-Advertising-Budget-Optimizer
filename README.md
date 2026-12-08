# Daraz Digital Advertising Budget Optimizer

**Course:** Big Data Analytics (Project 2)
**Student:** Muhammad Hassan
**Related work:** Project 1, Pakistani Social Media Content Detective: Daraz (https://github.com/YUMNAASAD/pakistan-brand-sentiment-daraz)

## 1. Business Question
A company spends money on Facebook, Instagram, Google, TikTok and YouTube. Management asks: **"Where should we spend the next Rs. 1 million?"**

We built a **Marketing Budget Recommendation Engine** for Daraz that answers this question from historical campaign performance, and we compared **Pandas, MapReduce and Spark** on growing data sizes.

## 2. Data (simulated)
**All data in this project is simulated. It is not real Daraz campaign data.** A Python generator creates campaign records with the 12 required columns:

`date, campaign, platform, impressions, clicks, spend, conversions, revenue, age, gender, city, device`

- 5 platforms, 9 Daraz-style campaigns (Flash Sale, 11.11 Sale, Ramadan Sale, Eid Sale, Independence Day Sale, Black Friday and others), 8 Pakistani cities, 3 device types, 5 age groups
- Each platform has its own assumed CTR, CPM, conversion rate and average order value. Campaigns, cities, devices, ages and weekdays apply multipliers on top, plus random noise
- Records generated at four sizes: **10,000, 100,000, 1,000,000 and 10,000,000**
- The repository contains the 10,000 and 100,000 record files. The larger files (about 100 MB and 1 GB) are not uploaded, but the notebook regenerates them

## 3. Metrics
Calculated for every platform, campaign, city, device, age group, gender and weekday:

| Metric | Formula |
|---|---|
| CTR | clicks / impressions |
| CPC | spend / clicks |
| CPA | spend / conversions |
| Conversion rate | conversions / clicks |
| ROAS | revenue / spend |
| Net revenue | revenue - ad spend |

Group-level metrics are computed from **totals** (sum of clicks, spend and so on, then the ratio), not as averages of row-level ratios.

## 4. Results on 100,000 records

**Overall:** CTR 1.57%, CPC Rs. 30.05, CPA Rs. 955.82, conversion rate 3.14%, **ROAS 4.82**.

| Platform | Spend (Rs. M) | Revenue (Rs. M) | CTR % | CPC (Rs.) | CPA (Rs.) | Conv. rate % | ROAS |
|---|---|---|---|---|---|---|---|
| Google | 819.7 | 4,863.0 | 2.84 | 31.88 | 824.56 | 3.87 | **5.93** |
| Instagram | 408.5 | 1,798.2 | 1.02 | 44.13 | 1,155.06 | 3.82 | 4.40 |
| Facebook | 410.5 | 1,772.4 | 1.25 | 28.15 | 993.98 | 2.83 | 4.32 |
| TikTok | 168.7 | 683.9 | 1.82 | 13.83 | 805.70 | 1.72 | 4.05 |
| YouTube | 149.1 | 315.3 | 0.68 | 44.37 | 1,941.96 | 2.28 | 2.11 |

- **Google** has the best ROAS because it combines the highest CTR with a high conversion rate.
- **TikTok** has the cheapest clicks and the lowest CPA, but a lower order value keeps its ROAS below Google.
- **YouTube** is the weakest platform: lowest CTR, highest CPA and a ROAS of 2.11.
- Breakdowns by campaign, city, device, age, gender and weekday, with charts, are in the notebook.

## 5. Big Data Comparison: Pandas vs MapReduce vs Spark
The same task was run with each tool: total impressions, clicks, spend, conversions and revenue per platform. All three return identical results (verified on the 10,000 record file). Times in seconds, one run each:

| Records | Pandas | MapReduce | Spark |
|---|---|---|---|
| 10,000 | **0.02** | 0.04 | 0.82 |
| 100,000 | **0.13** | 0.55 | 1.33 |
| 1,000,000 | **1.36** | 4.03 | 5.32 |
| 10,000,000 | **12.22** | 46.88 | 26.81 |

- **Pandas** was fastest at every size on this single machine.
- At 10 million records **Spark was about 1.7x faster than MapReduce**, and Pandas was about 2.2x faster than Spark.
- Data grew 1,000x (10k to 10M), while Pandas time grew about 611x, MapReduce about 1,172x and Spark only about 33x. Spark's fixed start-up cost dominates small data, and its time grows much more slowly. This suggests it would overtake Pandas at larger sizes or on a cluster, but we did not test that.
- **Implementations:** Pandas uses `read_csv` and `groupby`. MapReduce is a pure-Python implementation of the map, combine, shuffle and reduce phases, processing the file in chunks. Spark uses PySpark `groupBy` in local mode.

## 6. Marketing Budget Recommendation Engine
**Method**
1. Historical ROAS per platform is computed from the 1,000,000 record file.
2. Diminishing returns are modelled with a concave response curve: revenue = ROAS x baseline spend x (new spend / baseline spend)^0.5.
3. An optimizer (SLSQP) finds the split that maximizes expected revenue, with each platform limited to **5% minimum and 40% maximum** of the budget.
4. **Link with Project 1:** in Project 1, Daraz YouTube comments were 34% negative and 22% positive. This is used as a small adjustment to YouTube's ROAS (about -3%).

**Answer: where should the next Rs. 10 lakh go?**

| Platform | Share | Budget (Rs.) |
|---|---|---|
| Google | 40% | 400,000 |
| Instagram | 24% | 240,000 |
| Facebook | 23% | 230,000 |
| TikTok | 8% | 80,000 |
| YouTube | 5% | 50,000 |

**Expected revenue from Rs. 10 lakh (model-based):**

| Strategy | Expected revenue (Rs.) |
|---|---|
| Equal split (20% each) | 4,287,648 |
| Current split | 4,825,066 |
| **Recommended split** | **4,832,190** |

The recommended split earns about **12.7% more than an equal split** and only **0.1% more than the current split**. The simulated history already allocated money roughly in line with ROAS, so the engine mainly trims Google (about 42% to 40%, the cap) and YouTube (about 7.7% to the 5% floor), and shifts that money to Instagram and Facebook.

**Sensitivity check:** the diminishing-returns exponent is an assumption, so we tested it:

| Platform | Exponent 0.3 | Exponent 0.5 | Exponent 0.7 |
|---|---|---|---|
| Facebook | 22.9% | 22.9% | 23.1% |
| Google | 40.0% | 40.0% | 40.0% |
| Instagram | 23.6% | 23.8% | 24.3% |
| TikTok | 8.5% | 8.2% | 7.6% |
| YouTube | 5.0% | 5.0% | 5.0% |

The recommendation is stable. **Without the sentiment adjustment the split is identical**, because YouTube is already at the 5% minimum. The Project 1 link is therefore built into the engine, but it does not change the final split on this data.

## 7. Limitations
- **The data is simulated.** The platform differences (for example Google being best) come from the assumptions inside the generator. The project demonstrates the pipeline and method, not real market facts. Real campaign exports should be used before spending real money.
- The diminishing-returns exponent is an assumption, not estimated from data (see the sensitivity table).
- The benchmark ran on one Colab machine with one run per size, so times will vary. Spark was not tested on a cluster, and the MapReduce version is a Python implementation, not Hadoop.
- Net revenue means revenue minus ad spend, not accounting profit.
- Summary tables use 100,000 records, and the recommendation uses 1,000,000 records.
- Absolute rupee values are large because simulated impression counts are large. Compare platforms by ratios (ROAS, CPA), not by raw totals.

## 8. Files
- `daraz_ad_budget_optimizer.ipynb`: full notebook (generator, metrics, charts, benchmark, recommendation engine)
- `ads_10000.csv`, `ads_100000.csv`: sample simulated datasets
- `platform_kpi.csv`, `campaign_kpi.csv`: KPI tables
- `benchmark_results.csv`: Pandas vs MapReduce vs Spark timings
- `budget_recommendation.csv`: recommended budget split

## 9. Tech Stack
Python, Google Colab, pandas, NumPy, SciPy, PySpark, matplotlib

## 10. submitted by
- Muhammad Hassan
- f2023376343
- Course: Big Data Analytics
