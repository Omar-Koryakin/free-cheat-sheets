# Python Basics cheat sheet (Python for data science: Python, NumPy, pandas, Matplotlib, Seaborn, scikit-learn)

Free cheat sheet by Omar Koryakin. PDF version: [python-basics-cheat-sheet.pdf](python-basics-cheat-sheet.pdf). Full course: [Python for Data Science and Machine Learning from Scratch](https://www.udemy.com/course/python-and-data-science/?referralCode=96288778ED4409DAC96D).

```text
Python Basics
CHEAT SHEET
The core of the language you use in every notebook: values, collections, decisions, loops and functions.
Values and variables
price = 19.99
qty = 3
name = "Lena"
is_member = True
A name on the left, a value on the right. No type to declare.
type(price)
float. Others: int, str, bool, NoneType.
total = price * qty
round(total, 2)
Arithmetic: + - * / // (whole division) % (remainder) ** (power).
int("42"), float("3.5"), str(7)
Convert between types. int("3.5") fails: go through float first.
Text (strings)
msg = f"{name} owes {total:.2f} EUR"
f-strings put values into text; :.2f gives two decimals.
"  Data ".strip().lower()
strip, lower, upper, title, replace, split, join.
"a,b,c".split(",")
Text to a list: ['a', 'b', 'c'].
name[0], name[-1], name[1:3]
Index from 0; negative counts from the end; slices stop before the
end index.
Lists, tuples, dictionaries, sets
nums = [4, 8, 15]
nums.append(16)
nums[0], len(nums), sum(nums)
A list is ordered and can change.
point = (3, 4)
A tuple is like a list that cannot change.
ages = {"ana": 31, "ben": 27}
ages["cara"] = 22
ages.get("dan", 0)
A dictionary maps keys to values; get gives a default instead of an
error.
set([1, 2, 2, 3])
A set keeps each value once: {1, 2, 3}.
squares = [n ** 2 for n in nums if n > 5]
A list comprehension: build a list in one line.
Decisions and loops
if total > 50:
    label = "free shipping"
elif total > 20:
    label = "small fee"
else:
    label = "full fee"
Indentation (4 spaces) marks the block.
for key, value in ages.items():
    print(key, value)
Loop over a dictionary's pairs.
for i, n in enumerate(nums):
    pass
enumerate gives the position and the value.
count = 0
while count < 3:
    count += 1
while repeats until the condition is False.
Functions and errors
def net_price(gross, vat=0.2):
    """Price without VAT."""
    return gross / (1 + vat)
net_price(120)
def, a name, inputs (with defaults) and return.
try:
    int("abc")
except ValueError as err:
    print("Not a number:", err)
Catch the error you expect, not every error.
import math
math.sqrt(16)
import brings in a module; math, datetime, pathlib and csv come
with Python.
Python for Data Science · Omar Koryakin
Every example on this sheet was run and works as written.
```
