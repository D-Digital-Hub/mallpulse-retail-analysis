# MallPulse Istanbul Shopping Intelligence Report

An end-to-end retail analysis of 99,457 shopping transactions across 10 Istanbul malls, built with SQL Server and Power BI. This is my individual capstone project for the ALIWA Data Analysis Training. The programme's project brief set the business questions and the revenue definition used below.

**Headline finding:** the ALIWA project brief defines `total_amount` as `quantity x price`. That formula overstates revenue about 3.7 times (251.5M lira instead of 68.6M lira), because `price` already holds the line total. This project reports revenue from `price` and shows both versions.

![Overview page](dashboard/Overview.png)
![Deep Dive page](dashboard/Deepdive.png)

## The business problem

MallPulse tracks shopping across 10 Istanbul malls. The Head of Strategy wants to know:

1. Where does revenue come from (malls, categories, payment methods)?
2. Which customers spend more (gender, age)?
3. Do public holidays change shopping behaviour?

The decisions behind these questions are where to focus promotions and staffing, and whether holidays deserve their own campaigns.

## Data

- **Source:** Kaggle, Customer Shopping Dataset (CC0). The raw file is not included in this repo. Download it from Kaggle: [Customer Shopping Dataset](https://www.kaggle.com/datasets/mehmettahiraslan/customer-shopping-dataset). The cleaned version I worked from is `customer_shopping_data_cleaned.xlsx` in this repo.
- **Size:** 99,457 transactions, 10 malls, 8 categories.
- **Period:** 1 Jan 2021 to 8 Mar 2023 (2023 is a partial year).
- **Columns:** invoice_no, customer_id, gender, age, category, quantity, price, payment_method, invoice_date, shopping_mall.
- **Added by me:** `total_amount` (as the brief asks) and a Turkish public holiday table (see below).

## Method

1. **Cleaning (SQL Server):** converted `invoice_date` to a date type, trimmed text, standardised column names, removed duplicates, and checked for missing, zero or negative values (none found).
2. **Database design:** two tables, `customers` and `orders`, linked by `customer_id`. Primary keys on both, a foreign key from `orders` to `customers`, and CHECK constraints on age, quantity, price and total_amount.
3. **Revenue check:** within each category, `price / quantity` is a fixed value, so `price` is already the line total. Multiplying by `quantity` again counts it twice.
4. **SQL analysis:** eight business questions answered in T-SQL (see `sql/CapstoneDB.sql`).
5. **Holiday table:** 34 Turkish public holidays from 2021 to 1 Jan 2023, built from Law 2429 (fixed dates), the Diyanet calendar (religious dates) and Calendarific as a second check. Tagged as full day or half day (from 13:00).
6. **Dashboard (Power BI):** two pages, an Overview and a Deep Dive, with slicers for year, mall, category and payment method.

## Key findings

| Question | Result |
|---|---|
| Total revenue | 68,551,365.91 lira from `price`. The brief's `total_amount` gives 251,505,794.25 lira (3.7x too high). |
| Revenue per transaction | 689.26 lira |
| Top categories | Clothing 45.3%, Shoes 26.5%, Technology 23.0% (94.8% of revenue combined) |
| Busiest malls | Mall of Istanbul (19,943 transactions), Kanyon (19,823), Metrocity (15,011). Together 55.1% of transactions and 55.2% of revenue. |
| Payment method | Cash 44.7%, credit card 35.1%, debit card 20.2% |
| Gender | Average spend per visit is almost identical: 690.92 (male) vs 688.14 (female) |
| Age | Only teens spend noticeably less per visit (663.13 vs about 692 for ages 20 to 50) |
| Holidays | No effect. Average revenue per day is about 86K to 88K on holiday and regular days alike. |
| Year over year | 45,382 transactions in 2021 and 45,551 in 2022 (flat). 2023 is partial. |

Spend per visit is almost the same across malls, genders and most age groups, so revenue follows the number of visits.

## Recommendations

1. **Focus on volume.** Prioritise promotions and staffing at Mall of Istanbul, Kanyon and Metrocity, and push Clothing, Shoes and Technology.
2. **Capture customer loyalty IDs.** Every customer appears exactly once, so repeat buyers and top customers cannot be identified or ranked.
3. **Retest before spending on holiday campaigns.** The data shows no holiday effect, but it looks synthetic. Rerun the analysis on real, multi-year data first.

## Limitations

- 2023 is a partial year (data ends 8 Mar 2023).
- The data looks synthetic: holidays show no effect, 29 Oct (a legal closure for private businesses) shows normal revenue, and each customer appears only once.
- The Friday-to-Saturday holiday rule was not applied to the holiday table.

## Repo structure

```
customer_shopping_data_cleaned.xlsx   cleaned dataset (without total_amount)
sql/            CapstoneDB.sql (schema, constraints, cleaning, 8 business questions)
docs/           Data_Cleaning_Documentation.md and the SQL business questions with findings
dashboard/      MallPulse.pbix and dashboard screenshots
data/           Turkey_Public_Holidays_2021_2023.xlsx
presentation/   MallPulse_Presentation.pdf
```

## Tools

SQL Server (T-SQL), Power BI (DAX), Excel.

## Author

John Ohaka | [LinkedIn](https://www.linkedin.com/in/john-ohaka) | [GitHub](https://github.com/D-Digital-Hub) | [Portfolio](https://d-digital-hub.github.io) | johnohaka28@gmail.com
