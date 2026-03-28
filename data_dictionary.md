# Data Dictionary

A reference for all columns across the three datasets used in this analysis. For the full programmatically-generated version (including all rolling aggregates), run the notebook — it exports `exports/data_dictionary.csv`.

---

## Transaction Dataset (Train & Test)

11,903 training rows × 146 columns. Each row is one banking transaction.

### Identifiers

| Column | Type | Description |
|---|---|---|
| SESSION_ID | object | Unique session identifier linking a transaction to its clickstream browsing trail |
| TRANSACTION_ID | object | Unique identifier for each individual transaction |
| EVENT_DATETIME | object | Timestamp of the transaction (YYYY-MM-DD HH:MM:SS) |

### Target Variable

| Column | Type | Description |
|---|---|---|
| FRAUD_FLAG | float64 | 1 = fraudulent, 0 = legitimate. This is the label we predict. 7.7% fraud rate in training data. |

### Financial Features

| Column | Type | Description |
|---|---|---|
| AMOUNT | float64 | Dollar amount of the transaction |
| CREDIT_LIMIT | float64 | Customer credit limit ($) |
| AVAIL_CRDT | float64 | Available credit remaining ($). Low available credit + high transaction = potential risk signal. |

### Transaction Type Flags

Binary (0/1) indicators for the type of purchase. Key fraud signals highlighted.

| Column | Fraud Rate | Description |
|---|---|---|
| FLAG_INTERNATIONAL | **45.3%** | International transaction. Highest individual fraud signal. |
| FLAG_GIFT_CARD | **36.8%** | Gift card purchase. Gift cards are easily resold for cash. |
| FLAG_DEAL | 26.8% | Deal/discount purchase |
| FLAG_LX | — | Luxury goods purchase |
| FLAG_APPAREL | — | Clothing/apparel purchase |
| FLAG_RECREA | — | Recreation/leisure purchase |
| FLAG_ENTERTAINMENT | — | Entertainment purchase |
| FLAG_FASTFOOD | — | Fast food purchase |
| FLAG_GAS | — | Gas station purchase (typically low-fraud) |
| FLAG_HIGH_AMT | — | High dollar amount transaction |
| FLAG_HIGH_RECREA | — | High-value recreation purchase |
| FLAG_INTERNET | — | Internet/online purchase |
| FLAG_FASTFOOD_LX | — | Fast food + luxury combination |
| FLAG_GROCERY | — | Grocery purchase (typically legitimate) |
| FLAG_SWIPE | — | Card swipe (POS) transaction |
| FLAG_LOW_AMT | 4.5% | Low dollar amount transaction |
| FLAG_MEDICAL | — | Medical expense |
| FLAG_PERSONAL | — | Personal purchase |
| FLAG_TRAVEL | — | Travel-related purchase |
| FLAG_AUTO | 1.6% | Automotive purchase |
| FLAG_ATM | — | ATM withdrawal (always 0 — all transactions are online) |
| FLAG_CASH | — | Cash advance (always 0 in this dataset) |
| CARD_NOT_PRESENT | — | Always 1 — all transactions are online/card-not-present |

### Rolling Aggregates (~100 columns)

Pre-computed features following the naming pattern: `{STAT}_{CATEGORY}_PAST_{PERIOD}`

| Stat | Meaning |
|---|---|
| SUM | Total dollar amount |
| AVG | Average dollar amount |
| COUNT | Number of transactions |
| MAX | Maximum single transaction amount |

| Period | Meaning |
|---|---|
| 7DAY | Past 7 days |
| 30DAY | Past 30 days |

Example: `SUM_INTERNATIONAL_PAST_7DAY` = total dollar amount of international transactions in the past 7 days.

---

## Clickstream Dataset

408,837 rows × 10 columns. Each row is a single page-view event during a banking session.

| Column | Category | Type | Description |
|---|---|---|---|
| SESSION_ID | Identifier | object | Links browsing events to the corresponding transaction |
| TIMESTAMP | Temporal | object | Timestamp of the page view event |
| PAGE_NAME | Behavioural | object | 18 distinct pages. Key fraud signals: add-payment-method, 2-factor-authentication, payment-failed, forgot-password |
| BROWSER_FAMILY | Device | object | Browser (e.g., Mobile Safari, Chrome) |
| BROWSER_VERSION | Device | object | Browser version string |
| OS_FAMILY | Device | object | Operating system (iOS, Android, Windows, Mac OS X) |
| DEVICE_FAMILY | Device | object | Device type (iPhone, Samsung, iPad, Mac, Other) |
| DEVICE_BRAND | Device | object | Device manufacturer |
| DEVICE_MODEL | Device | object | Specific device model |
| CITY | Location | object | City from which the session originated |

---

## Engineered Features (created in notebook)

These are derived during feature engineering and are not in the raw data files.

### Clickstream-Derived

| Feature | Category | Description |
|---|---|---|
| click_count | Basic | Total page views in the session |
| session_duration_s | Basic | Session length in seconds |
| unique_pages | Basic | Number of distinct pages visited |
| click_{page_name} | Page Counts | Visit count for each of 18 page types |
| sensitive_page_count | Page Sensitivity | Visits to payment, address, and password pages (fraud: 3.5 vs legit: 1.4) |
| nav_entropy | Navigation Complexity | Shannon entropy of page visit sequence (fraud: 3.16 vs legit: 2.99) |
| page_revisit_rate | Navigation Complexity | Proportion of repeated page visits (fraud: 0.56 vs legit: 0.51) |
| dwell_forgot_password | Timing Behaviour | Average seconds on forgot-password page (fraud: 77s vs legit: 32s) |
| dwell_payment_pages | Timing Behaviour | Average seconds on payment pages (fraud: 74s vs legit: 92s) |
| dwell_2fa | Timing Behaviour | Average seconds on 2FA page |
| direct_to_payment | Session Flow | 1 if user went to payment without browsing products first (fraud: 6.2% vs legit: 3.4%) |
| payment_page_ratio | Derived Ratio | Payment page views / total page views |
| shopping_ratio | Derived Ratio | Shopping page views / total page views |
| avg_time_per_page | Derived Ratio | Session duration / click count |
| had_payment_failure | Derived | 1 if any payment-failed page was visited |
| triggered_2fa | Derived | 1 if 2FA page was visited |
| is_mobile | Device | 1 if session from mobile OS |
| is_desktop | Device | 1 if session from desktop OS |

### Transaction-Derived

| Feature | Category | Description |
|---|---|---|
| hour | Temporal | Hour of transaction (0–23) |
| dayofweek | Temporal | Day of week (0=Sun, 6=Sat) |
| month | Temporal | Month (1–12) |
| is_weekend | Temporal | 1 if Saturday or Sunday |
| is_night | Temporal | 1 if between midnight and 6 AM |
| shift_morning | Temporal | 1 if 7 AM – 11 AM |
| shift_afternoon | Temporal | 1 if 12 PM – 5 PM |
| shift_evening | Temporal | 1 if 6 PM – 11 PM |
| credit_utilisation | Financial | 1 − (available credit / credit limit) |
| log_amount | Financial | log(1 + amount) — reduces skewness |
| amount_to_limit | Financial | Transaction amount / credit limit |
| intl_x_giftcard | Interaction | International × Gift Card (89.3% fraud rate when both = 1) |
| intl_x_night | Interaction | International × Night-time |
| amount_x_intl | Interaction | Amount × International flag |
| flag_count | Aggregate | Total number of active transaction flags |
