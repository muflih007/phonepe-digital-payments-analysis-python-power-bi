# Business Analysis — PhonePe Digital Payments

## Business problem

How can historical transaction, user, device and demographic data be used to understand regional payment behaviour, identify areas for further investigation and support decisions about customer engagement and payment-category development?

## Scope

- Historical coverage: 2018 Q1 to 2021 Q2.
- Geography: 36 Indian states and Union Territories, with district-level transaction and demographic analysis.
- Analytical dimensions: quarter, state, district, payment category, device brand and selected demographic indicators.
- Tools: Python (Pandas, NumPy and visualisation libraries) and Power BI.
- Analysis type: descriptive and diagnostic. The project does not establish causation or forecast future activity.

## Core business questions

1. How did transaction activity change across the 14 quarters?
2. Which states and districts account for the largest observed transaction volumes?
3. How do payment categories differ in transaction frequency, value and average ticket size?
4. Which device brands account for the largest registered-user groups in the latest quarter?
5. How does district transaction activity relate to population and population density?

## Findings, interpretation and recommendations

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


## Decision-use caveats

- Historical observations end in 2021 Q2 and should not be presented as current PhonePe performance.
- Transaction volume, transaction amount, registered users and app opens measure different things and should not be used interchangeably.
- District population ratios are exploratory proxies. Values above 100% require validation and must not be described as verified market penetration.
- Correlation between population characteristics and transaction activity does not establish causation.
- Geographic joins and source-data consistency should be validated before using district-level ratios to allocate budgets.
- The findings describe the supplied aggregated dataset, not the entire Indian digital-payments market.
