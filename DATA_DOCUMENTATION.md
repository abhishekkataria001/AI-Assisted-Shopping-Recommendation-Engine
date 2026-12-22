# Data Documentation

## 1. Source

| | |
|---|---|
| Name | *H&M Personalized Fashion Recommendations* |
| Provider | H&M Group, released through Kaggle (competition launched 2022) |
| URL | https://www.kaggle.com/competitions/h-and-m-personalized-fashion-recommendations |
| Files used | `transactions_train.csv.zip`, `articles.csv.zip`, `customers.csv.zip` (the product images were **not** used) |
| Access | Free Kaggle account; accept the competition rules, then download from the *Data* tab |
| Period covered | 20 Sep 2018 to 22 Sep 2020 (full transactions file) |
| Licence / terms | Provided for non-commercial and academic use under the competition rules. Please read the rules on the competition page; this repository follows them by **not redistributing any raw or processed data**. |

**Citation:** H&M Group and Kaggle (2022). *H&M Personalized Fashion Recommendations.* https://www.kaggle.com/competitions/h-and-m-personalized-fashion-recommendations

## 2. Proxy-data disclosure

This project studies *AI-assisted shopping*, but the dataset contains **no AI shopping assistant and no clicks or impressions**, only purchases. It is therefore a **proxy**: it lets us test how well a recommendation engine would have predicted real purchases, which is the engine behind AI-assisted shopping. It cannot show how shoppers respond to an AI assistant. The "online" flag is also an approximation (Section 5).

## 3. Raw tables

| Table | Rows (full file) | Columns |
|---|---|---|
| `transactions_train` | 31,788,324 | `t_dat` (purchase date), `customer_id` (hashed), `article_id`, `price` (scaled, not currency), `sales_channel_id` (1 or 2) |
| `articles` | 105,542 | 25 descriptive columns, e.g. `article_id`, `prod_name`, `product_type_name`, `product_group_name`, `graphical_appearance_name`, `colour_group_name`, `perceived_colour_master_name`, `department_name`, `index_name`, `section_name`, `garment_group_name`, `detail_desc` |
| `customers` | 1,371,980 | `customer_id` (hashed), `age`, `club_member_status`, `fashion_news_frequency`, `postal_code`, and two flag columns |

Notebook 00 checks that every article and customer in a sample of transactions links to the other tables (100% matched).

## 4. From raw data to the analysis sample (notebook 01)

| Step | Rows or customers |
|---|---|
| All rows in the transactions file | 31,788,324 |
| Online only (`sales_channel_id == 2`) | 22,379,862 |
| Online, up to 31 Dec 2019 | 14,375,935 |
| Customers with at least one such purchase | 860,945 |
| Customers sampled at random (seed 42) | 250,000 (29%) |
| Rows kept for the sampled customers | 4,181,114 |
| After collapsing repeat rows (notebook 02) | 3,629,118 customer-article-day interactions |

**Why up to 31 Dec 2019:** the 2020 pandemic changed shopping patterns (store channel 1 has zero rows in April 2020), so later data would mix a different world into the test.
**Why 250,000 customers:** it keeps the project runnable on an 8 GB laptop. The sample matches the full online data closely: the largest monthly share difference is 0.05 percentage points, and mean age is 36.42 vs 36.38.

## 5. Why `sales_channel_id == 2` is treated as online (a documented assumption)

The data does not label the channels. Channel 2 is treated as online because channel 1 drops to zero rows in April 2020, when stores were closed, while channel 2 continues. Channel 2 holds 70.4% of rows, which is **far above H&M's real online share**, so it probably includes some store purchases. Results should be read as "purchases on channel 2", a proxy for online.

## 6. Processed tables (created locally, **not published**)

| File (in `data/processed/`) | What it holds |
|---|---|
| `transactions_online_sample.parquet` | Online purchases up to 31 Dec 2019 for the 250,000 sampled customers (4,181,114 rows) |
| `articles_sample.parquet` | The 68,581 articles bought in the sample, all 25 article columns |
| `customers_sample.parquet` | `customer_code`, `age`, `club_member_status`, `fashion_news_frequency` for the 250,000 customers |
| `customer_id_map.parquet` | Maps the original hashed customer id to an integer `customer_code`. Private; never upload. |
| `interactions_clean.parquet` | 3,629,118 rows: `customer_code`, `article_id`, `t_dat`, `qty` (units bought that day), `price`, `is_holiday` (purchase falls in 15 Nov to 31 Dec of 2018 or 2019) |
| `customers_clean.parquet`, `articles_clean.parquet` | Cleaned versions with derived fields such as age band |

**Privacy by design:** the working tables replace the hashed customer id with an integer code and drop `postal_code`.

## 7. Data quality audit and cleaning (notebook 02)

| Check | Result | Action |
|---|---|---|
| Rows | 4,181,114 (20 Sep 2018 to 31 Dec 2019) | none |
| Missing values (any column) | 0 | none |
| Rows with price <= 0 | 0 | none |
| Price min / median / max (H&M-scaled) | 0.00002 / 0.02541 / 0.59153 | plausible, no cleaning |
| Exact duplicate rows (same customer, article, day, price) | 518,752 (12.4%) | these are several units bought together |
| Rows sharing customer + article + day | 551,996 (13.2%) | collapsed into one interaction with a quantity |
| Article ids missing from the articles table | 0 | none |
| Customer codes missing from the customers table | 0 | none |
| Customers with missing age | 3,213 (1.29%) | kept as age band "Unknown" |
| Customers with missing club status | 1,659 | kept as "UNKNOWN" |

## 8. Key data facts used in the story (notebook 02)

* 40.7% of customers bought on only one day; the median customer bought 6 items.
* Only 4.6% of customer-article pairs are ever bought again.
* The top 1% of articles make 16.0% of interactions; 27.3% of articles have fewer than 5 interactions.
* Holiday 2018 vs 2019 product-type mix correlation: 0.985 (rank correlation 0.917).
* In the holiday test window: 86.0% of purchases are of articles already bought in training; 52.0% are of articles first sold on or after 1 Sep 2019; 17.0% are of articles also bought in Holiday 2018.

## 9. Limitations of the data

* No clicks, views, or AI-assistant interactions; purchases only.
* The online/store flag is inferred, and a customer may buy in both channels.
* Only two holiday seasons are available for training (2018) and testing (2019), and one is used for the last-year baseline.
* `price` is scaled, so it is not used as a currency amount.
* Age is missing for 1.29% of sampled customers; gender and other demographics are not available.
* Customers who never bought online in the window are not in the data, so results describe returning and new *buyers*, not all visitors.

## 10. Ethical use

The data is pseudonymised by the provider. This project does not attempt to identify anyone. In the deck, the customer shown on slide 6 is a real record from the sample with an **invented first name**, because the data holds no names. No postal codes or original identifiers are published.
