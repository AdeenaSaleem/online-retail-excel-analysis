# Online Retail Sales and Customer Analysis (Excel)

An Excel dashboard on revenue, returns and customers, using real transactions from a UK online retailer.

## Data

- Source: [Online Retail II, UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii), donated by Dr. Daqing Chen (CC BY 4.0)
- Copy used: [allanvc/onlineretail2](https://github.com/allanvc/onlineretail2)
- Periods: Year 1 = December 2009 to November 2010, Year 2 = December 2010 to November 2011
- About 996,000 cleaned rows, prepared with Python (pandas) and analysed with Excel formulas

The data has **no product costs**, so this project covers revenue and returns, not profit.

## Key findings

- Net revenue grew 1.9%, while the value of returns grew 25.5%.
- Sale orders fell 4.0%, while average order value rose 6.8%.
- The UK brought 84.5% of Year 2 net revenue.
- Loyal customers (781) brought 65.6% of Year 2 revenue from identified customers.

## Customer segments

These are simple rules that I chose, applied to Year 2 in this order:

| Segment | Rule |
|---|---|
| At risk | More than 90 days since the last order, counted to 1 December 2011 |
| Loyal | Not At risk, and at least 6 orders |
| Regular | Everyone else |

**Limits of these rules**

- The 90-day and 6-order thresholds are judgement calls, not tested or predictive.
- A customer with many orders is still At risk if the last one was over 90 days ago.
- Seasonal buyers may be marked At risk even if they return every year.
- Loyal customers are defined partly by order count, so a high revenue share is expected.
- Rows without a customer ID are left out of the segments.

You can test other thresholds by changing cells `G4` and `G5` on the `Customers` sheet.

## Excel skills used

SUMIFS, COUNTIFS, MAXIFS, INDEX-MATCH, LARGE, IF and charts.
