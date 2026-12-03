# Global Superstore: Detailed Business Analysis

> **Main finding:** Sales growth is positive, but profitability varies sharply across discount bands, product groups, markets, and customers. Management should investigate concentrated sources of losses before expanding sales through additional discounts.

This document supports a Power BI portfolio project built with **Power Query, dimensional modeling, and DAX**. SQL was not used in the original project. It develops the business interpretation of the supplied CSV and distinguishes observed results, hypotheses, and proposed actions.

**Scope:** January 2011–December 2014, all records, without dashboard filters. Monetary values use USD formatting consistent with the original report; the original source documentation should confirm the currency convention.

**Validation status:** The results below were independently recalculated from the supplied CSV. They are not confirmation that the revised DAX measures have been refreshed or visually validated in Power BI Desktop. Recommendations have not been implemented or tested as business interventions.

## Contents

- [1. Business questions and analytical definitions](#1-business-questions-and-analytical-definitions)
- [2. Executive assessment](#2-executive-assessment)
- [3. Growth quality and peak-season profitability](#3-growth-quality-and-peak-season-profitability)
- [4. Discount bands and loss concentration](#4-discount-bands-and-loss-concentration)
- [5. Product portfolio: diagnosing the Tables problem](#5-product-portfolio-diagnosing-the-tables-problem)
- [6. Geographic markets: profitability before expansion](#6-geographic-markets-profitability-before-expansion)
- [7. Customer value: revenue is only one dimension](#7-customer-value-revenue-is-only-one-dimension)
- [8. Shipping economics and measurement boundaries](#8-shipping-economics-and-measurement-boundaries)
- [9. Recommended action priorities](#9-recommended-action-priorities)
- [10. Dashboard changes that support the analysis](#10-dashboard-changes-that-support-the-analysis)
- [11. Limitations and reproducibility](#11-limitations-and-reproducibility)

## 1. Business questions and analytical definitions

The central business question is:

> Which parts of the business should be investigated first to improve profitability while protecting economically valuable sales?

Supporting questions:

1. Is profit growth keeping pace with sales growth?
2. Where do loss-making transactions concentrate?
3. Is the Tables category unprofitable across all observed selling conditions?
4. Which geographic markets require a pricing review before expansion?
5. Are high-revenue customers also profitable?
6. How do shipping costs compare after accounting for sales value?

### Dataset and grain

| Attribute | Definition |
|---|---|
| Source file | `Global_Superstore2.csv` |
| Source size | 51,290 rows and 24 columns |
| Row grain | One recorded product line within an order |
| Encoding | Windows-1252 |
| Date interpretation | Day-month-year |
| Customer grouping | Customer ID |
| Product-group analysis | Category and Sub-Category from the source CSV |
| Time grouping | Order Date |

### Metric definitions

| Metric | Calculation or interpretation |
|---|---|
| Sales | Sum of the source `Sales` field |
| Profit | Sum of the source `Profit` field; no additional cost deduction |
| Profit margin | Sum of Profit / Sum of Sales |
| Order lines | Number of source records |
| Loss-making lines | Records where Profit < 0 |
| Gross losses | Absolute sum of negative line profits, without offsetting positive lines |
| Net profit | Profit after positive and negative line profits are combined |
| Analytical order key | Combination of Order ID, Customer ID, and Order Date |
| Loss-making orders | Analytical order groups whose summed Profit is negative |
| Active customers | Distinct Customer IDs with a transaction in the selected scope |
| Repeat-purchase customers | Customer IDs with at least two analytical orders in the selected scope |
| Shipping cost ratio | Sum of Shipping Cost / Sum of Sales |

### Why order identity needs an explicit convention

The CSV has **25,035 distinct Order IDs**, but some IDs occur under more than one customer or order date. Counting rows overstates orders, while counting Order ID alone merges some apparently separate purchases.

Using **Order ID + Customer ID + Order Date** gives **25,754 analytical order groups**. Within these groups, the supplied data has consistent Ship Dates. This is a documented analytical convention, not a source-confirmed transactional primary key.

For reporting, line-level and order-level statistics must remain separate. A negative line does not necessarily make the whole order unprofitable.

## 2. Executive assessment

| Full-period metric | Result |
|---|---:|
| Sales | $12,642,501.91 |
| Net profit | $1,467,457.29 |
| Profit margin | 11.61% |
| Order lines | 51,290 |
| Analytical order groups | 25,754 |
| Average sales per analytical order | $490.89 |
| Average profit per analytical order | $56.98 |
| Active customers | 1,590 |
| Loss-making lines | 12,544 / 24.46% |
| Loss-making analytical orders | 6,314 / 24.52% |
| Gross losses from negative lines | $920,646.16 |

The business is profitable in aggregate. However, aggregate profit conceals substantial offsetting outcomes: positive-profit lines contribute approximately **$2.388 million**, while negative-profit lines offset this by approximately **$0.921 million**.

This does not mean that all losses can be recovered. Removing or repricing transactions could change demand, customer behavior, product mix, and costs. It does indicate that investigating loss concentration is more informative than reporting revenue growth alone.

The strongest investigation priorities are:

- High-discount transactions, especially above 40%.
- Tables sold under deeper discount conditions.
- Country-level pricing patterns in Turkey and Nigeria.
- Peak-quarter performance in Furniture and Office Supplies.
- High-revenue customers with low or negative cumulative profit.

These are overlapping views of the same dataset. Their losses or scenario amounts must **not** be added together as independent improvement opportunities.

## 3. Growth quality and peak-season profitability

### Evidence

| Year | Sales | Net profit | Profit margin |
|---|---:|---:|---:|
| 2011 | $2,259,450.90 | $248,940.81 | 11.02% |
| 2012 | $2,677,438.69 | $307,415.28 | 11.48% |
| 2013 | $3,405,746.45 | $406,935.23 | 11.95% |
| 2014 | $4,299,865.87 | $504,165.97 | 11.73% |

Sales and profit increased in every year. In 2014, however, sales grew **26.25%**, while profit grew **23.89%**. Annual margin declined by approximately **0.22 percentage points**.

The peak quarter shows a larger gap:

| Metric | Q4 2013 | Q4 2014 | Change |
|---|---:|---:|---:|
| Sales | $1,072,850.38 | $1,481,189.35 | +38.06% |
| Profit | $140,699.09 | $167,982.94 | +19.39% |
| Profit margin | 13.11% | 11.34% | -1.77 percentage points |

The margin movement differs by category:

| Category | Q4 2013 margin | Q4 2014 margin | Additional observation |
|---|---:|---:|---|
| Furniture | 8.11% | 5.44% | Sales rose about 32.7%, but profit fell about 10.9% |
| Office Supplies | 17.05% | 12.59% | Sales rose about 36.0%, while profit was nearly unchanged |
| Technology | 14.45% | 15.21% | Margin improved alongside higher sales |

### Interpretation

The concern is not a general decline in sales. It is weaker conversion of incremental revenue into profit, particularly in Furniture and Office Supplies during Q4 2014.

The category results narrow the investigation: an overall margin decline should not lead to identical actions across all categories. Technology's margin improved during the same quarter.

Deep-discount losses also increased. Q4 net profit for lines discounted above 40% moved from approximately **-$49,757 in 2013** to **-$74,502 in 2014**. This is consistent with the broader discount concern, but it is not a complete causal decomposition of the margin decline.

### Recommended action

Review peak-season promotions by category, discount band, and country. Evaluate promotions using sales, net profit, margin, and loss-making line rate together. The dataset does not contain a campaign identifier, so campaign-level attribution would require additional data.

### Scenario and boundary

Applying the Q4 2013 margin to Q4 2014 sales produces approximately **$26,268 more profit** than observed. This is a benchmark scenario with sales held constant. It is not a prediction, a measured policy effect, or a guaranteed saving.

**Suggested visual:** Quarterly sales and profit margin, supported by a Q4 year-over-year category matrix.

## 4. Discount bands and loss concentration

### Evidence

Discount bands use non-overlapping boundaries: 0%; above 0% through 20%; above 20% through 40%; above 40%.

| Discount band | Lines | Sales | Net profit | Margin | Loss-making line rate |
|---|---:|---:|---:|---:|---:|
| 0% | 29,009 | $6,992,411 | $1,770,695 | 25.32% | 0.00% |
| >0% to 20% | 10,953 | $3,719,880 | $511,444 | 13.75% | 21.58% |
| >20% to 40% | 4,367 | $1,083,898 | -$187,271 | -17.28% | 76.21% |
| >40% | 6,961 | $846,313 | -$627,411 | -74.13% | 98.43% |

Above-40% discounts account for **13.57% of lines** and about **6.69% of sales**. Negative-profit lines in this band contribute **$627,831** of the dataset's **$920,646** gross losses, or approximately **68.2%**.

The band's net loss is slightly smaller than its gross losses because a small number of positive-profit lines partially offset those losses.

### Interpretation

Losses are concentrated rather than evenly distributed across selling conditions. A pricing review can therefore start with a relatively small share of records.

The 20–40% band also deserves attention: more than three quarters of its lines lose money. A review focused only on extreme discounts would miss this second concentration.

### Recommended action

1. Review transactions above 40% discount first, using country and product-group breakdowns.
2. Examine the 20–40% band to identify categories requiring stricter margin controls.
3. Track the contribution of each band to sales, profit, and gross losses over time.
4. Test revised discount rules on a limited scope before wider adoption, measuring both demand and profit outcomes.

### What the data does not prove

The pattern is an association. Different countries and products may have different discount policies and cost structures. The dataset does not establish that the same sales volume would remain after lowering discounts.

The absence of losses in the zero-discount band is a feature of this sample, not a universal retail rule.

**Suggested visual:** Discount-band matrix with line count, margin, and loss-making line rate; use a separate bar chart for gross-loss contribution.

## 5. Product portfolio: diagnosing the Tables problem

### Evidence at category level

| Category | Sales | Net profit | Margin |
|---|---:|---:|---:|
| Technology | $4,744,557 | $663,779 | 13.99% |
| Office Supplies | $3,787,070 | $518,474 | 13.69% |
| Furniture | $4,110,874 | $285,205 | 6.94% |

Furniture generates approximately **32.5% of sales** but only **19.4% of net profit**. Its margin is about half that of the other categories.

Within Furniture, Tables generate **$757,042 in sales** and a **$64,083 net loss**, a margin of **-8.46%**. Tables are the only sub-category with negative full-period net profit in this CSV.

### Evidence within Tables

| Discount band | Sales | Net profit | Margin |
|---|---:|---:|---:|
| 0% | $261,809 | $60,447 | 23.09% |
| >0% to 20% | $161,204 | $8,011 | 4.97% |
| >20% to 40% | $211,067 | -$38,188 | -18.09% |
| >40% | $122,962 | -$94,353 | -76.73% |

### Interpretation

The category's aggregate loss does not mean every Tables transaction is unattractive. Non-discounted and lower-discount transactions remain profitable in aggregate, while deeper-discount transactions offset those gains.

This supports a more specific question than “Should Tables be removed?”:

> Which Tables products and markets can sustain profitable sales under an appropriate pricing policy?

### Recommended action

Start with Tables transactions discounted above 20%. Examine market, individual product identity, selling price, and recorded profit before deciding whether to reprice, restrict discounts, or discontinue selected items.

Avoid an immediate category-wide exit. The observed 20% boundary is an investigation trigger, not a proven optimal discount cap.

### Product identity limitation

The CSV contains **457 Product IDs associated with more than one Product Name**. The existing Power Query product dimension deduplicates on Product ID and retains a name. Consequently, product-name rankings may depend on which name is retained.

Validate product identity before making SKU-level recommendations. The sub-category findings here use source-row labels rather than relying on the deduplicated product-name mapping.

**Suggested visual:** Sub-category sales versus profit scatter plot, followed by a Tables discount-band matrix.

## 6. Geographic markets: profitability before expansion

### Evidence at market level

| Market | Sales | Net profit | Margin |
|---|---:|---:|---:|
| APAC | $3,585,744 | $436,000 | 12.16% |
| EU | $2,938,089 | $372,830 | 12.69% |
| US | $2,297,201 | $286,397 | 12.47% |
| LATAM | $2,164,605 | $221,643 | 10.24% |
| EMEA | $806,161 | $43,898 | 5.45% |
| Africa | $783,773 | $88,872 | 11.34% |
| Canada | $66,928 | $17,817 | 26.62% |

Market totals hide large country differences:

| Country | Sales | Net profit | Margin | Relevant pattern |
|---|---:|---:|---:|---|
| Turkey | $108,508 | -$98,447 | -90.73% | All lines discounted 60% |
| Nigeria | $54,350 | -$80,751 | -148.57% | All lines discounted 70% |
| China | $700,562 | $150,683 | 21.51% | Historically profitable at meaningful sales volume |
| India | $589,650 | $129,072 | 21.89% | Historically profitable at meaningful sales volume |

Turkey and Nigeria together contribute approximately **1.29% of sales** and a combined net loss of **$179,198**.

### Interpretation

A low revenue share is not enough to classify a market as an expansion opportunity. Additional sales under an unfavorable pricing structure could increase losses.

Likewise, Canada's high observed margin is not sufficient to justify aggressive investment: its sales base is small. Opportunity assessment should consider scale and profitability together.

### Recommended action

Review Turkey and Nigeria's discount settings before recommending additional marketing or sales investment. Investigate whether profitable practices in China and India reflect favorable product mix, pricing, or other factors that can be tested elsewhere.

Do not treat the combined historical loss as automatically recoverable. Demand, local costs, and the sample's construction limit that interpretation.

The country-wide fixed discount values are also a sample-data characteristic. These observations describe the supplied records, not actual national retail markets.

**Suggested visual:** Country sales-versus-profit scatter plot, with a country-by-discount matrix for diagnostic detail.

## 7. Customer value: revenue is only one dimension

### Evidence

The dataset contains **1,590 Customer IDs**. The ten highest-revenue IDs account for approximately **2.47% of total sales**. This does not support a claim of heavy dependence on the top ten customers.

Sean Miller is among the top five customer names by sales, generating approximately **$35,171 in revenue** but a **$410 net loss**.

Across Customer IDs:

| Customer metric | Result |
|---|---:|
| Customers with negative cumulative profit | 297 |
| Share of all Customer IDs | 18.68% |
| Sales from these customers | $1,213,389 |
| Net profit from these customers | -$157,135 |
| Customers with at least two analytical orders | 1,580 |

### Interpretation

Revenue-only rankings can prioritize relationships that do not generate profit. Customer review should combine sales scale with profitability rather than automatically rewarding the largest purchasers with additional discounts.

The full-period count of customers with multiple purchases is high, but the observation window spans four years. It does not demonstrate annual retention, satisfaction, or loyalty.

The dataset also lacks customer acquisition costs, so these figures are not customer lifetime value estimates.

### Recommended action

Use revenue and profit jointly to identify customers for investigation:

| Observed pattern | Proposed follow-up |
|---|---|
| High sales and high profit | Review retention needs and relevant service offers |
| High sales and low or negative profit | Diagnose discount and product mix before giving additional incentives |
| Lower sales and positive profit | Investigate relevant cross-sell opportunities |
| Lower sales and negative profit | Review transaction economics and the cost of proposed interventions |

Define “high” and “low” using documented thresholds or percentiles before implementing these groups. Cross-selling remains a proposal; the current analysis has not established product affinity or campaign response.

For a deeper retention study, build customer cohorts using first observed purchase and later purchasing periods. Treat first observed purchase as a dataset event, not necessarily the customer's true acquisition date.

**Suggested visual:** Customer sales-versus-profit scatter plot with a zero-profit reference line and a detail table for selected customers.

## 8. Shipping economics and measurement boundaries

### Evidence

| Ship mode | Average shipping cost per source line | Shipping cost / Sales |
|---|---:|---:|
| Same Day | $42.94 | 17.38% |
| First Class | $41.05 | 16.83% |
| Second Class | $30.47 | 12.24% |
| Standard Class | $19.97 | 8.11% |

These averages are per recorded line, not per order or shipment. Standard Class accounts for approximately **60.0% of source lines**.

### Interpretation

Faster shipping modes have higher observed costs relative to recorded sales. The cost ratio adds context that a dollar average alone cannot provide.

However, differences in product characteristics, order size, geography, and customer requirements may explain part of the gap. The records do not establish what would happen if the same purchase were moved to a different service.

### Recommended action

Compare shipping cost ratios within similar product and geographic groups. Investigate expensive combinations before recommending changes to service offerings or shipping policies.

### Measurement boundaries

- `Ship Date - Order Date` measures order-to-ship elapsed days. It does not measure arrival at the customer's address.
- An average calculated across rows gives greater weight to orders with more lines. An order-based average requires grouping by the analytical order key first.
- No promised arrival date or actual receipt date is supplied, so on-time delivery cannot be calculated.
- Do not subtract Shipping Cost again from Profit without confirming whether the source Profit field already includes that cost.
- Shipping-mode popularity alone does not establish customer preferences or willingness to pay.

**Suggested visual:** Shipping cost ratio by mode and region, alongside an order-based order-to-ship metric with a precise label.

## 9. Recommended action priorities

These are analytical priorities, not an approved implementation plan or quantified business case.

| Priority | Proposed action | Evidence to review | Monitoring metrics | Additional information needed |
|---|---|---|---|---|
| 1 | Investigate discounts above 40% | 13.57% of lines concentrate about 68.2% of gross losses | Sales, net profit, gross losses, loss-making line rate | Pricing rules, cost definitions, demand response |
| 2 | Diagnose Tables pricing | Lower-discount Tables sales remain profitable in aggregate | Margin and sales by discount band and market | Validated product identity and relevant costs |
| 3 | Review Turkey and Nigeria pricing patterns | Combined net loss of $179,198 | Country sales, margin, discount distribution | Country-level pricing rationale |
| 4 | Review peak-quarter category performance | Q4 Furniture and Office Supplies margins deteriorate | Quarterly sales growth and margin | Promotion identifiers and campaign costs |
| 5 | Add profitability to customer reviews | 297 Customer IDs have negative cumulative profit | Customer sales, profit, purchase frequency | Acquisition and service costs |
| 6 | Investigate shipping cost intensity | Faster modes have higher cost-to-sales ratios | Shipping cost ratio within comparable groups | Service commitments, receipt dates, shipment identifiers |

Evaluate any policy trial using both demand and profit outcomes. A lower discount is not successful if the resulting loss of economically valuable sales outweighs the improvement in margin.

Do not add losses from different rows of this table: a single transaction can belong to a high-discount band, Tables, a loss-making market, and a loss-making customer at the same time.

## 10. Dashboard changes that support the analysis

The existing five-page report can support this story without adding many new pages.

| Report page | Analytical role | Proposed change |
|---|---|---|
| Executive Overview | Establish growth quality | Show revenue and profit growth together, plus quarterly margin |
| Sales Performance | Explain revenue composition | Compare sales contribution with profit contribution and margin |
| Profit Analysis | Locate concentrated losses | Add discount-band and Tables diagnostic matrices |
| Customer Analysis | Separate revenue from customer economics | Use filtered active-customer counts and a sales/profit scatter plot |
| Operations | Assess cost intensity with precise definitions | Add shipping cost ratio and label order-to-ship time accurately |

Before exporting final screenshots:

1. Separate order-line counts from analytical order counts.
2. Calculate loss-making orders from summed order profit, not negative lines.
3. Count active customers from the filtered fact table.
4. Base repeat purchasing on distinct analytical orders, with a stated observation window.
5. Validate product mappings before publishing product-name rankings.
6. Confirm the definition of Sales before presenting a monetary discount amount. If Sales is post-discount revenue, `Sales × Discount` does not reconstruct the discount from the undiscounted price.
7. Reconcile whole-period totals and selected-year totals after refreshing Power BI.

## 11. Limitations and reproducibility

### Interpretation limits

- This is an academic sample-data case study, not evidence of a completed consulting engagement or realized business impact.
- The original download URL, data-generation details, currency convention, and redistribution terms remain to be confirmed. No unverified source or license is asserted here.
- Profit definitions are not sufficiently documented to classify the field as gross, operating, or net accounting profit. “Net profit” in this document means the sum of positive and negative values in the supplied Profit field.
- Observational patterns do not establish causality. Product, country, and discount effects overlap.
- There is no promotion identifier, acquisition cost, true acquisition date, receipt date, promised delivery date, inventory record, or intervention outcome in the supplied CSV.
- Historical comparisons and hypothetical margin scenarios must not be presented as achieved improvements.
- Raw CSV category totals should be reconciled with the Power BI dimension mappings before final publication.

### Reproduction rules

1. Read the source CSV as Windows-1252 and parse dates as day-month-year.
2. Preserve the source line grain. A repeated Order ID is not by itself evidence of a duplicate record.
3. Aggregate sales and profit using the source numeric fields.
4. Calculate margins from aggregate sums, rather than averaging line-level percentages.
5. Assign the discount bands using the documented non-overlapping boundaries.
6. For order-level metrics, group by Order ID, Customer ID, and Order Date before counting orders or testing total order profit.
7. For customer profitability, sum Profit by Customer ID across the stated observation period.
8. Keep the complete dataset scope for the headline results; disclose any filters used for subsequent comparisons.
9. Round only for presentation. Small rounding differences may occur when Power Query uses fixed-decimal currency types.

Source-file SHA-256:

```text
f4653031058bce3c6c510e0d113144133b36f83fa9bf03c03d66cf6c0567b89c
```

The hash identifies the exact CSV used for this validation. The findings can be recalculated in Power Query and DAX; SQL is not required.
