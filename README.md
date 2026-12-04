# Customer Retention Analysis with RFM and Power BI

**Business question:** Which customer segments should marketing test first for retention, and how should it allocate the pilot budget?

I used pandas in Google Colab to clean retail transactions, segment **5,438 customers**, and measure who bought again in a later 60-day window. I then modeled retention campaign ROI under four scenarios and built a one-page Power BI report that connects the results to a **£600 pilot budget**.

**Recommendation:** Prioritize **Top** customers for testing. They were the only segment with positive modeled ROI in all four scenarios, including **74.2%** when expected spend was halved in the mid-lift scenario. Allocate **£200 each to Top and Loyal**, **£100 each to Developing and At-risk**, and **£0 to Lost** in the first round. Campaign impact remains unmeasured.

<!-- After adding the report screenshot at the path below, remove the comment markers to display it on GitHub.
![Power BI report showing observed repurchase rates, modeled ROI, and the proposed pilot budget](images/power-bi-report.png)
-->

## Data and preparation

The [Online Retail II CSV on Kaggle](https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci) comes from the [UCI Online Retail II dataset](https://archive.ics.uci.edu/dataset/502/online+retail+ii), which covers transactions at a UK online retailer from **1 December 2009 to 9 December 2011**. A row represents a transaction line. One invoice can contain multiple product lines.

| Data quality check | Result | Decision |
| --- | ---: | --- |
| Raw transaction lines | 1,067,371 | Retained the raw data for auditing. |
| Missing customer ID | 243,007 (22.77%) | Excluded from customer-level analysis because the rows could not be attributed to a customer. |
| Missing description | 4,382 (0.41%) | Retained otherwise eligible rows because RFM uses IDs, dates, invoices, quantities, and prices. |
| Cancellation-prefixed rows | 19,494 | Excluded from purchase activity. Of these, 19,493 also had negative quantities. |
| Negative quantities without a cancellation prefix | 3,457 | Checked for a positive price, a customer ID, and a valid date. Zero rows met all three conditions. |
| Zero or negative prices | 6,207 | Excluded from the purchase and customer credit calculations. |
| Eligible customer credit lines | 18,744 | Used to reduce Monetary and follow-up net spend when recorded in the corresponding window. |

Audit counts can overlap. I parsed invoice dates into a separate field and checked for failed parses while preserving the original text. A qualifying purchase line required a known customer, valid date, positive quantity and price, and an invoice without a cancellation prefix. I calculated line value as quantity × unit price. A credit required a known customer, valid date, positive price, negative quantity, and a cancellation prefix.

Across the full dataset, the purchase rules yielded **805,549 lines**, **36,969 distinct invoices**, **5,878 customers**, and **£17,743,429.18 in gross purchase value**. The segmentation used the **5,438 customers with qualifying purchase history before the cutoff**.

## RFM scoring and segment design

I froze the customer snapshot on **1 October 2011**. Every score used only transactions before that date.

| Metric | Definition | Scoring logic |
| --- | --- | --- |
| **Recency (R)** | Calendar days since the last qualifying purchase | Scores 5 to 1 for 0–30, 31–90, 91–180, 181–365, and over 365 days. |
| **Frequency (F)** | Number of distinct qualifying purchase invoices | Scores 1 to 5 for 1, 2, 3–5, 6–10, and 11+ orders. |
| **Monetary (M)** | Gross qualifying purchases minus recorded customer credits | Score 1 for net spend of £0 or below. Scores 2 to 5 use the 25th, 50th, and 75th percentiles as thresholds. |

Frequency counted invoices so a multi-product order contributed once. I used fixed order bands because **1,637 customers (30.1%) bought once**, so equal-sized groups would be sensitive to ties. Median net spend was **£788.82** against a mean of **£2,622.25** and a maximum of **£518,717.33**. Percentile thresholds handled that spread while preserving non-positive balances in their own score band. The Monetary thresholds were approximately **£316.25**, **£788.82**, and **£2,093.18**.

| Segment | Assignment rule | Customers | Median recency | Median orders | Median net spend |
| --- | --- | ---: | ---: | ---: | ---: |
| Top | Bought within 90 days, placed at least 6 orders, and scored 4 or 5 on Monetary | 1,116 | 22 days | 11 | £4,061.38 |
| Loyal | Bought within 180 days, placed at least 3 orders, and had positive net spend, after assigning Top | 997 | 87 days | 4 | £1,206.34 |
| Developing | Bought within 180 days and met neither Top nor Loyal criteria | 812 | 60 days | 1 | £387.33 |
| At-risk | Last purchase 181–365 days ago | 1,445 | 306 days | 2 | £551.11 |
| Lost | Last purchase over 365 days ago | 1,068 | 493 days | 1 | £300.62 |

I kept **Developing** as a segment because a recent first-time buyer gives marketing a second-purchase opportunity. The time and order bands are business rules for this project. The later purchase window checks how these groups behaved after assignment.

## Observed 60-day repurchase

I held segment assignments fixed and checked qualifying purchases from **1 October through 29 November 2011**. Each customer counted once if they bought during the window. Customers who first appeared during follow-up were outside the original cohort.

| Segment | Repurchased | Customers at cutoff | Observed rate |
| --- | ---: | ---: | ---: |
| Top | 822 | 1,116 | 73.66% |
| Loyal | 439 | 997 | 44.03% |
| Developing | 276 | 812 | 33.99% |
| At-risk | 335 | 1,445 | 23.18% |
| Lost | 103 | 1,068 | 9.64% |
| **Overall** | **1,975** | **5,438** | **36.32%** |

Top customers came back much more often than the other segments. This gives marketing a reason to test early access or a low-cost message before offering broad discounts to a group with a high historical repurchase rate.

## Campaign economics and sensitivity analysis

The model assumes **£1 per contact** and a **30% contribution margin**. For each segment, I used average 60-day net spend among historical repurchasers as a proxy for how much an additional repurchaser might spend. I used the mean to estimate total contribution and stress-tested it at half its original value because large buyers can pull it upward.

- **Contribution per extra repurchaser** = average net spend per historical repurchaser × assumed contribution margin.
- **Break-even lift in percentage points** = cost per contact ÷ contribution per extra repurchaser × 100.
- **Modeled ROI** = (assumed absolute lift as a decimal × contribution per extra repurchaser − cost per contact) ÷ cost per contact.

| Segment | Avg. net spend per repurchaser | Break-even lift | Low lift +0.25 pp | Mid lift +0.75 pp | High lift +1.50 pp | Mid lift, half spend |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Top | £1,548.54 | 0.22 pp | 16.1% | 248.4% | 596.8% | 74.2% |
| Loyal | £551.00 | 0.60 pp | −58.7% | 24.0% | 147.9% | −38.0% |
| Developing | £511.16 | 0.65 pp | −61.7% | 15.0% | 130.0% | −42.5% |
| At-risk | £507.01 | 0.66 pp | −62.0% | 14.1% | 128.2% | −43.0% |
| Lost | £375.13 | 0.89 pp | −71.9% | −15.6% | 68.8% | −57.8% |

Applying the same assumed lift to every segment makes the economics comparable. For example, **0.75 pp** would raise the Top repurchase rate from **73.66% to 74.41%**. The data contain transaction history, so the actual lift from outreach requires a controlled experiment. The holdout also covers a single period and may reflect seasonality.

## Proposed £600 pilot

| Segment | Budget | Action |
| --- | ---: | --- |
| Top | £200 | Test early access or VIP messaging. |
| Loyal | £200 | Test reminders based on prior purchases. |
| Developing | £100 | Test second-purchase messaging for one-order customers. |
| At-risk | £100 | Test win-back messaging, starting with customers who had a stronger purchase history. |
| Lost | £0 | Defer paid outreach during this round. |

Randomly assign eligible customers within each tested segment to treatment and control. Compare **60-day contribution per assigned customer after campaign costs**. Track repurchase lift alongside it. The proposed pilot can validate execution and give an initial signal. It is too small to reliably detect sub-percentage-point changes, so size a larger test before moving significant spend. If an offer includes a discount, account for redemptions and margin effects in the measured economics.

## Power BI report

The report shows **5,438 customers**, **36.32% observed repurchase**, and **£600 proposed spend**, alongside an observed repurchase bar chart, the modeled ROI matrix, and the segment-level budget table.

The Excel export contains **5 rows in `Segments`** and **20 rows in `Scenarios`**. In Power BI, a one-to-many relationship on `Segment` filters from `Segments` to `Scenarios`. The repurchase measure divides total repurchasers by total customers so the overall rate is weighted correctly. The ROI measure uses `SELECTEDVALUE` for each segment-scenario cell. I reconciled the bar chart, the three cards, and sample ROI cells against the notebook.

## Reproduce the analysis

1. Download and unzip the [Kaggle dataset](https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci).
2. Open the project notebook in **Google Colab**, upload `online_retail_II.csv` to the Colab Files panel, and run the cells in order. The notebook uses **pandas** and exports `retention_report_data.xlsx`.
3. Open the report in **Power BI Desktop**. To rebuild the model, import both sheets of `retention_report_data.xlsx` and relate the tables by `Segment`.

| File | Purpose |
| --- | --- |
| Colab notebook (`.ipynb`) | Data audit, cleaning, RFM scoring, holdout analysis, scenario model, and Excel export |
| `retention_report_data.xlsx` | Aggregate input tables for Power BI |
| `customer_retention_report.pbix` | Suggested filename for the interactive Power BI report |
| `images/power-bi-report.png` | Suggested path for the report screenshot shown in this README |

**Data attribution:** Chen, D. (2012). *Online Retail II*. UCI Machine Learning Repository. [DOI: 10.24432/C5CG6D](https://doi.org/10.24432/C5CG6D). Dataset licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
