# Power BI — DAX Measures & KPI Documentation

This document describes the DAX measures used in the PhonePe Digital Payments Analysis dashboard. Measures are grouped by the business area they support.

The formulas below are transcribed from the project's DAX documentation. They are intended to be created as **measures** in Power BI unless otherwise stated.

---

## 1. State Transactions & User Engagement

These measures summarise transaction activity, transaction value and app engagement at state level.

### 1.1 Total Transactions

**Business meaning:** Total number of transactions in the current filter context.

```dax
Total Transactions =
SUM('State_txn'[Transactions])
```

**Used for:** Overall transaction volume and quarterly/state comparisons.

### 1.2 Total Amount (INR)

**Business meaning:** Total transaction amount in Indian Rupees in the current filter context.

```dax
Total Amount (INR) =
SUM('State_txn'[Amount (INR)])
```

**Used for:** Monitoring the monetary value represented by the state transaction dataset.

### 1.3 Overall ATV (INR)

**Business meaning:** Average transaction value, calculated as total amount divided by total transactions.

```dax
Overall ATV (INR) =
DIVIDE([Total Amount (INR)], [Total Transactions], 0)
```

**Used for:** Understanding the average value of a transaction.

**Interpretation note:** This is a weighted overall ATV because it divides the aggregated amount by the aggregated transaction count. It is not the simple average of state-level ATV values.

### 1.4 Total App Opens

**Business meaning:** Total recorded app-open events in the current filter context.

```dax
Total App Opens =
SUM('State_txn'[App Opens])
```

**Used for:** Monitoring app engagement activity.

### 1.5 Latest Registered Users

**Business meaning:** Registered users for the latest year and quarter available in the current filter context.

```dax
Latest Registered Users =
VAR MaxYear =
    MAX('State_txn'[Year])
VAR MaxQtr =
    CALCULATE(
        MAX('State_txn'[Quarter]),
        'State_txn'[Year] = MaxYear
    )
RETURN
    CALCULATE(
        SUM('State_txn'[Registered Users]),
        'State_txn'[Year] = MaxYear,
        'State_txn'[Quarter] = MaxQtr
    )
```

**Used for:** Displaying the latest reported registered-user count rather than summing registered users across all quarters.

**Interpretation note:** This measure assumes the quarter labels sort correctly (for example, `Q1` through `Q4`) and that the year/quarter columns represent the intended reporting period.

### 1.6 App Opens per User

**Business meaning:** Average number of app opens per latest reported registered user.

```dax
App Opens per User =
DIVIDE([Total App Opens], [Latest Registered Users], 0)
```

**Used for:** A high-level view of app-open frequency relative to the latest registered-user count.

**Interpretation note:** App opens are engagement events, not completed transactions or proof of active-user retention.

### 1.7 Avg Amount per User

**Business meaning:** Transaction amount divided by the latest reported registered-user count.

```dax
Avg Amount per User =
DIVIDE([Total Amount (INR)], [Latest Registered Users], 0)
```

**Used for:** Exploring transaction value relative to the latest registered-user base.

**Interpretation note:** This is not revenue per user. It is a transaction-value ratio and should not be described as PhonePe revenue, customer lifetime value or profit.

### 1.8 QoQ Transaction Growth %

**Business meaning:** Percentage change in transaction volume compared with the previous quarter.

```dax
QoQ Transaction Growth % =
VAR CurrentTxns =
    [Total Transactions]
VAR PrevSort =
    MAX(Dim_Calendar[Sort_Key]) - 1
VAR PrevQuarterSort =
    IF(
        MOD(MAX(Dim_Calendar[Sort_Key]), 10) = 1,
        MAX(Dim_Calendar[Sort_Key]) - 7,
        PrevSort
    )
VAR PrevTxns =
    CALCULATE(
        [Total Transactions],
        REMOVEFILTERS(Dim_Calendar),
        Dim_Calendar[Sort_Key] = PrevQuarterSort
    )
RETURN
    DIVIDE(CurrentTxns - PrevTxns, PrevTxns, BLANK())
```

**Used for:** Tracking quarter-on-quarter changes in transaction volume.

**Interpretation note:** The calculation relies on the `Dim_Calendar[Sort_Key]` numbering convention. The previous-quarter key logic should be checked against the actual calendar table, especially at year boundaries. The measure returns blank when the previous-quarter transaction count is zero or unavailable.

---

## 2. Transaction Type Breakdown

These measures compare payment categories such as peer-to-peer payments, merchant payments, recharge and bill payments, and other available types.

### 2.1 Split Transactions

**Business meaning:** Total transactions recorded in the transaction-split dataset.

```dax
Split Transactions =
SUM('State_txnsplit'[Transactions])
```

### 2.2 Split Amount (INR)

**Business meaning:** Total transaction amount recorded in the transaction-split dataset.

```dax
Split Amount (INR) =
SUM('State_txnsplit'[Amount (INR)])
```

### 2.3 Split ATV (INR)

**Business meaning:** Average transaction value for the selected payment category.

```dax
Split ATV (INR) =
DIVIDE([Split Amount (INR)], [Split Transactions], 0)
```

**Used for:** Comparing average transaction size across payment categories.

### 2.4 Split Transaction Share %

**Business meaning:** Selected transaction category's share of transaction volume across the categories retained by the current selection.

```dax
Split Transaction Share % =
DIVIDE(
    [Split Transactions],
    CALCULATE(
        [Split Transactions],
        ALLSELECTED('State_txnsplit'[Transaction Type])
    ),
    0
)
```

**Used for:** Showing the percentage contribution of each category to total transaction frequency.

### 2.5 Split Amount Share %

**Business meaning:** Selected transaction category's share of transaction amount across the categories retained by the current selection.

```dax
Split Amount Share % =
DIVIDE(
    [Split Amount (INR)],
    CALCULATE(
        [Split Amount (INR)],
        ALLSELECTED('State_txnsplit'[Transaction Type])
    ),
    0
)
```

**Used for:** Comparing the contribution of each category to total transaction value.

**Interpretation note:** Transaction share and amount share answer different questions. A category can account for a smaller share of transaction count but a larger share of transaction value.

---

## 3. District Performance & Demographics

These measures support district-level comparisons of transaction activity and demographic context.

### 3.1 District Transactions

**Business meaning:** Total district transactions in the current filter context.

```dax
District Transactions =
SUM('District_txn'[Transactions])
```

### 3.2 District Amount (INR)

**Business meaning:** Total transaction amount represented in the district transaction dataset.

```dax
District Amount (INR) =
SUM('District_txn'[Amount (INR)])
```

### 3.3 District ATV (INR)

**Business meaning:** Average transaction value at district level.

```dax
District ATV (INR) =
DIVIDE([District Amount (INR)], [District Transactions], 0)
```

### 3.4 Latest District Users

**Business meaning:** Registered users for the latest calendar sort key in the current filter context.

```dax
Latest District Users =
VAR MaxSort =
    MAX(Dim_Calendar[Sort_Key])
RETURN
    CALCULATE(
        SUM('District_txn'[Registered Users]),
        Dim_Calendar[Sort_Key] = MaxSort
    )
```

**Used for:** Latest-period district registered-user comparisons.

**Interpretation note:** The result depends on the calendar relationship and the current filter context. Validate that the sort key corresponds to the intended latest quarter for each selected district/state.

### 3.5 Total Population

**Business meaning:** Sum of population values in the current demographic filter context.

```dax
Total Population =
SUM('District_demo'[Population])
```

### 3.6 Total Area (sq km)

**Business meaning:** Sum of district area values in the current demographic filter context.

```dax
Total Area (sq km) =
SUM('District_demo'[Area (sq km)])
```

### 3.7 Avg Population Density

**Business meaning:** Population divided by total area for the current filter context.

```dax
Avg Population Density =
DIVIDE([Total Population], [Total Area (sq km)], 0)
```

**Interpretation note:** Despite the measure name, this is a ratio of aggregated population to aggregated area. It is not a simple arithmetic average of the source `Density` column. It can be interpreted as an area-weighted density when the underlying population and area records are correctly aligned and non-duplicated.

### 3.8 Transactions per Capita

**Business meaning:** Cumulative district transactions divided by the district population.

```dax
Transactions per Capita =
DIVIDE([District Transactions], [Total Population], 0)
```

**Used for:** Comparing transaction activity relative to population size.

**Interpretation note:** This uses cumulative transactions over the selected analysis period and a population denominator. It is not a count of unique people making payments.

### 3.9 User Penetration %

**Business meaning:** Latest district registered users divided by the population value in the current filter context.

```dax
User Penetration % =
DIVIDE([Latest District Users], [Total Population], 0)
```

**Used for:** An exploratory comparison between registered-user counts and population.

**Important interpretation note:** This is a registered-users-to-population proxy, not verified resident penetration. It can exceed 100% because of geographic boundary differences, population reference periods, user-account definitions or data-grain mismatches. Avoid describing it as a confirmed market-penetration rate without further validation.

---

## 4. Device Brand Ecosystem

These measures compare registered users by device brand for the latest available calendar period.

### 4.1 Device Brand Users

**Business meaning:** Registered users by device brand for the latest calendar sort key in the current filter context.

```dax
Device Brand Users =
VAR MaxSort =
    MAX(Dim_Calendar[Sort_Key])
RETURN
    CALCULATE(
        SUM('State_device'[Registered Users]),
        Dim_Calendar[Sort_Key] = MaxSort
    )
```

**Used for:** Ranking device brands using the latest available period.

### 4.2 Device Brand Share %

**Business meaning:** Selected device brand's share of registered users across the brands retained by the current selection.

```dax
Device Brand Share % =
DIVIDE(
    [Device Brand Users],
    CALCULATE(
        [Device Brand Users],
        ALLSELECTED('State_device'[Brand])
    ),
    0
)
```

**Used for:** Comparing the relative representation of device brands in the registered-user dataset.

**Interpretation note:** This describes the device-brand distribution in the supplied data. It should not be presented as India's overall smartphone market share.

---

## 5. KPI reference

| KPI / measure | Business definition | Business use |
|---|---|---|
| Total Transactions | Sum of recorded state transactions | Monitor payment activity |
| Total Amount (INR) | Sum of transaction amount | Understand transaction-value scale |
| Overall ATV (INR) | Total amount ÷ total transactions | Compare average transaction size |
| Latest Registered Users | Registered users in the latest year/quarter | Monitor latest reported user base |
| Total App Opens | Sum of app-open events | Monitor app engagement activity |
| App Opens per User | App opens ÷ latest registered users | Explore engagement frequency |
| Avg Amount per User | Transaction amount ÷ latest registered users | Explore transaction value per registered user |
| QoQ Transaction Growth % | Change in transactions vs. previous quarter | Monitor quarter-on-quarter movement |
| Split Transaction Share % | Category transactions ÷ selected category total | Understand payment mix by frequency |
| Split Amount Share % | Category amount ÷ selected category total | Understand payment mix by value |
| Split ATV (INR) | Category amount ÷ category transactions | Compare payment-category ticket size |
| District Transactions | Sum of district transactions | Identify high-activity districts |
| District Amount (INR) | Sum of district transaction amount | Compare district transaction value |
| District ATV (INR) | District amount ÷ district transactions | Compare district average transaction size |
| Transactions per Capita | District transactions ÷ population | Compare activity relative to population |
| User Penetration % | Latest district users ÷ population | Exploratory registered-user/population proxy |
| Device Brand Users | Latest-period registered users by brand | Understand device distribution |
| Device Brand Share % | Brand users ÷ selected brand total | Compare brand representation |

---

## 6. Model and calculation considerations

The measures depend on the model tables and relationships shown in the Power BI data model:

- `State_txn`
- `State_txnsplit`
- `State_device`
- `District_txn`
- `District_demo`
- `Dim_Calendar`
- `Dim_State`
- `Dim_District`

Before using the report for management decisions, validate:

1. **Calendar context:** `Dim_Calendar[Sort_Key]` is unique and chronologically ordered, and its relationship to the fact tables is correct.
2. **Latest-period logic:** The latest-user and device measures return the intended latest quarter under state, district and date selections.
3. **Geographic relationships:** State and district dimension relationships do not create ambiguous or many-to-many filter paths.
4. **Population grain:** Demographic values are not duplicated when measures are evaluated across multiple fact tables.
5. **ATV definitions:** Weighted ATV is calculated from total amount divided by total transactions.
6. **Ratio interpretation:** User-to-population and transactions-per-capita measures are presented with their denominator and time-period limitations.

## 7. Formatting suggestions in Power BI

| Measure type | Suggested format |
|---|---|
| Transaction counts | Whole number with display units (K/M/B) |
| Amount measures | Indian Rupee (₹), with suitable display units |
| ATV measures | Indian Rupee (₹), 2 decimal places |
| Share and growth measures | Percentage, 1–2 decimal places |
| App opens per user | Decimal, 2 places |
| Population density | Whole number or 1 decimal place |
| Transactions per capita | Decimal, 2 places |
| User-to-population proxy | Percentage, 1–2 decimal places |

---

**Documentation note:** These formulas document the measures supplied with the project. A formula's presence in the documentation does not by itself verify the underlying data, relationship configuration or visual-level filter behaviour in the PBIX file.
