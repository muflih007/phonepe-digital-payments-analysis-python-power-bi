# PhonePe Digital Payments Analysis | Python & Power BI

A business-focused analysis of aggregated PhonePe digital-payment activity across Indian states and districts, covering **2018 Q1 to 2021 Q2**. The project combines transaction, payment-category, device, user and demographic data to understand payment growth, regional concentration, payment behaviour and digital-payment engagement.

> **Project scope:** This is an independent portfolio analysis of historical, aggregated PhonePe Pulse data. It is not an official PhonePe publication and does not represent current PhonePe performance.

---

## 1. Project overview

Digital-payment businesses need to understand how transaction activity changes over time, which regions contribute the most usage, what payment categories drive transaction frequency and value, and how device and demographic patterns differ across markets.

This project uses **Python** to load, explore, compare and analyse multiple datasets, and **Power BI** to communicate the findings through an interactive, three-page dashboard.

The analysis is designed to help business stakeholders:
- Monitor the scale and direction of digital-payment activity.
- Compare regional transaction performance.
- Understand the difference between payment frequency and payment value.
- Examine the device ecosystem represented in registered-user data.
- Explore how district demographics relate to transaction activity.
- Identify areas where additional market research or operational action may be useful.

The work is descriptive and diagnostic. It identifies observed patterns and possible business opportunities; it does not prove causation or build a predictive model.

## 2. Business problem

**How can PhonePe use historical transaction, user, device and demographic data to understand regional payment behaviour, identify potential growth opportunities and make better decisions about customer engagement and payment-category development?**

To address this, the project investigates five connected business questions:

1. How has digital-payment activity evolved across quarters?
2. Which states and districts contribute the largest share of observed transaction activity?
3. How do payment categories differ in transaction frequency, transaction value and average ticket size?
4. What does the latest-quarter device-brand distribution reveal about the registered-user ecosystem?
5. How are district transaction volumes associated with population and population density?

## 3. Business objectives

- Measure transaction volume and transaction value across states, districts and quarters.
- Identify high-activity markets and compare their contribution to overall activity.
- Compare payment categories by transaction share, amount share and weighted average transaction value.
- Examine latest-quarter registered users by device brand.
- Connect district transaction activity with demographic indicators.
- Present the analysis through clear, interactive Power BI pages.
- Convert the analytical results into practical business insights and recommendations.

## 4. Dataset overview

The analysis uses five aggregated datasets.

| Dataset | Analytical grain | Rows | Main information |
|---|---|---:|---|
| State transactions and users | State × year × quarter | 504 | Transactions, amount, ATV, registered users and app opens |
| State transaction split | State × year × quarter × transaction type | 2,514 | Transaction count, amount and ATV by payment category |
| State device data | State × year × quarter × device brand | 5,544 | Registered users and device-brand percentage |
| District transactions and users | District × year × quarter | 10,248 | District transactions, amount, ATV, registered users and app opens |
| District demographics | State × district | 742 | Population, area, density, headquarters, district code and alternate name |

**Coverage:** 36 states/UTs, 14 quarters from 2018 Q1 to 2021 Q2, and 732 unique state–district pairs in the transaction data.

### Important metric definitions

| Metric | Meaning |
|---|---|
| Transactions | Number of recorded payment transactions in the selected period. |
| Transaction amount | Total INR value represented in the relevant dataset and filter context. |
| Average Transaction Value (ATV) | Transaction amount divided by transaction count. Weighted ATV should be calculated from total amount ÷ total transactions. |
| Registered users | Users registered in the reported period; this is not the same as monthly active users. |
| App opens | Recorded app-open events in the selected period. |
| App opens per user | App opens divided by the relevant registered-user count. |
| Transactions per capita | Cumulative district transactions divided by district population; the result covers the full analysis period. |
| User-to-population ratio | Registered users divided by population. This is a directional proxy, not verified resident penetration. |

## 5. Analysis workflow

The Python notebook follows six analytical tasks.

### 5.1 Data loading and understanding
- Loaded the five analytical datasets using Pandas.
- Reviewed sample records, column names, data types and descriptive statistics.
- Checked missing-value counts and percentages.
- Reviewed state, district, quarter and category coverage.

### 5.2 Exploratory data analysis
- Summarised transactions and transaction amounts by state and quarter.
- Compared transaction activity across states and districts.
- Examined payment-category distribution.
- Identified leading device brands in the latest quarter.
- Explored registered-user and app-open trends.
- Compared district transaction activity with demographic characteristics.

### 5.3 Data-quality assessment
- Compared transaction totals across state, district and category datasets.
- Checked missing values and district-code availability.
- Reviewed zero-transaction observations and undefined ATV cases.
- Matched district records with demographic data using state and district names.
- Recalculated population density from population and area to examine consistency.

### 5.4 Data integration and advanced analysis
- Joined district transaction records with demographic records using state and district fields.
- Compared transaction volume with population and population density.
- Calculated user and transaction ratios for exploratory comparison.
- Compared device-brand registered-user counts across states and quarters.
- Calculated correlation coefficients as descriptive measures of association.

### 5.5 Data visualization
- Created charts to explore transaction trends, category distribution, device usage and district demographics.
- Developed a three-page Power BI report to present the main business questions and findings.

### 5.6 Business interpretation
- Combined related results to identify market concentration and category-level differences.
- Distinguished observed findings from possible explanations.
- Developed recommendations that can be tested and monitored by business teams.

---

# 6. Final business insights, trends and patterns

This section brings together the main findings and explains what they mean for a digital-payment business.

## Insight 1 — Digital-payment activity expanded substantially over the analysis period

**Evidence**
- Total recorded transaction volume: approximately **20.53 billion**.
- Quarterly transaction volume increased from approximately **134.4 million in 2018 Q1** to **3.94 billion in 2021 Q2**.
- This represents approximately **29.3 times** the 2018 Q1 volume.
- The series records a decline of approximately **10.7% in 2020 Q2**, followed by increases of approximately **40.3% in 2020 Q3** and **41.1% in 2020 Q4**.

**Interpretation**

The dataset shows strong expansion in recorded digital-payment activity across the 14 quarters. The fall and subsequent recovery during 2020 show that transaction growth did not follow a perfectly smooth path.

**Business implication**

A digital-payment platform needs to monitor both long-term expansion and short-term changes. Cumulative transaction totals show scale, while quarter-on-quarter movement helps identify changes that may require investigation.

**Recommendation**

Use quarterly transaction growth as a regular performance-monitoring measure. When a quarter shows a sharp increase or decline, investigate state-level contribution, payment-category movement and app engagement before deciding on a business response.

**Decision supported:** Performance monitoring, capacity planning and prioritisation of markets requiring further investigation.

## Insight 2 — Transaction activity is concentrated in a small group of states

**Evidence**

| State | Cumulative transactions |
|---|---:|
| Karnataka | 2.98bn |
| Maharashtra | 2.83bn |
| Telangana | 2.35bn |

The top three states contribute approximately **39.8%** of cumulative transaction volume. The top five contribute approximately **55.2%**.

**Interpretation**

A relatively small group of states accounts for a substantial share of recorded transaction activity. These markets are important contributors to the historical transaction base.

**Business implication**

High-volume markets are important for service reliability, customer experience and merchant engagement. However, high transaction volume alone does not prove that a market has the highest growth rate or the greatest untapped opportunity.

**Recommendation**

Protect service quality and payment reliability in high-volume states. Separately compare growth rates, merchant acceptance, user engagement and local market conditions before allocating expansion resources to lower-volume states.

**Decision supported:** Regional prioritisation, operational focus and market-level performance reviews.

## Insight 3 — Bengaluru Urban, Pune and Hyderabad are leading district transaction hubs

**Evidence**

| District | Cumulative transactions |
|---|---:|
| Bengaluru Urban | 2.00bn |
| Pune | 1.09bn |
| Hyderabad | 0.97bn |

Together, these three districts contribute approximately **19.8%** of cumulative district transaction volume.

**Interpretation**

The district-level view shows that transaction activity is concentrated not only by state but also within particular urban markets. District analysis therefore adds detail that state-level totals cannot provide.

**Business implication**

District-level concentration can help business teams identify locations where payment acceptance, merchant services and customer support are especially important.

**Recommendation**

Use leading districts as priority locations for monitoring payment reliability and merchant engagement. For other districts, investigate whether lower volume reflects smaller population, lower adoption, fewer acceptance points or other factors before treating it as an opportunity.

**Decision supported:** District-level market prioritisation and allocation of local business resources.

## Insight 4 — Peer-to-peer payments contribute a much larger share of transaction value than transaction count

**Evidence**

| Payment category | Share of transactions | Share of INR amount | Weighted ATV |
|---|---:|---:|---:|
| Peer-to-peer payments | 44.6% | 84.2% | ₹3,337.91 |
| Merchant payments | 33.9% | 10.6% | ₹555.30 |
| Recharge & bill payments | 20.7% | 4.9% | ₹415.66 |

**Interpretation**

Peer-to-peer payments account for less than half of transaction frequency but more than four-fifths of the transaction value. Their weighted average ticket value is also substantially higher than the other major categories.

Merchant payments, in comparison, contribute a large share of transaction frequency but a smaller share of total value.

**Business implication**

Transaction frequency and transaction value describe different aspects of payment behaviour. A category can be important for frequent engagement even if its average transaction value is comparatively low.

**Recommendation**

Protect the reliability and trust of peer-to-peer payment journeys. At the same time, investigate ways to increase repeat merchant-payment usage through merchant acceptance, customer convenience and targeted engagement experiments.

Measure success using merchant transaction frequency, repeat usage and transaction value rather than relying on a single metric.

**Decision supported:** Payment-category strategy, merchant engagement and product prioritisation.

## Insight 5 — The device ecosystem is concentrated among a few brands

**Evidence — latest quarter, 2021 Q2**

| Device brand | Registered users |
|---|---:|
| Xiaomi | 75.95m |
| Samsung | 59.14m |
| Vivo | 58.65m |
| Oppo | 37.95m |
| Realme | 20.77m |
| Apple | 7.70m |

Xiaomi, Samsung and Vivo together account for approximately **63.5%** of registered users represented in the device-brand dataset.

**Interpretation**

The device-brand distribution is concentrated among a small number of brands. This describes the device mix represented in the PhonePe dataset, not the overall smartphone market share in India.

**Business implication**

Device compatibility and performance across the most represented brands can affect a large portion of the user base represented in the data.

**Recommendation**

Prioritise app compatibility, performance testing and issue monitoring across the leading device brands. Consider device-specific onboarding or partnership experiments only where conversion and engagement data can measure the outcome.

**Decision supported:** Device compatibility planning, quality assurance and targeted user-experience improvements.

## Insight 6 — District population and population density are positively associated with transaction activity

**Evidence**

The district-level demographic analysis reports the following Pearson correlations using one cumulative transaction observation per matched district:

| Comparison | Pearson correlation |
|---|---:|
| Population vs. cumulative transactions | 0.492 |
| Population density vs. cumulative transactions | 0.419 |

The analysis uses **619 matched districts with positive population and area**.

**Interpretation**

Both relationships are moderately positive in this dataset. Districts with larger populations and higher population density tend to record more transactions. However, these relationships do not show that population or density causes higher digital-payment usage.

**Business implication**

Demographic indicators can help provide context when comparing regional transaction activity. They should not be used alone to label a district as underpenetrated or high-potential.

**Recommendation**

Combine demographic indicators with transaction growth, registered-user trends, merchant acceptance and local market information when screening districts for further investigation.

**Decision supported:** Regional market screening and prioritisation of additional research.

## Insight 7 — District activity and user-to-population measures need to be interpreted together

**Evidence**

The district dashboard combines:
- Total district transactions.
- Transaction amount.
- Registered-users-to-population proxy.
- Transactions per capita.
- Population density and transaction activity.

The displayed overall user-to-population proxy is approximately **24.66%**, while the New Delhi point is substantially above 100%.

**Interpretation**

A registered-users-to-population ratio above 100% is a signal that the numerator and denominator should not be interpreted as a direct count of unique resident users. Geographic boundaries, population reference periods and account behaviour can affect this comparison.

**Business implication**

A high ratio should not automatically be interpreted as complete market penetration, and a low ratio should not automatically be treated as an untapped market.

**Recommendation**

Use the ratio as an exploratory indicator only. Before using it for investment or market-entry decisions, validate geographic boundaries, population reference dates and the definition of registered users.

**Decision supported:** More careful interpretation of regional adoption indicators.

## Insight 8 — App engagement increased alongside transaction expansion

**Evidence**

The Executive Overview dashboard presents quarterly app opens and app opens per user. The visual shows a strong increase in app activity across the later quarters of the analysis period, with the latest-quarter cards/labels displaying approximately **7.5bn app opens** and **34.43 app opens per user**.

**Interpretation**

The dashboard indicates that app engagement activity increased during the period in which transaction volume expanded. App opens provide an engagement signal, but an app open does not necessarily mean that a payment was completed.

**Business implication**

Engagement and transaction completion should be monitored together. High app-open activity is useful context, but it should not be treated as a direct measure of successful payments or customer retention.

**Recommendation**

Track app opens alongside completed transactions, transaction conversion, repeat usage and payment success rates. Investigate periods where app activity and transaction activity move differently.

**Decision supported:** Engagement monitoring and evaluation of customer-journey improvements.

## Insight 9 — Market activity is best understood through a combination of volume, value and geography

**Combined evidence**

- State and district analysis identifies where transaction activity is concentrated.
- Category analysis shows that P2P contributes a higher share of transaction value, while merchant payments contribute a sizeable share of transaction frequency.
- Device analysis shows concentration among leading device brands.
- Demographic analysis indicates positive associations between district population characteristics and transaction volume.

**Interpretation**

No single KPI fully explains the digital-payment ecosystem. Transaction volume describes frequency, transaction amount describes monetary scale, category mix describes payment use cases, and demographic comparisons add regional context.

**Business implication**

A market can have high transaction frequency without contributing the highest transaction value. Similarly, a high-volume district is not automatically the best growth opportunity.

**Recommendation**

Use a balanced market scorecard that includes transaction growth, transaction value, category mix, registered-user trends, device representation and demographic context. Use the scorecard to identify where deeper investigation is needed, not as an automatic investment decision.

**Decision supported:** Integrated regional strategy and evidence-based business reviews.

---

# 7. Consolidated business recommendations

| Business area | Recommendation | What management should monitor |
|---|---|---|
| Transaction growth | Monitor quarterly movement and investigate sharp changes. | Transactions, QoQ growth and transaction amount |
| High-volume states | Protect reliability and customer experience in major markets. | State transaction volume, payment success and service issues |
| District prioritisation | Use district-level performance to focus local investigation. | District volume, growth and merchant acceptance |
| P2P payments | Protect trust, reliability and ease of use for high-value transfers. | P2P transaction value, ATV and success rate |
| Merchant payments | Test initiatives that encourage repeat merchant usage. | Merchant transaction frequency, repeat usage and value |
| Device ecosystem | Prioritise compatibility testing for leading device brands. | App stability, crashes, conversion and engagement by device |
| Demographic targeting | Combine demographic indicators with actual payment activity. | Population, density, transaction growth and validated adoption measures |
| Customer engagement | Review app opens together with completed transactions. | App opens, conversion, repeat transactions and retention |

## 8. Power BI dashboard — page-by-page explanation

The Power BI report contains three interactive analytical pages. Each page addresses a different part of the business problem.

### Page 1 — Executive Overview

![PhonePe Executive Overview](PowerBI/Dashboard_Screenshots/01_Executive_Overview.webp)

**Business questions answered**
- What is the overall transaction scale?
- How has transaction activity and value changed quarter by quarter?
- Which states contribute the highest transaction volume?
- How has app engagement changed over time?

**What the visuals mean**
- **KPI cards:** Summarise total transactions, transaction amount, overall ATV and latest-quarter registered users.
- **Quarterly transaction volume and INR value:** Compares transaction frequency and transaction value over time.
- **Top states by total transactions:** Ranks states by cumulative transaction activity.
- **Quarterly app opens and engagement frequency:** Shows app-open activity and app opens per user over the period.

**Business insight**

The page highlights the expansion of digital-payment activity and the concentration of transactions in leading states. It also places app engagement alongside transaction trends.

**Business recommendation**

Use this page for regular performance reviews. Investigate major quarter-to-quarter movements and compare state contributions before deciding where to focus operational or growth initiatives.

**Management decision supported:** Overall performance monitoring and state-level prioritisation.

### Page 2 — Payment Categories & Device Ecosystem

![PhonePe Categories and Devices](PowerBI/Dashboard_Screenshots/02_Categories_and_Devices.webp)

**Business questions answered**
- Which payment categories contribute the most transactions?
- Which categories contribute the most transaction value?
- Which device brands represent the largest registered-user groups?

**What the visuals mean**
- **Category KPI cards:** Summarise category ATV, transaction amount and transaction count.
- **Transactions by payment category:** Compares the number of transactions across P2P, merchant, recharge and bill payments, and other categories.
- **Volume share by transaction type:** Shows each category's percentage contribution to transaction volume.
- **Registered users by device brand:** Ranks device brands by latest-quarter registered-user counts.

**Business insight**

P2P payments contribute a disproportionately large share of transaction value, while merchant payments account for a substantial share of transaction frequency. The device chart also shows that registered users are concentrated among a few leading brands.

**Business recommendation**

Protect the P2P experience while exploring ways to increase repeat merchant payments. Use the device distribution to guide compatibility testing and customer-experience monitoring.

**Management decision supported:** Payment-category strategy and device-focused product-quality priorities.

### Page 3 — District Performance & Demographics

![PhonePe District Performance and Demographics](PowerBI/Dashboard_Screenshots/03_District_and_Demographics.webp)

**Business questions answered**
- Which districts have the highest transaction activity?
- How does transaction activity vary across districts?
- How do population density and the user-to-population proxy compare?
- How do state and district transaction counts reconcile?

**What the visuals mean**
- **District KPI cards:** Summarise district transactions, transaction amount, user-to-population proxy and transactions per capita.
- **Top districts by total transactions:** Identifies the largest observed district transaction hubs.
- **Population density vs. user penetration:** Compares density and the registered-users-to-population proxy; bubble size represents transaction volume.
- **State vs. district consistency table:** Provides a state-level view of transaction reconciliation and registered-user comparisons.

**Business insight**

District-level analysis identifies important urban transaction hubs and provides demographic context for regional comparisons. The demographic scatter plot is exploratory: a ratio above 100% should not be interpreted as verified resident penetration.

**Business recommendation**

Use district rankings to identify markets for further investigation. Combine transaction performance with validated population, geographic and merchant-acceptance information before making regional investment decisions.

**Management decision supported:** District-level market screening and regional research prioritisation.

## 9. Power BI data model

![PhonePe Power BI Data Model](PowerBI/Dashboard_Screenshots/04_PowerBI_Data_Model.webp)

The model uses shared dimensions for:
- `Dim_State`
- `Dim_District`
- `Dim_Calendar`

These dimensions connect to the state transaction, district transaction, transaction split, device and demographic tables. The model is designed to support consistent filtering by geography and time across the report pages.

## 10. KPIs and business meaning

| KPI | Business meaning | How it can be used |
|---|---|---|
| Total Transactions | Recorded payment frequency | Monitor platform activity |
| Total Amount (INR) | Monetary value represented in the selected data | Understand transaction-value scale |
| Overall ATV | Average value per transaction, calculated as amount ÷ transactions | Compare average transaction size |
| Registered Users (Latest Quarter) | Latest reported registered-user count | Monitor registered-user scale |
| App Opens | Recorded app-open activity | Understand engagement activity |
| App Opens per User | App-open frequency relative to registered users | Compare engagement intensity |
| Category Transaction Share | Category transactions ÷ total category transactions | Understand payment mix |
| Category ATV | Category amount ÷ category transactions | Compare average transaction size by use case |
| District Transactions | Cumulative transaction activity by district | Identify high-volume locations |
| Transactions per Capita | Cumulative district transactions ÷ population | Compare activity relative to population |
| User-to-Population Proxy | Registered users ÷ population | Explore regional differences; not verified penetration |
| Device Brand Users | Latest-quarter registered users by device brand | Guide compatibility and user-experience priorities |

**Important:** Transaction amount is not PhonePe revenue or profit. Higher transaction value does not automatically imply higher profitability.

## 11. Tools and technologies

- **Python:** Analysis and data preparation.
- **Pandas:** Data loading, inspection, grouping and merging.
- **NumPy:** Numerical operations.
- **Matplotlib and Seaborn:** Exploratory visualisation.
- **Jupyter Notebook:** Analytical workflow and documentation.
- **Microsoft Excel:** Dataset inspection and supporting analysis.
- **Power BI:** Interactive dashboard development.
- **DAX:** KPI and measure calculations.

## 12. Repository structure

```text
phonepe-digital-payments-analysis-python-power-bi/
├── README.md
├── requirements.txt
├── Dataset/
│   └── PhonePe_Pulse_Analysis_Data.xlsx
├── Analytical_Outputs/
├── Python/
│   └── PhonePe_Digital_Payments_Analysis.ipynb
├── PowerBI/
│   └── PhonePe_Digital_Payments_Dashboard.pbix
├── PowerBI/Dashboard_Screenshots/
│   ├── 01_Executive_Overview.webp
│   ├── 02_Categories_and_Devices.webp
│   ├── 03_District_and_Demographics.webp
│   └── 04_PowerBI_Data_Model.webp
├── Presentation/
│   └── PhonePe_Digital_Payments_Executive_Review.pptx
└── Documentation/
    └── DAX_Measures_and_KPIs.docx
```

## 13. How to access the project

1. Open the workbook in `Dataset/` to inspect the five analytical datasets.
2. Open the Jupyter notebook in `Python/` to follow the analysis.
3. Open the PBIX file in Power BI Desktop to explore the three dashboard pages.
4. Review `Documentation/` for the DAX measures and KPI definitions.
5. Open the executive presentation in `Presentation/` for the stakeholder summary.

Install the Python dependencies with:

```bash
pip install -r requirements.txt
```

## 14. Limitations and future improvements

- The analysis period ends in 2021 Q2; the findings should not be interpreted as current PhonePe performance.
- The datasets are aggregated and do not provide individual customer journeys or verified unique-user activity.
- Registered users are not the same as active users.
- The user-to-population ratio is an exploratory proxy and may exceed 100% because of geographic, timing and denominator differences.
- Correlation results describe associations and do not establish causality.
- District matching and demographic consistency can be improved with a validated geographic crosswalk and documented population reference dates.
- Future analysis could add payment success rates, merchant acceptance, customer retention, repeat usage, fraud/risk indicators and more recent data.
- No forecasting or predictive machine-learning model was developed in this project.

## 15. Presentation

The executive presentation is available at:

`Presentation/PhonePe_Digital_Payments_Executive_Review.pptx`

It communicates the business problem, datasets, analysis workflow, transaction trends, category economics, device ecosystem, demographic relationships and business recommendations.

## 16. Author

**Mohammed Muflih PM**  
Data Analytics Portfolio Project

---

*This project demonstrates a complete analytical journey: understanding a business problem, exploring and integrating data, analysing payment behaviour with Python, communicating findings through Power BI, and translating evidence into business recommendations.*


## 9. Repository structure

- `Datasets/Original_Datasets/` — uploaded source workbook.
- `Datasets/Cleaned_Datasets/` — analysis-ready workbook used by the notebook.
- `Python/Notebooks/` — end-to-end Python analysis notebook.
- `Analytical_Outputs/Exported_Analysis_CSVs/` — CSV exports of the five analysis tables.
- `PowerBI/` — Power BI report, DAX reference and dashboard/model screenshots.
- `Presentation/` — executive review presentation.
- `Documentation/` — data dictionary, business analysis and original DAX reference document.

For field definitions, see [`Documentation/Data_Dictionary.md`](Documentation/Data_Dictionary.md). For the consolidated business interpretation, see [`Documentation/Business_Analysis.md`](Documentation/Business_Analysis.md).
