# SQL cheat sheet (Data analysis: SQL, pandas, Power BI, DAX, statistics)

Free cheat sheet by Omar Koryakin. PDF version: [sql-cheat-sheet.pdf](sql-cheat-sheet.pdf). Full course: [Data Analyst Bootcamp: SQL, Python & Power BI, Real Projects](https://www.udemy.com/course/data-analyst-bootcamp-sql-python-power-bi-real-projects/?referralCode=BF117AEA4BF3EC14A1E9).

# SQL cheat sheet

> PostgreSQL in DBeaver, on Brightline's data. Sections 3 to 6, then 16 to 23.

These are the pages I keep next to DBeaver. Every query on them runs on the course database exactly as it is printed
here. The ones in the Part B part at the end read tables that only `brightline_b` has.

## Working in DBeaver

| What | How |
|---|---|
| Run the query the cursor is in | Ctrl+Enter |
| Run the whole script, top to bottom | Alt+X |
| A new script | the SQL button in the toolbar, with `brightline` selected in the navigator |
| A note to yourself | a line that starts with two dashes: `-- Priya: the late orders, please` |
| End of a statement | a semicolon `;` |
| How many rows really came back | count them with `SELECT COUNT(*)`. The 200 in the corner is only DBeaver's first page |
| Save the script | File, Save, or Ctrl+S |

## The order you write a query in

<!-- t:a -->
```sql
SELECT order_id, customer_id, promised_date, ship_date,
ship_date - promised_date AS days_late
FROM orders
WHERE ship_date - promised_date > 5
ORDER BY days_late DESC, order_id;
```

That is Tomás's late shipments list from section 3. The clauses always come in this order: `SELECT`, `FROM`, `JOIN`,
`WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`, `LIMIT`. A name you give with `AS` works in `ORDER BY`, but `WHERE` still
needs the calculation written out, as above.

## Choose and filter rows (section 3)

<!-- t:a -->
```sql
SELECT name, country, segment, city FROM customers;
SELECT name, country FROM customers WHERE country = 'Germany';
SELECT name, country FROM customers WHERE country IN ('Germany', 'Austria') AND segment = 'Dealer';
SELECT COUNT(*) FROM orders WHERE order_date BETWEEN '2026-07-01' AND '2026-09-30';
SELECT sku, name FROM products WHERE sku LIKE 'BR-%';
SELECT sku, name FROM products WHERE sku ILIKE 'br-%';
SELECT order_id, line_no, qty, unit_price, discount FROM order_lines
WHERE discount = 0 ORDER BY qty DESC, unit_price DESC LIMIT 10;
```

| Piece | Example | Remember |
|---|---|---|
| Text in quotes | `WHERE country = 'Germany'` | `'germany'` finds nothing: text compares letter for letter |
| Several values | `WHERE country IN ('Germany', 'Austria')` | shorter than a chain of `OR` |
| A range | `BETWEEN '2026-07-01' AND '2026-09-30'` | both ends are included |
| A pattern | `LIKE 'BR-%'`, `ILIKE 'br-%'` | `%` means any letters; `ILIKE` ignores capitals |
| A calculated column | `ROUND(qty * unit_price * (1 - discount), 2) AS line_value` | `AS` gives it a name |
| Whole numbers | `SELECT 7 / 2;` gives 3, `SELECT 7 / 2.0;` gives 3.5 | one decimal number keeps the decimals |
| Each value once | `SELECT DISTINCT country FROM customers;` | `COUNT(DISTINCT country)` counts them |

### NULL, the empty cell

<!-- t:a -->
```sql
SELECT order_id, status FROM orders WHERE ship_date IS NULL;
SELECT order_id, status FROM orders WHERE ship_date IS NOT NULL AND status = 'open';
SELECT order_id, COALESCE(ship_date, promised_date) AS ship_or_promised FROM orders;
SELECT 7 + 5, NULL + 5;
```

`WHERE ship_date = NULL` runs without an error and returns nothing, because nothing is ever equal to an empty cell.
Anything added to `NULL` stays `NULL`, and `COALESCE` puts a stand-in in its place.

## Summarise with GROUP BY (section 4)

<!-- t:a -->
```sql
SELECT country, COUNT(*) AS customers
FROM customers
GROUP BY country
ORDER BY customers DESC;

SELECT order_id, SUM(qty * unit_price * (1 - discount)) AS order_value
FROM order_lines
GROUP BY order_id
HAVING SUM(qty * unit_price * (1 - discount)) > 50000
ORDER BY order_value DESC;
```

| Job | Example |
|---|---|
| Five numbers at once | `COUNT(*)`, `SUM(...)`, `ROUND(AVG(...), 2)`, `MIN(...)`, `MAX(...)` |
| Two group columns | `GROUP BY country, segment` and the same two columns in the `SELECT` |
| Test single rows | `WHERE` comes before `GROUP BY` |
| Test the groups | `HAVING COUNT(*) > 10` comes after it; `WHERE SUM(...)` is an error |
| Cut a date to its month | `date_trunc('month', order_date) AS period` |
| A label you choose | `to_char(order_date, 'YYYY-MM')`, `to_char(order_date, 'Day')` |
| The weekday as a number | `EXTRACT(dow FROM order_date)` (0 is Sunday) |
| Your own groups | `CASE WHEN qty < 20 THEN 'small' WHEN qty < 100 THEN 'medium' ELSE 'large' END AS size` |
| Count inside a group | `SUM(CASE WHEN status = 'open' THEN 1 ELSE 0 END)` |

### Percent of total, two ways (U4L08)

<!-- t:a -->
```sql
SELECT country, COUNT(*) AS customers,
ROUND(COUNT(*) * 100.0 / (SELECT COUNT(*) FROM customers), 1) AS percent
FROM customers GROUP BY country ORDER BY customers DESC;

SELECT country, COUNT(*) AS customers,
ROUND(COUNT(*) * 100.0 / SUM(COUNT(*)) OVER (), 1) AS percent
FROM customers GROUP BY country ORDER BY customers DESC;
```

### The monthly sales report (U4L09)

<!-- t:a -->
```sql
SELECT to_char(order_date, 'YYYY-MM') AS month, COUNT(*) AS orders,
COUNT(DISTINCT customer_id) AS customers,
SUM(CASE WHEN status = 'open' THEN 1 ELSE 0 END) AS open_orders
FROM orders WHERE order_date >= '2026-01-01'
GROUP BY month ORDER BY month;
```

## JOINs, UNION and views (section 5)

<!-- t:a -->
```sql
SELECT o.order_id, o.order_date, c.name, c.country
FROM orders o
INNER JOIN customers c ON c.customer_id = o.customer_id
WHERE o.order_date >= '2026-11-23'
ORDER BY o.order_id;

-- customers who never ordered: keep every customer, then keep the ones with no match
SELECT c.name, c.country, o.order_id
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE o.order_id IS NULL
ORDER BY c.country, c.name;
```

<!-- t:a -->
```sql
SELECT pl.city AS plant, p.category, c.country, COUNT(*) AS lines,
ROUND(SUM(ol.qty * ol.unit_price * (1 - ol.discount))) AS revenue
FROM order_lines ol
JOIN orders o ON o.order_id = ol.order_id
JOIN customers c ON c.customer_id = o.customer_id
JOIN products p ON p.product_id = ol.product_id
JOIN plants pl ON pl.plant_id = p.plant_id
GROUP BY pl.city, p.category, c.country
ORDER BY revenue DESC;
```

| Trap | Fix |
|---|---|
| A join to a table with several rows per key doubles your totals (orders to `returns`) | summarise first: `JOIN (SELECT order_id FROM returns GROUP BY order_id) r` |
| A code with a trailing space matches nothing | `LEFT JOIN products p ON p.sku = TRIM(l.sku)` |
| A number joined to text gives an error | join like with like: `c.customer_code = s.customer_code`, or cast: `c.customer_id::text` |
| One key is not enough | two conditions: `ON ol.order_id = r.order_id AND ol.product_id = r.product_id` |
| Two tables with the same columns | stack them with `UNION ALL`; plain `UNION` also removes repeated rows |

### The sales view everything reads (U5L08)

Create it once in `brightline` (and once more in `brightline_b` when you start Part B). Cancelled orders are not sales.

<!-- t:a | pre: DROP VIEW IF EXISTS v_sales_lines CASCADE -->
```sql
CREATE OR REPLACE VIEW v_sales_lines AS
SELECT ol.order_id, ol.line_no, o.order_date, o.status, o.channel, o.plant_id,
o.customer_id, ol.product_id, ol.qty, ol.unit_price, ol.discount,
ol.qty * ol.unit_price * (1 - ol.discount) AS line_value,
ol.qty * p.unit_cost AS line_cost
FROM order_lines ol
JOIN orders o ON o.order_id = ol.order_id
JOIN products p ON p.product_id = ol.product_id
WHERE o.status <> 'cancelled';

SELECT ROUND(SUM(line_value), 2) AS revenue_2026 FROM v_sales_lines
WHERE order_date >= '2026-01-01';
```

## Subqueries, CTEs and window functions (section 6)

<!-- t:a -->
```sql
-- a query in place of a number
SELECT COUNT(*) AS lines FROM v_sales_lines
WHERE line_value > (SELECT AVG(line_value) FROM v_sales_lines);

-- name your steps with WITH, then read from them
WITH monthly AS (
SELECT to_char(order_date, 'YYYY-MM') AS month, ROUND(SUM(line_value)) AS revenue
FROM v_sales_lines WHERE order_date >= '2026-01-01'
GROUP BY month
)
SELECT month, revenue,
SUM(revenue) OVER (ORDER BY month) AS year_to_date,
ROUND(AVG(revenue) OVER (ORDER BY month
ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)) AS avg_3m,
LAG(revenue) OVER (ORDER BY month) AS last_month
FROM monthly ORDER BY month;
```

<!-- t:a -->
```sql
-- each customer's latest two orders
WITH numbered AS (
SELECT customer_id, order_id, order_date,
ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY order_date DESC) AS place
FROM orders
)
SELECT c.name, n.order_id, n.order_date, n.place
FROM numbered n
JOIN customers c ON c.customer_id = n.customer_id
WHERE n.place <= 2
ORDER BY c.name, n.place;
```

| Window piece | What it does |
|---|---|
| `OVER ()` | the whole result is one window (the percent of total above) |
| `PARTITION BY customer_id` | starts again for every customer |
| `ORDER BY month` inside `OVER` | the order the window walks in; a running total needs it |
| `ROW_NUMBER()` | 1, 2, 3 with no ties |
| `RANK()` | ties share a place, and the next place is skipped |
| `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW` | a frame of three rows: the moving average |
| `LAG(revenue)`, `LEAD(revenue)` | the value one row back, one row ahead |
| `ROUND(100.0 * (revenue - last_month) / last_month, 2)` | month over month in percent, in a second step |

A window is worked out after `WHERE`, so `WHERE place <= 2` on the same level is an error. Put the window in a `WITH`
step and filter in the main query, as above.

## Fast queries (U6L08 and section 17)

<!-- t:b | post: DROP INDEX IF EXISTS idx_inspections_run_id; DROP INDEX IF EXISTS readings_machine_time -->
```sql
EXPLAIN SELECT r.run_id,
(SELECT COUNT(*) FROM inspections i WHERE i.run_id = r.run_id) AS discs
FROM production_runs r
ORDER BY discs DESC;

CREATE INDEX idx_inspections_run_id ON inspections (run_id);
ANALYZE sensor_readings;

EXPLAIN (ANALYZE, BUFFERS OFF)
SELECT read_at, temp_c
FROM sensor_readings
WHERE machine_id = 7
AND read_at >= '2026-11-27' AND read_at < '2026-11-28';

CREATE INDEX readings_machine_time
ON sensor_readings (machine_id, read_at);
```

| Command | Use it for |
|---|---|
| `EXPLAIN` | the plan only: the query does not run |
| `EXPLAIN ANALYZE` | runs the query and writes the real time, rows and loops beside every step |
| `EXPLAIN (ANALYZE, BUFFERS OFF)` | the same, without the page counts |
| `ANALYZE sensor_readings;` | fresh statistics after a big load |
| `CREATE INDEX name ON table (col_a, col_b);` | the column you test with `=` first, the range column second |
| `CREATE INDEX orders_open ON orders (promised_date) WHERE status = 'open';` | a partial index: only the rows you ask about |
| `CREATE INDEX leads_email ON leads (lower(contact_email));` | an expression index: the query must write `lower(contact_email)` too |
| `CREATE INDEX readings_brin ON sensor_readings USING brin (read_at);` | tiny, for big tables written in time order |
| `CREATE INDEX readings_cover ON sensor_readings (machine_id, read_at) INCLUDE (temp_c);` | answers from the index alone |
| `DROP INDEX readings_brin;` | an index nobody uses only slows every insert |
| `SELECT indexrelname, idx_scan FROM pg_stat_user_indexes WHERE relname = 'sensor_readings' ORDER BY idx_scan;` | which indexes are used |
| `SELECT indexname, pg_size_pretty(pg_relation_size(indexname::regclass)) AS size FROM pg_indexes WHERE tablename = 'sensor_readings' ORDER BY 1;` | how big each index is |

The first two statements are U6L08's, on `brightline`; `sensor_readings` is the big table you build in U17L01, in
`brightline_b`. Reading a plan: the indented lines feed the line above them. `Seq Scan` reads every row, `Index Scan` and `Bitmap Heap
Scan` read only the matching part, `Rows Removed by Filter` is the reading an index would save, and the time on the top
line is the one to compare before and after. A function around an indexed column, such as `date_trunc('hour',
read_at)`, hides the column from its index: compare the bare column with a range instead. `EXPLAIN ANALYZE` really runs
a `DELETE` or an `UPDATE`, so measure those between `BEGIN;` and `ROLLBACK;`.

## Part B: more SQL you will meet (sections 18 to 23, database brightline_b)

<!-- t:b -->
```sql
-- a rehearsal of last night's web shop load: run it, read the receipt, undo it
BEGIN;
INSERT INTO orders SELECT order_id, customer_id, order_date, promised_date,
ship_date, status, channel, plant_id FROM staging_web_orders
ON CONFLICT (order_id) DO UPDATE SET status = EXCLUDED.status
RETURNING order_id, old.status AS old_status, new.status AS new_status;
ROLLBACK;

BEGIN;
MERGE INTO orders o USING staging_web_orders s ON o.order_id = s.order_id
WHEN MATCHED AND o.status <> s.status THEN UPDATE SET status = s.status
WHEN NOT MATCHED THEN INSERT VALUES (s.order_id, s.customer_id, s.order_date,
s.promised_date, s.ship_date, s.status, s.channel, s.plant_id)
RETURNING merge_action(), o.order_id, o.status;
ROLLBACK;
```

<!-- t:b | post: DROP FUNCTION line_value(integer, numeric, numeric) -->
```sql
CREATE FUNCTION line_value(qty integer, price numeric, discount numeric)
RETURNS numeric
LANGUAGE sql IMMUTABLE
AS $$ SELECT qty * price * (1 - discount) $$;

SELECT line_value(10, 25.00, 0.05);

SELECT d::date AS calendar_date
FROM generate_series(DATE '2024-01-01', DATE '2027-12-31', INTERVAL '1 day') AS d;

SELECT COUNT(*) AS events FROM machine_events
WHERE payload ->> 'alarm' = 'E42';

SELECT percentile_cont(0.5) WITHIN GROUP (ORDER BY delivered_date - ship_date) AS median_days
FROM shipments WHERE carrier = 'EuroCargo Link' AND to_char(ship_date, 'YYYY-MM') = '2026-10';
```

| Job | The SQL |
|---|---|
| Try a change, then keep or undo it | `BEGIN;` ... `COMMIT;` or `ROLLBACK;` |
| A receipt for a change | `RETURNING run_id, old.plant_code AS old_code, new.plant_code AS new_code` |
| Insert, or update when the key exists | `ON CONFLICT (order_id) DO UPDATE SET status = EXCLUDED.status` |
| Change what changed, add what is new | `MERGE` with `WHEN MATCHED` and `WHEN NOT MATCHED`, as above |
| A stored answer, refreshed when you say | `CREATE MATERIALIZED VIEW ...` then `REFRESH MATERIALIZED VIEW mv_machine_day;` |
| Wait at most 3 seconds for a lock | `SET lock_timeout = '3s';` |
| ISO week and its year, always together | `EXTRACT(isoyear FROM d)`, `EXTRACT(week FROM d)` |
| Another plant's clock | `event_ts AT TIME ZONE 'Asia/Taipei' AT TIME ZONE 'Europe/Lisbon'` |
| A value out of JSON | `payload -> 'alarm'` gives JSON, `payload ->> 'alarm'` gives text, `doc #>> '{lines,0,sku}'` follows a path |
| JSON lines into rows | `jsonb_array_elements(w.doc -> 'lines') AS line` |
| Rows folded into one cell | `string_agg(p.sku, ', ' ORDER BY ol.line_no)`, `array_agg(...)` |
| Subtotals and a grand total | `GROUP BY ROLLUP (pl.city, p.category)`, also `GROUPING SETS` and `CUBE` |
| A pivot with months across | `SUM(sales) FILTER (WHERE mon = 8) AS aug` |
| Median and piles | `percentile_cont(0.5) WITHIN GROUP (ORDER BY ...)`, `NTILE(4) OVER (ORDER BY ...)` |
| A frame by calendar days | `RANGE BETWEEN INTERVAL '29 days' PRECEDING AND CURRENT ROW` |
| The first row of every group | `SELECT DISTINCT ON (country) * FROM sales ORDER BY country, revenue DESC;` |
| A missing value check | `SELECT COUNT(*) - COUNT(ship_date) AS missing FROM orders;` |
| Two sources against each other | `FULL OUTER JOIN` and keep the rows where one side `IS NULL` |

## Mistakes I see every week

| Mistake | What happens | Do this |
|---|---|---|
| `WHERE ship_date = NULL` | no rows, no error | `IS NULL` |
| `WHERE country = 'germany'` | no rows | match the spelling, or `ILIKE` |
| `WHERE country = Germany` | an error about a column | text needs single quotes |
| `SELECT 7 / 2` | 3, not 3.5 | make one side decimal: `100.0 *` |
| `WHERE SUM(...) > 50000` | an error | `HAVING` |
| A join that fans out | totals twice too big | count rows before and after; summarise first |
| `AVG(COALESCE(hardness_hb, 0))` | untested receipts drag the average down | leave the NULLs alone: `AVG(hardness_hb)` |
| `SUM(orders) OVER (ORDER BY orders)` | the running total goes down | order the window by the calendar: `ORDER BY month` |
| `UNION` where you meant `UNION ALL` | real rows quietly disappear | `UNION ALL` unless you want repeats removed |
| An `UPDATE` without reading its `WHERE` | more rows changed than you meant | count first, then change, inside `BEGIN` |

