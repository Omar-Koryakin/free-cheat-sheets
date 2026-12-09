# Seaborn cheat sheet (Python for data science: Python, NumPy, pandas, Matplotlib, Seaborn, scikit-learn)

Free cheat sheet by Omar Koryakin. PDF version: [seaborn-cheat-sheet.pdf](seaborn-cheat-sheet.pdf). Full course: [Python for Data Science and Machine Learning from Scratch](https://www.udemy.com/course/python-and-data-science/?referralCode=96288778ED4409DAC96D).

```text
Seaborn
CHEAT SHEET
Statistical charts in one line, straight from a pandas table. Built on Matplotlib, so the same labels and saving work.
The pattern
import seaborn as sns
import matplotlib.pyplot as plt
sns.set_theme(style="whitegrid")
Set a clean style once at the top.
ax = sns.scatterplot(data=tips, x="total_bill", 
y="tip", hue="smoker")
ax.set_title("Tip against bill")
data= a DataFrame, then column names. hue colours by a
category.
plt.savefig("tips.png", dpi=150, bbox_inches="tight")
Save like any Matplotlib chart.
One variable
plt.figure()
sns.histplot(data=tips, x="total_bill", bins=20, 
kde=True)
Histogram with a smooth curve.
plt.figure()
sns.countplot(data=tips, x="day")
How many rows per category.
plt.figure()
sns.boxplot(data=tips, x="day", y="total_bill")
Spread per group: median, quartiles, outliers.
plt.figure()
sns.violinplot(data=tips, x="day", y="total_bill")
Like a box plot, showing the full shape.
Two variables
plt.figure()
sns.regplot(data=tips, x="total_bill", y="tip")
Scatter with a fitted straight line.
plt.figure()
sns.barplot(data=tips, x="day", y="tip", errorbar="sd")
Mean per group; the bar line shows the spread.
plt.figure()
sns.lineplot(data=tips.sort_values("size"), x="size", 
y="tip")
Mean and band for ordered values.
Many variables
plt.figure()
sns.heatmap(tips[["total_bill", "tip", "size"]].corr(), 
annot=True, fmt=".2f", cmap="Blues")
A correlation table as colours, with the numbers written in.
g = sns.pairplot(tips[["total_bill", "tip", "size", 
"smoker"]], hue="smoker")
Every pair of number columns at once.
g = sns.relplot(data=tips, x="total_bill", y="tip", 
col="day", col_wrap=2)
Small multiples: one chart per category.
Python for Data Science · Omar Koryakin
Every example on this sheet was run and works as written.
```
