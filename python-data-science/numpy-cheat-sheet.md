# NumPy cheat sheet (Python for data science: Python, NumPy, pandas, Matplotlib, Seaborn, scikit-learn)

Free cheat sheet by Omar Koryakin. PDF version: [numpy-cheat-sheet.pdf](numpy-cheat-sheet.pdf). Full course: [Python for Data Science and Machine Learning from Scratch](https://www.udemy.com/course/python-and-data-science/?referralCode=96288778ED4409DAC96D).

```text
NumPy
CHEAT SHEET
Fast arrays of numbers. Every data science library is built on top of them.
Making arrays
import numpy as np
a = np.array([1, 2, 3, 4])
The usual import name is np.
np.zeros((2, 3)), np.ones(4), np.full((2, 2), 7)
Arrays filled with one value; the shape is (rows, columns).
np.arange(0, 10, 2)
Like range: 0, 2, 4, 6, 8.
np.linspace(0, 1, 5)
5 evenly spaced values from 0 to 1, ends included.
rng = np.random.default_rng(42)
rng.normal(0, 1, size=3)
Random numbers; a seed makes them repeatable.
Looking at an array
m = np.arange(12).reshape(3, 4)
m.shape, m.ndim, m.size, m.dtype
Shape, number of dimensions, number of values, type.
m.T
Transpose: rows become columns.
Picking values
m[0, 1], m[1], m[:, 2]
Row 0 column 1; the whole row 1; the whole column 2.
m[0:2, 1:3]
A block: rows 0 and 1, columns 1 and 2.
m[m > 6]
A condition picks the values where it is True.
m[[0, 2]]
A list of positions picks those rows.
Maths on whole arrays
a + 10, a * 2, a ** 2
The operation runs on every value at once (no loop).
a + np.array([10, 20, 30, 40])
Two arrays of the same shape combine value by value.
m + np.array([1, 0, 1, 0])
Broadcasting: the smaller array is repeated to match.
np.sqrt(a), np.log(a), np.round(np.pi, 2)
Functions that work on every value.
a @ a, m @ m.T
Matrix multiplication.
Summaries
m.sum(), m.mean(), m.std(), m.min(), m.max()
For the whole array.
m.sum(axis=0), m.mean(axis=1)
axis=0 goes down the columns, axis=1 across the rows.
m.argmax(), np.percentile(a, 50)
Position of the largest value; the median as a percentile.
Changing shape and joining
m.reshape(4, 3), m.ravel()
A new shape with the same values; ravel flattens to 1D.
np.concatenate([a, a]), np.vstack([a, a]), 
np.hstack([a, a])
Join arrays end to end, as rows, or side by side.
b = a.copy()
b[0] = 99
Slices share memory with the original; copy when you want a
separate array.
Python for Data Science · Omar Koryakin
Every example on this sheet was run and works as written.
```
