# pandas cheat sheet (Python for data science: Python, NumPy, pandas, Matplotlib, Seaborn, scikit-learn)

Free cheat sheet by Omar Koryakin. PDF version: [pandas-cheat-sheet.pdf](pandas-cheat-sheet.pdf). Full course: [Python for Data Science and Machine Learning from Scratch](https://www.udemy.com/course/python-and-data-science/?referralCode=96288778ED4409DAC96D).

```text
pandas
CHEAT SHEET
Tables in Python: load, clean, filter, group, join and save. A DataFrame is a table; a Series is one column.
Loading and saving
import pandas as pd
df = pd.read_csv("sales.csv")
Also read_excel, read_json, read_sql. sep=";" for other separators.
df.to_csv("clean.csv", index=False)
df.to_excel("clean.xlsx", index=False)
index=False keeps the row numbers out of the file.
First look
df.head(), df.shape, df.columns
First 5 rows, (rows, columns), column names.
df.info()
Types and missing values per column.
df.describe()
Count, mean, spread and quartiles of the number columns.
df["region"].value_counts()
How often each value appears.
Choosing rows and columns
df["qty"], df[["region", "qty"]]
One column (a Series) or several (a DataFrame).
df[df["price"] > 5]
Rows where the condition is True.
df[(df["region"] == "North") & (df["qty"] > 2)]
Combine with & (and), | (or), ~ (not); brackets around each part.
df[df["product"].isin(["Mug", "Pot"])]
Value is one of a list.
df.loc[0, "product"], df.iloc[0, 2]
loc uses labels, iloc uses positions.
df.sort_values("price", ascending=False).head(3)
Top rows by a column.
Cleaning
df.isna().sum()
Missing values per column.
df["qty"] = df["qty"].fillna(0)
Fill gaps; or df.dropna() to remove rows with gaps.
df = df.drop_duplicates()
Remove repeated rows.
df["date"] = pd.to_datetime(df["date"])
Text dates to real dates; then df["date"].dt.month.
df["qty"] = pd.to_numeric(df["qty"], errors="coerce")
Text to numbers; values that do not convert become NaN.
df = df.rename(columns={"qty": "quantity"})
Rename columns.
New columns
df["revenue"] = df["quantity"] * df["price"]
Arithmetic between columns runs row by row.
df["size"] = np.where(df["revenue"] > 20, "big", 
"small")
A column from a condition.
df["month"] = df["date"].dt.to_period("M")
Month of each date, for monthly totals.
Grouping and reshaping
df.groupby("region")["revenue"].sum()
One number per group.
df.groupby("region").agg(orders=("order_id", "count"), 
revenue=("revenue", "sum"))
Several named results at once.
df.pivot_table(index="region", columns="product", 
values="revenue", aggfunc="sum", fill_value=0)
A spreadsheet-style summary.
Joining tables
regions = pd.read_csv("regions.csv")
df.merge(regions, on="region", how="left")
Like VLOOKUP: how is left, right, inner or outer.
pd.concat([df, df], ignore_index=True)
Stack tables with the same columns.
Python for Data Science · Omar Koryakin
Every example on this sheet was run and works as written.
```
