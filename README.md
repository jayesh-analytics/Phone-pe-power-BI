# PhonePe Power BI Dashboard

A Power BI portfolio project for analyzing digital payments: how transaction count and value change month to month, which services account for the most value, and how payment status varies over time.

## Dashboard preview

![PhonePe Power BI overview with monthly trends and transaction value by service](Assets/Phone_pe.png)

## Two findings from the dashboard

The screenshot shows February through May with **Successful** selected in the payment-status filter. These findings describe that view, not all transactions.

- **May was the strongest month shown.** Both transaction count and transaction value peaked in May after dipping from March to April.
- **Loans led by transaction value.** Loans accounted for approximately **₹810 million**, compared with **₹160 million** for insurance, the next-largest category shown. This is a value comparison, not a transaction-count ranking.

## What the dashboard shows

**KPI row (cards)**
- Total Transaction Value
- Total Transactions
- Success Rate %
- Total Unique Users
- MoM % growth in transaction count
- MoM % growth in transaction value

**Trend section**
- Dual-axis line chart: compare monthly transaction count and value to see whether they move together.
- Transaction value trend by month
- Successful transactions trend by month

**Breakdowns**
- Transaction value by service (Recharge, Bill Pay, Money Transfer, Loans, etc.)
- User mix by age segment (donut)
- Weekend vs weekday transaction split (donut)
- Top users by transaction value

**Filters**
- Month slicer
- Payment status slicer (Success / Failed / Pending)

**Drill-through / detail pages**
- T1 – Loan Type → transaction value by service type
- T2 – Transaction Name → transaction count by service type
- T3 – Age vs Transactions → value contributed by each age segment
- Payment Status → monthly transaction count split by payment status

---

## Data model

Star Schema with 3 tables + 1 measure table:

| Table | Role | Key fields |
|---|---|---|
| All_Users | Dimension | User_ID, Name, Age Segment |
| All_Transactions | Fact | Transaction_ID, User_ID, Amount, Service, Service Type, Payment_Status, Reason |
| Data_Table | Date dimension | Date, Month, Weekend flag |
| Measures (2) | Measure-only table | All DAX Measures live here |

**Relationships**: All_Users[User_ID] 1→* All_Transactions[User_ID], and Data_Table[Date] 1→* All_Transactions[Date].
Keeping a dedicated date table (instead of using the transaction date directly) is what makes the MoM measures behave correctly on months with no data.

---

## Key DAX measures

```dax
Total Transcation Value = SUM ( All_Transactions[Amount] )

Total Transcation = COUNTROWS ( All_Transactions )

Successful Transaction =
CALCULATE (
    [Total Transcation],
    All_Transactions[Payment_Status] = "Success"
)

Success Rate =
DIVIDE ( [Successful Transaction], [Total Transcation] )

Total users = DISTINCTCOUNT ( All_Transactions[User_ID] )

Total Trans MOM% =
VAR CurrentMonth = [Total Transcation]
VAR PrevMonth =
    CALCULATE ( [Total Transcation], DATEADD ( Data_Table[Date], -1, MONTH ) )
RETURN
    DIVIDE ( CurrentMonth - PrevMonth, PrevMonth )

Trans Value MOM% =
VAR CurrentMonth = [Total Transcation Value]
VAR PrevMonth =
    CALCULATE ( [Total Transcation Value], DATEADD ( Data_Table[Date], -1, MONTH ) )
RETURN
    DIVIDE ( CurrentMonth - PrevMonth, PrevMonth )
```

---

## How I built it

1. Loaded the raw transaction and user files into Power Query, fixed data types, trimmed text keys, handled blanks in `Payment_Status`.
2. Built a separate date table and marked it as the date table so time intelligence works.
3. Created relationships and set the model to a clean one-directional star (no bi-directional filters—avoids ambiguous filter paths).
4. Kept all measures in one `Measures` table so the field list stays readable.
5. Designed the page around a KPI strip → trend → breakdown flow, with the PhonePe purple palette so it looks like something that could live inside the product.
6. Added drill-through pages for the questions that need detail, instead of crowding page one.

## What I'd add next

- Cohort retention by signup month
- A failure-reason Pareto with a target line on success rate
- Row-level security by region
- Anomaly detection on daily value using the built-in analytics pane

## Tools/Skills 
Power BI Desktop , Model: Star Schema & DAX Measures

## Author
**Jayesh** – Data Analyst
[LinkedIn](https://www.linkedin.com/in/jayesh-suthar-dev/) · [Portfolio](https://jayesh-analytics.github.io/)
