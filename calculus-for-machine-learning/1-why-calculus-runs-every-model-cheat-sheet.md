# 1 Why calculus runs every model cheat sheet (Calculus for machine learning and AI)

Free cheat sheet by Omar Koryakin. PDF version: [1-why-calculus-runs-every-model-cheat-sheet.pdf](1-why-calculus-runs-every-model-cheat-sheet.pdf). Full course: [Calculus for Machine Learning & AI: Gradients to Diffusion](https://www.udemy.com/course/calculus-for-machine-learning-ai-gradients-to-diffusion/?referralCode=D9E7730D2961B6833489).

```text
Section 1: Why calculus runs every model
Omar Koryakin
C A L C U L U S  F O R  M A C H I N E  L E A R N I N G  &  A I :  G R A D I E N T S  T O  D I F F U S I O N
Section 1: Why calculus runs every model
Key ideas and formulas
Watch a Model Learn
The loss is one number that says how wrong a model is,
and a lower loss means a better fit.
Every setting of the two dials is one spot on the loss
surface, and the height there is that line's loss.
Training a model means walking downhill on its loss
surface until no step lowers the loss.
For a line, the loss is the average of the squared misses
over every row.
The lowest loss is rarely zero, because real data is noisy
and no line passes through every point.
Rate of Change: Reading a Trip
An average rate of change is the change in the output
divided by the change in the input over an interval.
On a graph it is the slope of the straight line, the secant,
through the two end points of the interval.
A rate always carries a unit made from the two units it
divides, like kilometres per minute.
Different intervals of the same ride give different
averages, so one average can hide how the ride
changed.
The Derivative: Zoom Until It Is Straight
The derivative is the slope at a single instant, found by
shrinking the interval until the average rate settles.
It is the limit of the average rate as the window h shrinks
towards zero, but never equals zero.
Zoomed in far enough, a curve looks like its tangent line,
and the slope of that line is the derivative.
A tiny window does not mean a tiny rate: the rise and
the run shrink together and their ratio settles.
On a loss surface the derivative tells the computer
which way is downhill from exactly where it stands.
Slope as Sensitivity
A derivative is a sensitivity: it says how strongly the
output answers a small nudge on the input.
For a small nudge, the change in the output is about the
slope times the nudge.
The sign of the slope says whether raising the input
raises or lowers the output.
The estimate is exact for a straight line and close for a
curve, but it gets worse as the nudge grows.
L(w, b) =
​
​(w x
​ +
n
1
i
∑
i
b −y
​)
i
2
rate =
​ =
Δt
Δs
​
t
​ −t
​
2
1
s
​ −s
​
2
1
​ =
dt
ds
​
​
h→0
lim
h
s(t + h) −s(t)
Δy ≈
​ ⋅
dx
dy
Δx

Section 1: Why calculus runs every model
Omar Koryakin
The Rules You Will Actually Use
The power rule: bring the power down in front and lower
it by one.
The exponential rule: the slope is the rate times the
curve itself.
The logarithm rule: the slope of the natural log is one
over x, steep at first and then flattening.
x squared and 2 to the x are different tools: a variable in
the base uses the power rule, a variable in the exponent
uses the exponential rule.
First Notebook: Slopes by Nudging
A forward difference estimates a slope by nudging: the
change in the output divided by the step.
A step that is too big follows the curve's bend, and a
step that is too tiny loses digits to rounding, so the error
against the step draws a V.
Pick a step near the bottom of the V, and prefer the
central difference, which is more accurate for the same
step.
Nudging is a check on a derivative you were given, not
the method used to train a model.
​ x =
dx
d
n
n xn−1
​ e
=
dx
d
kx
k ekx
​ ln x =
dx
d
​x
1
f (x) ≈
′
​
h
f(x + h) −f(x)
```
