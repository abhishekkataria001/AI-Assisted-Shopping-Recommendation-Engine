# AI-Assisted Shopping at Christmas: A Product Recommendation Engine for H&M Online

**Course assignment (AI course, PGDM 2027, Jaipuria Institute of Management, Noida)**
**Author:** Abhishek Kataria | **Submitted:** 22 December 2026
**Topic assigned by faculty:** *"AI-Assisted Shopping Experience Is the Talk of This Holiday Season"* (Retail / E-commerce)

---

## 1. Business problem

During the holiday season, an online fashion retailer sees a flood of shoppers and a huge range of products. Showing every shopper the same list of best-sellers wastes the chance to match each person with what they would actually buy. The question this project asks:

> **If an online retailer shows each shopper a personalised top 12 instead of one list for everyone, how many more shoppers find something they buy, and is it worth it?**

## 2. AI use case

A **product recommendation engine**. Each week, for every customer who shops, the engine ranks the 12 articles the customer is most likely to buy next (never an article they already own). **Success metric:** *hit-rate@12*, the share of customers who buy at least one of their 12 picks in that week. MAP@12, precision@12 and recall@12 are also reported.

## 3. Data (proxy data, stated openly)

| | |
|---|---|
| Dataset | *H&M Personalized Fashion Recommendations* (H&M Group, via Kaggle) |
| What it is | Real H&M purchases, Sep 2018 to Sep 2020, plus article and customer tables |
| Why it is a **proxy** | It contains real shopping behaviour but **no AI shopping assistant**. It tells us how a recommendation engine would have performed on past purchases, not how shoppers react to AI assistance. |
| "Online" definition | `sales_channel_id == 2` (store channel 1 has zero rows from Apr 2020, when stores closed). Channel 2 is 70.4% of rows, far above H&M's real online share, so it likely mixes in some store purchases. |
| Window used | Online purchases up to 31 Dec 2019 (before the pandemic changed shopping) |
| Sample | 250,000 randomly chosen customers (seed 42): 3,629,118 customer-article-day interactions, 68,581 distinct articles |

The **raw data is not in this repository** (see `DATA_DOCUMENTATION.md` for source, licence, column dictionary and how to download it).

## 4. Approach in one page

**Evaluation (walk-forward, leak-free).** For each week, the models see only data *before* that week and are scored on what customers actually bought *in* that week. Windows:

| Window | Dates | Purpose |
|---|---|---|
| Tuning | 1 to 14 Nov 2019 | Choose the settings once, then freeze them |
| Non-holiday comparison | 15 Sep to 31 Oct 2019 (7 weeks) | Is the result just a Christmas effect? |
| **Holiday test** | **15 Nov to 31 Dec 2019 (7 weeks)** | The real test |

**Models compared** (12 articles per customer per week):

| Model | Idea |
|---|---|
| A: last week's best-sellers | Same 12 for everyone: the previous 7 days' top sellers. The strongest simple benchmark. |
| B: last year's holiday best-sellers | Top 12 of 15 Nov to 31 Dec 2018. Does last Christmas repeat? |
| Item-CF only | "People who bought this also bought that": item-to-item similarity from co-purchases; a customer's recent purchases vote, newer ones count more |
| **Main: item-CF + recent popularity** | Item-CF plus a small weight on what is selling now |

Tuned settings (126 combinations tried on 1 to 14 Nov): look-back 240 days, candidate window 14 days, recency half-life 14 days, popularity weight 0.02.
Customers with no purchase history (cold start) receive Baseline A and are **reported separately**.
Uncertainty: customer-level bootstrap 95% confidence intervals.

## 5. Results (holiday test, returning customers, 74,275 customer-weeks)

| Model | Hit-rate@12 [95% CI] | MAP@12 |
|---|---|---|
| A: last week's best-sellers | 5.91% [5.73, 6.08] | 0.0071 |
| B: last year's holiday best-sellers | 2.54% [2.42, 2.65] | 0.0022 |
| Item-CF only | 5.52% [5.36, 5.69] | 0.0102 |
| **Main: item-CF + recent popularity** | **6.75% [6.57, 6.94]** | **0.0113** |

* **Main minus best-sellers: +0.84 percentage points** [+0.64, +1.05], about **+14%**. In plain words: about one extra customer in 100 finds something they buy each week.
* **Not just a Christmas effect:** the non-holiday lead is +0.75 pp [+0.54, +0.95].
* **Both ingredients are needed:** item-CF alone is *below* best-sellers (-0.39 pp); adding the small popularity weight adds +1.23 pp.
* **Last year's holiday list does not repeat:** 2.54%. Only 17% of holiday-2019 purchases were of articles also sold in Holiday 2018, though the product-type mix is almost the same (correlation 0.985).
* **Part of the lift is "another colour of what you own":** 43.2% of the main model's hits are another colour of a design the customer already bought (best-sellers: 6.4%). With **new designs only**, Main still wins: 6.25% vs 5.63%, **+0.62 pp** [+0.48, +0.75].
* **New customers (16% of customer-weeks) cannot be personalised:** every model gets 4.59%.
* **Fairness check by age band (best-sellers vs Main, %):** 16-24: 6.17 vs 6.29; 25-34: 6.44 vs 7.05; 35-44: 5.87 vs 7.05; 45-54: 5.56 vs 6.59; 55-64: 4.61 vs 6.51; 65+: 4.47 vs 7.43. No group is worse off; the youngest group gains least.
* **Variety:** the main model recommends about 11,300 different articles per week, against 17 for best-sellers.

Full tables are in `outputs/` (`03_results_headline.csv`, `03_lift_over_baselines.csv`, `03_results_by_age_band.csv`, and others).

## 6. Managerial insights

1. **Pilot, then A/B test.** The offline lift is about 0.8 pp of hit-rate; only a live test shows clicks and sales.
2. **Keep a best-seller layer.** Pure collaborative filtering scored below best-sellers; the blend wins.
3. **Refresh weekly.** Last year's list is a poor guide; 52% of holiday purchases were of articles first sold since 1 September.
4. **Onboard new customers** with a short style quiz or a first-purchase signal.
5. **Add an "other colours" slot,** and keep it separate from new-design discovery.
6. **Track fairness and variety** (the smallest gain is for 16 to 24 year-olds).

## 7. Limitations (please read)

* **Proxy data:** 2018 to 2019 fashion purchases with no AI assistant; the "online" flag is an approximation (see Section 3).
* **Offline test:** it shows who *would have bought*, not who *would have clicked*. A live A/B test is the real proof.
* **Small and one-off:** 250,000 customers; only one earlier holiday (2018) for the last-year baseline.
* **Modest absolute level:** about 7% of customers hit in a week; settings were tuned on only two weeks (1 to 14 Nov 2019), and the non-holiday comparison reuses those November settings.
* **Customer-level bootstrap intervals** reflect customer sampling, not changes in the market from year to year.

## 8. Responsible AI

* **Privacy and consent:** purchase history is personal data; use the minimum needed, set retention limits and be transparent with shoppers.
* **Fairness:** performance was checked by age band; monitoring should continue after launch.
* **Explainability:** show shoppers *why* an item is recommended ("because you bought...").
* **Data licence:** the Kaggle data is for non-commercial and academic use, so the raw data is not published here. Customer identifiers were replaced by integer codes in the working tables, and postal codes were dropped.

## 9. Repository contents

```
.
├── README.md                          this file
├── DATA_DOCUMENTATION.md              source, licence, columns, cleaning, proxy disclosure
├── requirements.txt                   Python packages
├── .gitignore                         keeps raw/processed data out of the repo
├── 00_data_check.ipynb                reads the raw files in chunks; checks columns, channels, ID links
├── 01_filter_and_sample.ipynb         online only, up to 31 Dec 2019, 250,000-customer sample, funnel
├── 02_cleaning_and_eda.ipynb          data-quality audit, cleaning, 7 EDA charts
├── 03_models_and_evaluation.ipynb     four models, tuning, walk-forward test, intervals, robustness, fairness
├── outputs/                           all figures (PNG), tables (CSV) and text summaries the notebooks produce
└── presentation/                      the 10-slide deck (PPTX and PDF)
```

## 10. How to reproduce

1. Download the three files from the [Kaggle competition page](https://www.kaggle.com/competitions/h-and-m-personalized-fashion-recommendations/data): `transactions_train.csv.zip`, `articles.csv.zip`, `customers.csv.zip` (you must accept the competition rules). Keep them **zipped**.
2. `pip install -r requirements.txt`
3. Set two optional environment variables (or keep the defaults, your Downloads folder and `Downloads/hm recommender`):
   `HM_DATA_DIR` = folder with the three zip files, `HM_PROJECT_DIR` = the folder holding these notebooks.
4. Run the notebooks in order: `00`, `01`, `02`, `03`. Notebook 01 creates `data/processed/` (not in the repo). Use at least 8 GB of RAM. Notebook 03's tuning step is the slowest.

The random seed is fixed (42), so the sample is the same each run.

## 11. References

1. H&M Group and Kaggle (2022). *H&M Personalized Fashion Recommendations* [Data set and competition]. https://www.kaggle.com/competitions/h-and-m-personalized-fashion-recommendations
2. Sarwar, B., Karypis, G., Konstan, J., and Riedl, J. (2001). Item-based collaborative filtering recommendation algorithms. *Proceedings of the 10th International Conference on World Wide Web (WWW '01)*, 285-295. ACM. https://doi.org/10.1145/371920.372071
3. Herlocker, J. L., Konstan, J. A., Terveen, L. G., and Riedl, J. T. (2004). Evaluating collaborative filtering recommender systems. *ACM Transactions on Information Systems*, 22(1), 5-53. https://doi.org/10.1145/963770.963772
4. Efron, B., and Tibshirani, R. J. (1993). *An Introduction to the Bootstrap*. Chapman and Hall.
5. News clipping provided with the assignment: "AI-Assisted Shopping Experience Is the Talk of This Holiday Season", Retail / E-commerce.

*H&M is a trademark of its owner. This is an independent student project; it is not affiliated with or endorsed by H&M.*
