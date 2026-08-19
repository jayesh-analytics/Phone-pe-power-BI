## What the dashboard shows

**KPI row (cards)**
- Total Transaction Value
- Total Transactions
- Success Rate %
- Total Unique Users
- MoM % growth in transaction count
- MoM % growth in transaction value

**Trend section**
- Dual-axis line chart: transaction count vs transaction value by month (spot the months where volume grew but value didn't — i.e. more small-ticket payments)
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

## Dashboard Preview

<!-- Add a screenshot of the "dashboard 2" sheet here -->
![Phone Pe Dashboard](assets/Phone_Pe.png)

---

## Data model

Star-ish schema with 3 tables + 1 measure table:

| Table | Role | Key fields |
|---|---|---|
| All_Users | Dimension | User_ID, Name, Age Segment |
| All_Transactions | Fact | Transaction_ID, User_ID, Amount, Service, Service Type, Payment_Status, Reason |
| Data_Table | Date dimension | Date, Month, Weekend flag |
| Measures (2) | Measure-only table | all DAX measures live here |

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

## Insights the report surfaces

These are the patterns the dashboard is designed to expose (fill in your own numbers from the report before publishing — they change with the data refresh):

- **Success rate is the real health metric, not volume.** Volume can grow while success rate slips — the payment-status page splits monthly volume by Success / Failed / Pending, so a bad month is visible immediately instead of at quarter end.
- **Failure reasons are concentrated.** The `Reason` field shows failures are not spread evenly; a small number of reasons account for most of them, which makes them fixable rather than "just churn".
- **Volume ≠ value.** Recharges and bill payments drive transaction *count*, while money transfers and loan-linked services drive transaction *value*. The dual-axis trend chart makes that gap obvious, and it changes what you'd promote on the home screen vs what you'd protect for revenue.
- **Weekend behaviour is different.** The weekend/weekday donut shows spend is not uniform across the week — useful for scheduling campaigns and for capacity planning on the payment gateway.
- **Users are not equal.** The top-users chart shows a heavy tail: a small group of users contributes a disproportionate share of value. That is your retention list.
- **Age segments buy different things.** Younger segments skew towards small, frequent payments; older segments towards fewer, higher-value ones — so a single "average transaction value" hides two very different behaviours.

## How I built it

1. Loaded the raw transaction and user files into Power Query, fixed data types, trimmed text keys, handled blanks in `Payment_Status`.
2. Built a separate date table and marked it as the date table so time intelligence works.
3. Created relationships and set the model to a clean one-directional star (no bi-directional filters — avoids ambiguous filter paths).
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
[LinkedIn](https://www.linkedin.com/in/jayesh-s-5566b9220/) · [Portfolio](https://jayesh-analytics.github.io/)