# Matplotlib cheat sheet (Python for data science: Python, NumPy, pandas, Matplotlib, Seaborn, scikit-learn)

Free cheat sheet by Omar Koryakin. PDF version: [matplotlib-cheat-sheet.pdf](matplotlib-cheat-sheet.pdf). Full course: [Python for Data Science and Machine Learning from Scratch](https://www.udemy.com/course/python-and-data-science/?referralCode=96288778ED4409DAC96D).

```text
Matplotlib
CHEAT SHEET
The basic plotting library. Make a figure, draw on its axes, label it, save it.
The pattern
import matplotlib.pyplot as plt
fig, ax = plt.subplots(figsize=(8, 4))
One figure with one set of axes; size in inches.
months = ["Jan", "Feb", "Mar", "Apr"]
sales = [120, 135, 128, 160]
ax.plot(months, sales, marker="o")
Draw on the axes.
ax.set_title("Sales per month")
ax.set_xlabel("Month")
ax.set_ylabel("Units")
Every chart needs a title and labelled axes.
fig.savefig("sales.png", dpi=150, bbox_inches="tight")
Save; bbox_inches="tight" trims the white edge.
Chart types
fig, ax = plt.subplots()
ax.bar(months, sales)
Bar chart; ax.barh for horizontal bars.
import numpy as np
values = np.random.default_rng(1).normal(50, 10, 500)
ax.hist(values, bins=20)
Histogram: how values are spread.
x = np.arange(50)
y = 2 * x + np.random.default_rng(2).normal(0, 5, 50)
ax.scatter(x, y, s=12, alpha=0.6)
Scatter: two numbers together; alpha makes points see-through.
ax.boxplot([values, values + 5])
Box plot: median, quartiles and outliers.
ax.pie([45, 30, 25], labels=["A", "B", "C"], 
autopct="%1.0f%%")
Pie: use for a few parts of one whole only.
Making it readable
fig, ax = plt.subplots()
ax.plot(months, sales, label="2026")
ax.plot(months, [100, 110, 118, 125], label="2025")
ax.legend()
A legend for several lines; label each line.
ax.grid(alpha=0.3)
ax.set_ylim(0, 180)
A light grid; start the axis at zero for bars.
ax.annotate("Spring sale", xy=(3, 160), xytext=(1.5, 
170), arrowprops={"arrowstyle": "->"})
Point at the part that matters.
ax.spines[["top", "right"]].set_visible(False)
Remove the frame lines that add nothing.
Several charts
fig, axes = plt.subplots(1, 2, figsize=(10, 4))
axes[0].bar(months, sales)
axes[1].hist(values)
fig.tight_layout()
A grid of axes; tight_layout stops overlaps.
Python for Data Science · Omar Koryakin
Every example on this sheet was run and works as written.
```
