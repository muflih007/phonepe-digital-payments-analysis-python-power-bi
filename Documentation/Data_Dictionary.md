# Data Dictionary — PhonePe Digital Payments Analysis

This dictionary describes the five worksheets in `Datasets/Cleaned_Datasets/PhonePe_Pulse_Analysis_Data.xlsx`. Field names and observed value types are based on the workbook contents. It documents the analysis-ready workbook; it does not claim that every field has been independently validated against an external source.

## State_Txn and Users

| Column | Observed value type | Description / interpretation |
|---|---|---|
| `State` | Text / mixed | State or Union Territory label. |
| `Year` | Numeric | Calendar year of the reported observation. |
| `Quarter` | Numeric | Quarter number (1–4). |
| `Transactions` | Numeric | Recorded transaction count for the row grain. |
| `Amount (INR)` | Numeric | Recorded transaction amount in Indian rupees (INR). |
| `ATV (INR)` | No non-empty values observed | Average transaction value in INR; interpret as amount divided by transactions where defined. |
| `Registered Users` | Numeric | Reported registered-user count; not necessarily active or unique resident users. |
| `App Opens` | Numeric | Recorded app-open events. |

## State_TxnSplit

| Column | Observed value type | Description / interpretation |
|---|---|---|
| `State` | Text / mixed | State or Union Territory label. |
| `Year` | Numeric | Calendar year of the reported observation. |
| `Quarter` | Numeric | Quarter number (1–4). |
| `Transaction Type` | Text / mixed | Payment category label. |
| `Transactions` | Numeric | Recorded transaction count for the row grain. |
| `Amount (INR)` | Numeric | Recorded transaction amount in Indian rupees (INR). |
| `ATV (INR)` | No non-empty values observed | Average transaction value in INR; interpret as amount divided by transactions where defined. |

## State_DeviceData

| Column | Observed value type | Description / interpretation |
|---|---|---|
| `State` | Text / mixed | State or Union Territory label. |
| `Year` | Numeric | Calendar year of the reported observation. |
| `Quarter` | Numeric | Quarter number (1–4). |
| `Brand` | Text / mixed | Device brand label. |
| `Registered Users` | Numeric | Reported registered-user count; not necessarily active or unique resident users. |
| `Percentage` | Numeric | Reported brand percentage in the source data. |

## District_Txn and Users

| Column | Observed value type | Description / interpretation |
|---|---|---|
| `State` | Text / mixed | State or Union Territory label. |
| `Year` | Numeric | Calendar year of the reported observation. |
| `Quarter` | Numeric | Quarter number (1–4). |
| `District` | Text / mixed | District label. |
| `Code` | Text / mixed | District code where available. |
| `Transactions` | Numeric | Recorded transaction count for the row grain. |
| `Amount (INR)` | Numeric | Recorded transaction amount in Indian rupees (INR). |
| `ATV (INR)` | No non-empty values observed | Average transaction value in INR; interpret as amount divided by transactions where defined. |
| `Registered Users` | Numeric | Reported registered-user count; not necessarily active or unique resident users. |
| `App Opens` | Numeric | Recorded app-open events. |

## District Demographics

| Column | Observed value type | Description / interpretation |
|---|---|---|
| `State` | Text / mixed | State or Union Territory label. |
| `District` | Text / mixed | District label. |
| `Headquarters` | Text / mixed | District headquarters label. |
| `Population` | Numeric | Population figure supplied in the demographic table. |
| `Area (sq km)` | Numeric | Geographic area in square kilometres. |
| `Density` | Numeric | Population density supplied in the demographic table. |
| `Code` | Text / mixed | District code where available. |
| `Alternate Name` | Text / mixed | Alternate district name or alias. |

## Worksheet grain and use

| Worksheet | Intended grain | Primary use |
|---|---|---|
| `State_Txn and Users` | State × year × quarter | State transaction and engagement trends |
| `State_TxnSplit` | State × year × quarter × transaction type | Payment-category comparison |
| `State_DeviceData` | State × year × quarter × device brand | Device-brand distribution |
| `District_Txn and Users` | District × year × quarter | District transaction and engagement trends |
| `District Demographics` | State × district | Population and geographic context |

## Interpretation notes

- Transaction amount is a monetary value in INR; it is not company revenue unless separately defined as such by the source.
- Registered users should not be treated as monthly active users.
- App opens are engagement events, not completed transactions.
- Registered-users-to-population ratios are exploratory proxies and may exceed 100%; they are not verified resident penetration rates.
- Population density is supplied in the demographic workbook and may differ from a recalculation using population and area.
- Missing values and unmatched geographic labels should be handled explicitly before using demographic ratios for operational decisions.
