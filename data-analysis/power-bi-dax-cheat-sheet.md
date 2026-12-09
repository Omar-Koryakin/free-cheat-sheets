# Power BI DAX cheat sheet (Data analysis: SQL, pandas, Power BI, DAX, statistics)

Free cheat sheet by Omar Koryakin. PDF version: [power-bi-dax-cheat-sheet.pdf](power-bi-dax-cheat-sheet.pdf). Full course: [Data Analyst Bootcamp: SQL, Python & Power BI, Real Projects](https://www.udemy.com/course/data-analyst-bootcamp-sql-python-power-bi-real-projects/?referralCode=BF117AEA4BF3EC14A1E9).

# Power BI DAX cheat sheet

> Measures, columns and patterns from sections 11, 12 and 45 to 48, on Brightline's model.

These are the measures we write together, letter for letter. The table names are the ones in our model: `sales` (the
view `v_sales_lines`), `customers`, `products`, `plants`, `production_runs` and the date table `Dates`. In your own
work only the table and column names change; the shapes stay the same.

## Where DAX goes

| You want | Make a | Example |
|---|---|---|
| A number that answers for whatever the page shows | measure (Home, New measure) | `Revenue = SUM(sales[line_value])` |
| A value stored on every row, for slicing or sorting | calculated column | `line_margin = sales[line_value] - sales[line_cost]` |
| A whole table, like the calendar | calculated table (Modeling, New table) | `Dates = CALENDAR(DATE(2025, 1, 1), MAX(sales[order_date]))` |
| A test of a measure before it goes on a page | DAX query view | `EVALUATE` followed by a table |

A measure is worked out at the moment a visual asks for it, for the filters of that cell. A column is worked out once,
at refresh, and stored. For totals, ratios and anything a slicer should move, use a measure.

## The first measures (U11L06, U11L10)

```dax
Revenue = SUM(sales[line_value])
Lines = COUNTROWS(sales)
Orders = DISTINCTCOUNT(sales[order_id])
Average order value = DIVIDE([Revenue], [Orders])
Margin = SUM(sales[line_value]) - SUM(sales[line_cost])
Margin % = DIVIDE([Margin], [Revenue])
Scrap rate = DIVIDE(SUM(production_runs[qty_scrap]), SUM(production_runs[qty_made]))
Shipped orders = CALCULATE([Orders], NOT ISBLANK(sales[ship_date]))
Late orders = CALCULATE([Orders], FILTER(sales, sales[ship_date] > sales[promised_date]))
Late % = DIVIDE([Late orders], [Shipped orders])
On-time % = 1 - [Late %]
```

`DIVIDE` returns a blank where a plain `/` would show Infinity. Give every measure a format (Measure tools, Format) so
a card shows a percentage and not a long decimal.

## The date table (U11L04)

```dax
Dates = CALENDAR(DATE(2025, 1, 1), MAX(sales[order_date]))
Year = FORMAT(Dates[Date], "yyyy")
MonthNo = MONTH(Dates[Date])
Month = FORMAT(Dates[Date], "MMM")
Quarter = "Q" & QUARTER(Dates[Date])
Year month = FORMAT(Dates[Date], "yyyy-MM")
```

Then three clicks that make it work: relate `Dates[Date]` to `sales[order_date]` in the model view, sort `Month` by
`MonthNo` (Column tools, Sort by column), and Mark as date table (Table tools). Without the sort, months come out as
Apr, Aug, Dec.

## CALCULATE and filter context (U11L07)

```dax
Germany revenue = CALCULATE([Revenue], customers[country] = "Germany")
All customers = CALCULATE([Revenue], ALL(customers))
Germany share = DIVIDE([Germany revenue], [All customers])
Country share = DIVIDE([Revenue], [All customers])
```

Every cell of a visual has its filter context: the filters from its row, its column, the slicers and the page.
`CALCULATE` takes a measure and changes that context: it adds a filter, replaces one, or with `ALL` removes them.

## Time intelligence (U11L08, U47L02)

```dax
Revenue YTD = TOTALYTD([Revenue], Dates[Date])
Revenue LY = CALCULATE([Revenue], SAMEPERIODLASTYEAR(Dates[Date]))
Revenue LY YTD = TOTALYTD([Revenue LY], Dates[Date])
Growth % = DIVIDE([Revenue YTD] - [Revenue LY YTD], [Revenue LY YTD])
Revenue QTD = TOTALQTD([Revenue], Dates[Date])
Revenue 12M = CALCULATE([Revenue], DATESINPERIOD(Dates[Date], MAX(Dates[Date]), -12, MONTH))
Revenue FYTD = TOTALYTD([Revenue], Dates[Date], "06-30")
```

Time functions take the date column of the date table, `Dates[Date]`. Pointed at `sales[order_date]`, as in U47L02,
every month of the table comes out blank and only the total shows a number, so on a card the wrong measure would look
fine.

## Iterators, context transition and variables (section 46)

```dax
Revenue from price = SUMX(sales, sales[qty] * sales[unit_price] * (1 - sales[discount]))
Discount given = SUMX(sales, sales[qty] * sales[unit_price] * sales[discount])
Average line = AVERAGEX(sales, sales[qty] * sales[unit_price] * (1 - sales[discount]))
Largest line = MAXX(sales, sales[qty] * sales[unit_price] * (1 - sales[discount]))
Revenue per customer = AVERAGEX(VALUES(customers[customer_id]), [Revenue])
Best customer = MAXX(VALUES(customers[customer_id]), [Revenue])

Margin % readable =
VAR SalesValue = SUM(sales[line_value])
VAR SalesCost = SUM(sales[line_cost])
VAR MarginValue = SalesValue - SalesCost
RETURN DIVIDE(MarginValue, SalesValue)
```

| Idea | In one line |
|---|---|
| Row context | an iterator such as `SUMX` walks a table row by row and works the expression out on each row |
| Context transition | a measure inside an iterator is worked out for the row the iterator stands on |
| `VAR` and `RETURN` | a named step, worked out once; `RETURN` gives the answer |
| A variable is fixed | `CALCULATE` cannot change a variable that was set before it |

## CALCULATE modifiers and table functions (U46L06, U46L07)

```dax
% of all products = DIVIDE([Revenue], CALCULATE([Revenue], REMOVEFILTERS(products)))
% of category = DIVIDE([Revenue], CALCULATE([Revenue], ALLEXCEPT(products, products[category])))
% of visible = DIVIDE([Revenue], CALCULATE([Revenue], ALLSELECTED(products)))
Cranks only = CALCULATE([Revenue], KEEPFILTERS(products[category] = "Cranks"))
Busy customers = COUNTROWS(FILTER(VALUES(customers[customer_id]), [Orders] > 5))
Customers who ordered = COUNTROWS(SUMMARIZE(sales, customers[customer_id]))
Direct orders = CALCULATE([Orders], sales[channel] = "direct")
```

| Modifier | What it does to the filters |
|---|---|
| `ALL(customers)`, `REMOVEFILTERS(products)` | removes every filter on the table |
| `ALLEXCEPT(products, products[category])` | removes them all but keeps the category |
| `ALLSELECTED(products)` | keeps what the slicers leave, forgets the row of the visual |
| `KEEPFILTERS(...)` | adds your filter to the one already there instead of replacing it |

A filter on one column, `sales[channel] = "direct"`, is quicker than `FILTER(sales, ...)` over the whole table, and
gives the same number.

## Ranking, top N and running totals (U46L08, U46L10, U47L03)

```dax
Customer rank = IF(NOT ISBLANK([Revenue]), RANKX(ALL(customers[name]), [Revenue]))
Country rank = RANKX(ALL(customers[country]), [Revenue])
Rank in selection = RANKX(ALLSELECTED(customers[country]), [Revenue])
Running revenue = CALCULATE([Revenue], WINDOW(1, ABS, 0, REL, ORDERBY(Dates[Year month])))
Moving average = AVERAGEX(WINDOW(-2, REL, 0, REL, ORDERBY(Dates[Year month])), [Revenue])

Revenue top 10 =
VAR Top10 = TOPN(10, ALL(customers[name]), [Revenue])
VAR ThisName = SELECTEDVALUE('Customer names'[Customer])
VAR Top10Revenue = CALCULATE([Revenue], Top10)
VAR OwnRevenue = CALCULATE([Revenue], customers[name] = ThisName)
VAR OneRow = IF(ThisName = "All others", [Revenue] - Top10Revenue, IF(ThisName IN Top10, OwnRevenue))
RETURN IF(ISBLANK(ThisName), [Revenue], OneRow)
```

In a visual calculation (U46L08) the same jobs are shorter: `Running sum = RUNNINGSUM([Revenue])` and
`Three month average = MOVINGAVERAGE([Revenue], 3)`. They work only inside that one visual.

## Customers: new, returning, lost, banded (U47L04, U47L06)

```dax
Active customers = DISTINCTCOUNT(sales[customer_id])

New customers =
VAR PeriodStart = MIN(Dates[Date])
VAR Buyers = VALUES(sales[customer_id])
VAR FirstOrders = ADDCOLUMNS(Buyers, "FirstOrder", CALCULATE(MIN(sales[order_date]), REMOVEFILTERS(Dates)))
RETURN COUNTROWS(FILTER(FirstOrders, [FirstOrder] >= PeriodStart))

Returning customers = [Active customers] - [New customers]

Lost customers =
VAR PeriodStart = MIN(Dates[Date])
VAR PeriodEnd = MAX(Dates[Date])
VAR Everyone = VALUES(customers[customer_id])
VAR LastOrders = ADDCOLUMNS(Everyone, "LastOrder", CALCULATE(MAX(sales[order_date]), Dates[Date] <= PeriodEnd))
VAR LostNow = FILTER(LastOrders, [LastOrder] + 120 >= PeriodStart && [LastOrder] + 120 <= PeriodEnd)
RETURN COUNTROWS(LostNow)

Customers in band =
VAR Low = MIN(bands[min_revenue])
VAR High = MAX(bands[max_revenue])
VAR Buyers = VALUES(sales[customer_id])
RETURN COUNTROWS(FILTER(Buyers, [Revenue] >= Low && [Revenue] < High))
```

## Model tools (sections 45 and 48)

```dax
Late by ship month = CALCULATE([Late orders], USERELATIONSHIP(sales[ship_date], Dates[Date]))
Revenue by share = SUMX(customer_regions, customer_regions[share] * [Revenue])
Variance = [Revenue] - [Budget]
Hot readings = CALCULATE(COUNTROWS(sensor_readings), sensor_readings[temp_c] > 60)
```

| Tool | What to remember |
|---|---|
| `USERELATIONSHIP` | switches on an inactive (dashed) relationship for one measure: a second date such as the ship date |
| Calculation group items | `Current = SELECTEDMEASURE()`, `LY = CALCULATE(SELECTEDMEASURE(), SAMEPERIODLASTYEAR(Dates[Date]))`, `YTD = CALCULATE(SELECTEDMEASURE(), DATESYTD(Dates[Date]))` |
| What-if parameter | Modeling, New parameter, then `Revenue with rise = [Revenue] * (1 + [Price rise % Value] / 100)` |
| Row-level security | Modeling, Manage roles: role Taichung on `plants` with `[plant] = "Taichung"`; test it with View as |
| A slow measure | `SUMX` with a measure inside asks one question per row; a column filter in `CALCULATE` asks one question |
| Test a measure on its own | DAX query view: `EVALUATE SUMMARIZECOLUMNS(...)`, and read the time under the result |

## Mistakes that change the numbers (U11L09, U46L09, U47L09)

| Mistake | Fix |
|---|---|
| Dragging `order_id` into a visual adds up the IDs | a measure: `Orders = DISTINCTCOUNT(sales[order_id])` |
| `COUNT(sales[order_id])` counts lines, one per order line | `DISTINCTCOUNT` counts each order once |
| A relationship set to Both directions | a slicer on products changes the customers on file: keep the single direction |
| `ALL` on the wrong table: `CALCULATE([Revenue], ALL(products))` for a customer share | remove the filters of the table the row comes from: `ALL(customers)` |
| A slash in a growth formula shows Infinity | `DIVIDE([Revenue] - LastYear, LastYear)` |
| A sum of ratios: `SUMX(sales, DIVIDE(sales[line_value] - sales[line_cost], sales[line_value]))` | a ratio of sums: `DIVIDE(SUMX(sales, sales[line_value] - sales[line_cost]), SUM(sales[line_value]))` |
| A filter on a value that does not exist (`"Deutschland"`) | a blank, not an error: check spellings against the data |
| `RANKX(customers, [Revenue])` gives everyone rank 1 | rank among every name: `RANKX(ALL(customers[name]), [Revenue])` |
| No relationship between two tables | the same total on every row: draw the relationship in the model view |

