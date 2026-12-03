# Global Superstore: Sales Growth and Profitability Analysis

A Power BI portfolio project exploring where sales growth translates into profit—and where discounts, product mix, and customer economics deserve closer attention.

**Tools:** Power BI Desktop · Power Query (M) · DAX · Dimensional modeling

**Status:** Analysis and documentation draft. The original Power BI measures and screenshots still need the corrections listed below before publication.

## Business context

This academic project uses the Global Superstore sample dataset to examine retail sales performance across products, customers, and geographic markets from 2011 to 2014. It is an analytical case study, not a report of work performed for a real client.

The central question is:

> Where should management focus to improve profitability while maintaining sales growth?

The analysis addresses five supporting questions:

1. Is profit keeping pace with revenue, especially during the peak quarter?
2. Which discount bands concentrate loss-making transactions?
3. Are unprofitable product groups consistently unprofitable across discount levels?
4. Which markets require a pricing review before further expansion?
5. Do the highest-revenue customers also generate attractive profits?

## Dataset

| Attribute | Description |
|---|---|
| File | `Global_Superstore2.csv` |
| Period | 2011–2014 |
| Size | 51,290 records; 24 source columns |
| Grain | An order line, rather than a complete order |
| Main fields | Order and ship dates, customer, geography, product, sales, quantity, discount, profit, shipping cost |
| Customer identifiers | 1,590 distinct Customer IDs |
| CSV encoding | Windows-1252 |
| Date format | Day-month-year |

The dataset's original download URL and redistribution terms have not yet been documented. These must be confirmed before publishing the raw CSV. Monetary values are presented in USD, consistent with the original dashboard formatting; the source documentation should confirm this convention.

## Workflow and model

The implemented workflow is:

**CSV → Power Query transformations → dimensional model → DAX measures → Power BI dashboards**

Power Query steps include trimming and cleaning text, removing selected columns, checking duplicate records, converting dates and numeric types, and creating fact and dimension tables.

The main model contains:

| Table | Role |
|---|---|
| `Fact_Sales` | Order-line sales, profit, discount, shipping cost, and related keys |
| `Dim_Date` | Calendar attributes for time analysis |
| `Dim_Customer` | Customer names and segments |
| `Dim_Product` | Product identifiers and category attributes |
| `Dim_Location` | Geographic attributes linked through LocationID |
| `Measure` | DAX measures for dashboard analysis |

The report has five pages: Executive Overview, Sales Performance, Profit Analysis, Customer Analysis, and Operations. Dashboard previews will be added after the metric corrections are validated.

**Executive Overview**
<img width="1297" height="727" alt="image" src="https://github.com/user-attachments/assets/319759a9-78f2-44aa-9a17-5ce7c6f71571" />

**Sales Performance**
<img width="1301" height="726" alt="image" src="https://github.com/user-attachments/assets/3ada9d65-e4ae-44c8-b279-1d112febbd50" />

**Profit Analysis**
<img width="1292" height="722" alt="image" src="https://github.com/user-attachments/assets/1579b3aa-21ae-4952-9f64-d8894f430a63" />

**Customer Analysis**
<img width="1300" height="727" alt="image" src="https://github.com/user-attachments/assets/6d4b5b64-4cc5-47ce-9ee9-2015b1ec28dd" />

**Operations**
<img width="1292" height="722" alt="image" src="https://github.com/user-attachments/assets/833f9a7b-ca53-4396-a66d-167d2ad6cf01" />


## Performance snapshot

These figures cover the complete CSV, without report filters. Profit margin is total profit divided by total sales.

| Metric | Value |
|---|---:|
| Total sales | $12,642,502 |
| Total profit | $1,467,457 |
| Profit margin | 11.61% |
| Order lines | 51,290 |
| Loss-making order lines | 12,544 |
| Loss-making line rate | 24.46% |

## Key findings and recommended actions

### 1. Peak-quarter revenue growth weakened in its conversion to profit

Full-year sales grew 26.25% in 2014, while profit grew 23.89%. The annual profit margin fell from 11.95% to 11.73%.

The deterioration was more visible in Q4:

| Metric | Q4 2013 | Q4 2014 |
|---|---:|---:|
| Sales | $1,072,850 | $1,481,189 |
| Profit | $140,699 | $167,983 |
| Profit margin | 13.11% | 11.34% |

Furniture's Q4 sales increased approximately 32.7%, while its profit fell approximately 10.9%. Office Supplies grew Q4 sales by approximately 36.0%, with little change in profit. Technology's Q4 margin improved from 14.45% to 15.21%.

**Recommended action:** Review peak-season pricing and promotion results separately for Furniture and Office Supplies. Track margin alongside sales, rather than judging promotions by revenue alone.

At the Q4 2013 margin, Q4 2014 sales would imply approximately $26,268 more profit. This is a historical-margin scenario, not a forecast or a demonstrated recoverable benefit.

### 2. A small share of heavily discounted lines concentrates most gross losses

| Discount band | Order lines | Loss-making line rate | Net profit |
|---|---:|---:|---:|
| 0% | 29,009 | 0.00% | $1,770,695 |
| Above 0% through 20% | 10,953 | 21.58% | $511,444 |
| Above 20% through 40% | 4,367 | 76.21% | -$187,271 |
| Above 40% | 6,961 | 98.43% | -$627,411 |

Lines discounted above 40% represent 13.57% of all records. The negative-profit lines within this band account for approximately 68.2% of gross losses across the dataset.

Here, gross losses means the absolute sum of negative line profits, without offsetting profitable lines. Net profit in the table includes both profitable and loss-making lines within each band.

**Recommended action:** Begin pricing reviews with discounts above 40%, then evaluate the 20–40% range by product and country. Use category-specific margin checks rather than assuming a universal safe discount threshold.

This relationship is observational. Country, product mix, and other factors may explain part of it; the data does not establish how demand would respond to a lower discount.

### 3. Tables require a targeted pricing review before a category exit

Tables generated $757,042 in sales and a net loss of $64,083, a margin of -8.46%. Performance differed sharply by discount band:

| Tables discount band | Net profit | Profit margin |
|---|---:|---:|
| 0% | $60,447 | 23.09% |
| Above 0% through 20% | $8,011 | 4.97% |
| Above 20% through 40% | -$38,188 | -18.09% |
| Above 40% | -$94,353 | -76.73% |

**Recommended action:** Investigate Tables transactions discounted above 20%, broken down by market and product. Profitable lower-discount transactions suggest that removing the entire category would be premature.

The observed discount boundary is a review trigger, not an experimentally validated optimal policy.

### 4. Low market revenue does not automatically justify expansion

| Country | Sales | Net profit | Observed line discounts |
|---|---:|---:|---|
| Turkey | $108,508 | -$98,447 | 60% on every line |
| Nigeria | $54,350 | -$80,751 | 70% on every line |

Together, these countries represent approximately 1.29% of total sales but a combined net loss of $179,198.

**Recommended action:** Review country-level pricing and discount configurations before increasing marketing or sales investment. China and India, with historical margins of approximately 21.51% and 21.89%, respectively, warrant further opportunity assessment, subject to demand and operating constraints.

The fixed discounts within Turkey and Nigeria are also important characteristics of this sample dataset. They should not be interpreted as evidence about actual national markets.

### 5. Revenue rankings can hide unprofitable customer relationships

The ten highest-revenue Customer IDs account for only approximately 2.47% of total sales, which does not support a claim of heavy dependence on the top ten customers.

Sean Miller is among the top five customer names by revenue, with approximately $35,171 in sales, but a net loss of approximately $410. Across all Customer IDs, 297 have negative cumulative profit; together they generate approximately $1.213 million in sales and a net loss of $157,135.

**Recommended action:** Assess customers using both revenue and profit. Review the product and discount mix of high-revenue, low-profit customers before offering additional incentives. A revenue-versus-profit scatter plot would make these cases easier to identify.

## Metric corrections required before publishing

| Area | Current issue | Required correction |
|---|---|---|
| Order count | `COUNT(Order ID)` counts lines | Keep a separately labeled line count and validate a composite order key |
| Order identity | Order ID alone is not unique across customer/date combinations | Document and validate the chosen order-key convention |
| Loss-making orders | Current measure counts negative-profit lines | Separate line losses from orders with negative total profit |
| Returning customers | More than one line is treated as a repeat purchase | Count distinct validated orders per customer; define the observation window |
| Active customers | A dimension count may not respond to fact-side time/geography filtering | Count Customer IDs in the filtered fact table |
| Shipping time | Ship date is treated as delivery date | Label the metric as order-to-ship time; do not claim on-time delivery |
| Discount amount | Current measure sums `Sales × Discount` | Confirm whether Sales is before or after discount before defining monetary discount |
| Product names | Some Product IDs map to multiple names; the model retains one | Validate product identity before publishing product-name rankings |

There are 25,035 distinct Order IDs in the CSV. A provisional combination of Order ID, Customer ID, and Order Date produces 25,754 groups. This is an analytical convention requiring documentation, not a source-verified order count.

## Limitations

- The dataset is an educational sample; findings should not be represented as proven outcomes for a real company.
- Historical associations do not establish causal effects or the impact of a proposed policy.
- No delivery receipt date, delivery commitment, acquisition cost, or customer satisfaction data is available in the supplied CSV.
- Shipping Cost must not be deducted again from Profit without confirming the source definition of Profit.
- A multi-line purchase does not establish repeat purchasing, and repeat purchasing alone does not establish loyalty or retention.
- Recommendations are proposed actions; no realized savings or business uplift is claimed.

## Intended repository contents

| Location | Purpose | Current stage |
|---|---|---|
| `README.md` | Project overview, findings, and limitations | This draft |
| `data/Global_Superstore2.csv` | Source CSV | Available; source attribution pending |
| `powerbi/De_An.pbip` | Power BI project entry point | Available in the supplied project |
| `powerbi/De_An.Report/` | Report definitions | Available; screenshots pending corrections |
| `powerbi/De_An.SemanticModel/` | Model, Power Query, and DAX definitions | Available; metric corrections pending |
| `images/` | Validated dashboard previews and model diagram | To be added |
| `docs/metric_definitions.md` | Final metric definitions and validation | To be added |
| `.gitignore` | Exclude local Power BI settings and caches | To be reviewed |

Keep the `.pbip`, `.Report`, and `.SemanticModel` items together so that their relative project references remain valid.

## Reproducing the analysis

1. Place the CSV in the intended `data/` directory.
2. Open `powerbi/De_An.pbip` in a compatible Power BI Desktop installation.
3. Update the CSV source path in Power Query. The supplied project currently contains an absolute path from the author's computer.
4. Apply the documented metric corrections and refresh the model.
5. Validate whole-period totals against the performance snapshot and inspect filtered results before exporting screenshots.

The corrected dashboard has not yet been refreshed or visually validated in Power BI Desktop. The findings above were checked against the supplied CSV and should be reconciled with the revised report before the repository is presented as complete.
