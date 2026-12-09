# pandas cheat sheet (Data analysis: SQL, pandas, Power BI, DAX, statistics)

Free cheat sheet by Omar Koryakin. PDF version: [pandas-cheat-sheet.pdf](pandas-cheat-sheet.pdf). Full course: [Data Analyst Bootcamp: SQL, Python & Power BI, Real Projects](https://www.udemy.com/course/data-analyst-bootcamp-sql-python-power-bi-real-projects/?referralCode=BF117AEA4BF3EC14A1E9).

# pandas cheat sheet

> Python and pandas in JupyterLab, on Brightline's data. Sections 7 to 9, then 26 to 28.

I keep this one open beside every notebook. The code is the code from the lessons, and every block runs as it is
printed, from the top down, in the course environment (pandas 3.1.1). Shift+Enter runs a cell.

## Start every notebook like this

<!-- t:py -->
```python
import pandas as pd
import matplotlib.pyplot as plt
from sqlalchemy import create_engine

engine = create_engine(
    "postgresql+psycopg://postgres:brightline@localhost:5432/brightline")

orders = pd.read_sql("SELECT * FROM orders", engine)
orders.shape
```

The connection string names the user, the password, the computer, the port and the database. For Part B, the last word
is `brightline_b`. Creating the engine connects to nothing yet, so a wrong password only shows when the first query
runs. Read a Python error from the bottom: the last lines say what went wrong.

## Read and look

<!-- t:py -->
```python
path = "C:/DataCourse/data/files/taichung_production_2026.csv"
production = pd.read_csv(path)
production.head()
production.shape
production.info()

raw = pd.read_csv("C:/DataCourse/data/files/old_erp_export_2025.csv", sep=";")
raw.columns
```

| Code | What you get |
|---|---|
| `df.head()`, `df.tail()`, `df.head(8)` | the first or last rows |
| `df.shape` | rows and columns, as a pair |
| `df.info()`, `df.dtypes` | every column's type and how many cells are filled |
| `df["country"].value_counts()` | how often each value appears |
| `df["country"].unique()`, `df["country"].nunique()` | the different values, and how many |
| `df.describe()` | count, mean, spread and quartiles of the number columns |
| `pd.read_sql("SELECT ...", engine)` | any query that runs in DBeaver, as a DataFrame |
| `pd.read_csv(path, sep=";")` | a file whose columns are split by semicolons |

## Columns, rows and filters (U7L04)

<!-- t:py -->
```python
shipped = pd.read_sql("""
SELECT order_id, channel, plant_id,
       ship_date - promised_date AS days_late
FROM orders
WHERE status = 'shipped'
""", engine)

shipped["days_late"].head()
shipped[["order_id", "days_late"]].head()

is_late = shipped["days_late"] > 5
in_taichung = shipped["plant_id"] == 2
len(shipped[is_late & in_taichung])

partners = shipped["channel"].isin(["dealer portal", "distributor"])
late_partners = shipped[is_late & partners]
len(late_partners)
```

One column takes one pair of brackets, several columns take a list inside them. A filter is a column of True and
False called a mask. Join two masks with `&` (and) or `|` (or), never with the words `and` and `or`, which give an
error.

## New columns, sorting and dates (U7L05)

<!-- t:py -->
```python
lines = pd.read_sql("""
SELECT o.order_id, o.order_date, ol.qty, ol.unit_price, ol.discount
FROM order_lines ol
JOIN orders o ON o.order_id = ol.order_id
WHERE o.order_date >= '2026-01-01' AND o.status <> 'cancelled'
""", engine)

net_price = lines["unit_price"] * (1 - lines["discount"])
lines["line_value"] = (lines["qty"] * net_price).round(2)
lines.sort_values("line_value", ascending=False).head()

lines["order_date"] = pd.to_datetime(lines["order_date"])
lines["month"] = lines["order_date"].dt.month
lines["weekday"] = lines["order_date"].dt.day_name()
lines["weekday"].value_counts()
```

## Group, merge and the same number as SQL (U7L06, U7L07)

<!-- t:py -->
```python
sales = pd.read_sql("""
SELECT c.country, c.segment, v.line_value
FROM v_sales_lines v
JOIN customers c ON c.customer_id = v.customer_id
ORDER BY v.order_id, v.line_no
""", engine)
totals = sales.groupby("country")["line_value"].sum()
totals.sort_values(ascending=False).head().round(2)

customers = pd.read_sql("SELECT customer_id, name, country FROM customers", engine)
named = pd.merge(orders, customers, on="customer_id", how="left")
print(len(orders), "orders,", len(named), "rows after the merge")

check = pd.merge(customers, orders, on="customer_id", how="left", indicator=True)
check["_merge"].value_counts()
never = check[check["_merge"] == "left_only"]
```

`how="left"` keeps every row of the first table, like a LEFT JOIN. Always compare the row count before and after a
merge: a key that repeats on the right side doubles rows, just as a join does in SQL.

## Lighter tables (U7L08)

<!-- t:py -->
```python
path = "C:/DataCourse/data/csv/inspections.csv"
insp = pd.read_csv(
    path,
    dtype={"characteristic": "category"},
    parse_dates=["measured_at"],
    usecols=["run_id", "measured_at", "characteristic", "value"])
print(insp.memory_usage(deep=True).sum(), "bytes")
pd.set_option("display.precision", 3)
```

## Cleaning (section 8)

<!-- t:py -->
```python
raw.isna().sum()
raw["COUNTRY"].fillna("Unknown").value_counts().tail(3)

print(raw.duplicated().sum(), "lines are copies")
sales = raw.drop_duplicates(subset=["ORDER_NO", "LINE"], keep="last")

plain = pd.to_numeric(sales["AMOUNT"], errors="coerce")
euro = sales["AMOUNT"].str.replace(".", "").str.replace(",", ".")
euro = pd.to_numeric(euro, errors="coerce")
sales["AMOUNT"] = plain.fillna(euro)

iso = pd.to_datetime(sales["ORDER_DATE"], format="%Y-%m-%d", errors="coerce")
eu = pd.to_datetime(sales["ORDER_DATE"], format="%d/%m/%Y", errors="coerce")

sales["COUNTRY"] = sales["COUNTRY"].str.strip()
sales["COUNTRY"] = sales["COUNTRY"].str.title()
fix = {"Ger": "Germany", "Deutschland": "Germany",
       "Nl": "Netherlands", "Holland": "Netherlands",
       "Uk": "United Kingdom", "U.K.": "United Kingdom"}
sales["COUNTRY"] = sales["COUNTRY"].replace(fix)

factor = sales["UNIT"].map({"mm": 1, "inch": 25.4})
sales["SIZE_MM"] = (sales["SIZE"] * factor).round().astype(int)
```

### Count after every step, and let the notebook raise the alarm (U8L08)

<!-- t:py -->
```python
def check(table, label):
    print(label, len(table), "rows,", table.isna().sum().sum(), "empty cells")

check(raw, "raw file:")
check(sales, "copies removed:")
assert len(sales) == 8817, "lines are missing"
sales.to_csv("sales_clean.csv", index=False)
```

| Problem | The line that fixes it |
|---|---|
| Empty cells you can fill from a second source | `sales["COUNTRY"] = sales["COUNTRY"].fillna(sales["db_country"])` |
| Text that should be a number | `pd.to_numeric(col, errors="coerce")`: what cannot be read becomes empty, so count those |
| A date written day first | `format="%d/%m/%Y"`; `format="mixed"` lets pandas guess and swaps days and months |
| A filter that throws away real rows | convert, never drop: map the units instead of keeping only `"mm"` |

## Analysis and charts (section 9)

<!-- t:py -->
```python
sql = """
SELECT o.order_date,
       SUM(l.qty * l.unit_price * (1 - l.discount)) AS revenue
FROM orders o
JOIN order_lines l ON l.order_id = o.order_id
WHERE o.status <> 'cancelled' AND o.order_date >= '2026-01-01'
GROUP BY o.order_date
ORDER BY o.order_date
"""
sales = pd.read_sql(sql, engine, parse_dates=["order_date"])
daily = sales.set_index("order_date")["revenue"]
weekly = daily.resample("W").sum()
trend = weekly.rolling(4).mean()
monthly = daily.resample("ME").sum()
weekly.plot(label="weekly")
trend.plot(label="4-week average")
plt.legend()
plt.show()

runs = pd.read_sql("""
SELECT p.city AS plant, to_char(r.start_ts, 'YYYY-MM') AS month,
       r.qty_made, r.qty_scrap
FROM production_runs r
JOIN machines m ON m.machine_id = r.machine_id
JOIN plants p ON p.plant_id = m.plant_id
WHERE r.start_ts >= '2026-01-01'
ORDER BY r.run_id
""", engine)
scrap = runs.pivot_table(index="month", columns="plant",
                         values="qty_scrap", aggfunc="sum")
made = runs.pivot_table(index="month", columns="plant",
                        values="qty_made", aggfunc="sum")
rate = (scrap / made * 100).round(2)
rate.plot(marker="o")
plt.ylabel("scrap rate, percent")
plt.ylim(0)
plt.savefig("scrap_rate.png")
```

| Job | Code |
|---|---|
| A histogram | `orders["order_value"].plot(kind="hist", bins=40)` |
| Mean against median | `round(orders["order_value"].mean())`, `round(orders["order_value"].median())` |
| Totals row and column on a pivot | `margins=True` |
| A dashed limit line | `plt.axhline(ucl, color="red", linestyle="--")` |
| Sorted horizontal bars instead of a pie | `country.sort_values("revenue_m").plot(kind="barh", x="country", y="revenue_m", legend=False)` |
| Save the chart for a report | `plt.savefig("control_chart.png")` |

## Part B: pandas in depth (sections 26 and 27)

<!-- t:py -->
```python
FILE = "C:/DataCourse/data/partb/files/sales_export_2026.csv"
PRODUCTS = "C:/DataCourse/data/csv/products.csv"
SINCE = "2026-10-05"

def rows(d, label):
    print(label, len(d))
    return d

costs = pd.read_csv(PRODUCTS, usecols=["sku", "unit_cost"])
sales = (
    pd.read_csv(FILE, parse_dates=["order_date"])
    .merge(costs, on="sku")
)
weekly = (
    sales
    .query("segment != 'Brand OEM' and order_date >= @SINCE")
    .pipe(rows, "lines kept:")
    .assign(value_k=lambda d: d["line_value_eur"] / 1000)
    .resample("W", on="order_date")[["value_k"]].sum()
    .round(1)
)
weekly
```

| Job | Code |
|---|---|
| Totals with your own names | `.groupby(["order_id", "customer"], as_index=False).agg(amount=("line_value_eur", "sum"))` |
| A group total back on every row | `orders.groupby("customer")["amount"].transform("sum")` |
| Keep whole groups | `orders.groupby("customer").filter(lambda g: len(g) >= 5)` |
| Month columns into rows | `budget.melt(id_vars="Category", var_name="month", value_name="budget")` |
| Rows back into columns | `both.pivot(index="Category", columns="month", values="vs_budget")` |
| One level of a two-level index | `monthly.loc["Porto"]`, `monthly.xs("2026-08", level="month")`, `monthly["rate"].unstack("plant")` |
| The week before, and the change | `weekly["rate"].shift(1)`, `weekly["rate"].pct_change() * 100` |
| Numbers into classes | `pd.cut(small["vibration_mm_s"], bins=[0, 2.8, 4.5, 99], labels=["good", "watch", "alarm"])` |
| An if for a whole column | `np.where(big["qty"] >= 100, 0.08, 0.0)` (after `import numpy as np`) |
| Change one cell safely | `ship.loc[ship["shipment_id"] == 3571, "weight_kg"] = 158.7` |
| Many files into one | `pd.concat(tables, ignore_index=True)` over `sorted(FOLDER.glob("*.csv"))` |
| A file too big for memory | `for chunk in pd.read_csv(SENSORS, chunksize=500_000):` |
| A fast file for next time | `sensors.to_parquet("sensors_2026.parquet")`, `pd.read_parquet(path, columns=cols)` |
| A pattern in text | `notes.str.contains("crack.*edge|edge.*crack", case=False)`, `.str.extract("(crack|burr|scr)")` |
| Semicolons and decimal commas | `pd.read_csv(path, sep=";", decimal=",")` |
| Codes like 007 stay text | `pd.read_csv(path, dtype={"inspector": str})` |
| A clean table into the database | `clean.to_sql("hub_checks", engine, if_exists="replace", index=False)` |

## Traps

| Trap | What happens | Do this |
|---|---|---|
| `shipped[is_late and in_taichung]` | an error about the truth value of a Series | `&` and `|`, each mask in its own brackets when you write them inline |
| `ship["weight_kg"][mask] = 158.7` | pandas 3 changes a copy and the table stays as it was | one step: `ship.loc[mask, "weight_kg"] = 158.7` |
| `inplace=True` | a warning in pandas 3.1, and nothing to chain | assign the result: `heavy = ship.sort_values(...)` |
| A group result put into a column | a silent column of empty cells | `transform` gives one value per row |
| `pd.cut` and a value on the first edge | that value comes out empty | `include_lowest=True` |
| Two tables with a column of the same name | `city_x` and `city_y` | `suffixes=("_customer", "_plant")` |
| An empty count after a merge | NaN where you meant zero | `per["orders"].fillna(0).astype("int64")` |

