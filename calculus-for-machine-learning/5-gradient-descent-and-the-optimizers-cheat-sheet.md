# 5 Gradient descent and the optimizers cheat sheet (Calculus for machine learning and AI)

Free cheat sheet by Omar Koryakin. PDF version: [5-gradient-descent-and-the-optimizers-cheat-sheet.pdf](5-gradient-descent-and-the-optimizers-cheat-sheet.pdf). Full course: [Calculus for Machine Learning & AI: Gradients to Diffusion](https://www.udemy.com/course/calculus-for-machine-learning-ai-gradients-to-diffusion/?referralCode=D9E7730D2961B6833489).

```text
Section 5: Gradient descent and the optimizers
Omar Koryakin
C A L C U L U S  F O R  M A C H I N E  L E A R N I N G  &  A I :  G R A D I E N T S  T O  D I F F U S I O N
Section 5: Gradient descent and the optimizers
Key ideas and formulas
Gradient Descent Step by Step
Gradient descent measures the slope of the loss, steps
against it, and repeats from the new spot.
The new weight is the old weight minus the learning rate
times the slope.
The minus sign sends the weight downhill, because the
gradient points uphill.
Hops get shorter as the ground flattens, because the
slope itself shrinks near the bottom.
The walk stops when the slope is near zero, which is the
floor of the loss.
The Learning Rate
The learning rate decides how far one gradient descent
hop goes along the slope.
The slope is a straight guess that holds only nearby, so
a hop that is too long trusts it too far.
Too small a rate crawls, a good rate settles in a few
steps, and too big a rate bounces or grows.
One step lands at the old weight minus the rate times
the slope, and it overshoots when the hop is longer than
the gap to the bottom.
A loss that barely moves says the rate is too small; a
loss that jumps or climbs says it is too big.
Curvature: Bowls, Ravines and Saddles
The second derivative is the slope of the slope: it
measures how fast the ground bends.
A positive second slope bends up like a bowl and a
negative one bends down like a hill.
A bowl bends up the same in every direction, a ravine
bends up very unequally, and a saddle bends up one
way and down the other.
A zero slope is not always a bottom: a saddle and a
hilltop are flat too, so the second slopes decide.
The bigger the second slope in a direction, the smaller
the learning rate that is safe there, so a ravine makes
one rate hard to choose.
Stochastic Gradients and Mini-Batches
A mini-batch gradient averages the gradient over a
random handful of rows instead of all of them.
Greenwheel's 720 rows make 15 batches of 48, so a
batch step costs about a fifteenth of a full one.
A bigger batch gives a steadier gradient but costs more
per step: batch size trades noise against work.
Noisy steps still head the right way on average, so many
cheap noisy steps reach the same floor as a few exact
ones.
A jittery loss curve is not a bug: read the smoothed line,
not one wiggle.
w
​ =
new
w −η
​
dw
dL
w
​ =
new
w −η
​
dw
dL

Section 5: Gradient descent and the optimizers
Omar Koryakin
Momentum
Momentum keeps a velocity: a running total of recent
slopes, so each step remembers the ones before it.
The new velocity is beta times the old velocity plus the
new slope, and the weight moves by the learning rate
times the velocity.
Across a ravine the slope flips sign, so the velocity
cancels there; along the floor the slope repeats, so the
velocity builds up.
With the same learning rate, momentum crossed
Greenwheel's ravine in 71 steps against 204 for the plain
walker.
A beta too close to one remembers too much and
overshoots, so pick a middle value such as 0.9.
Adam, Schedules and Warmup
Adam keeps two running averages per weight: m, the
average slope, and v, the average squared slope.
Adam's step is the rate times m over the square root of
v: big slopes take smaller steps, tiny ones larger.
Because m and v start at zero, Adam corrects the bias,
and the very first step comes out at the learning rate
whatever the gradient.
A warmup raises the rate from zero to a peak over the
first steps, and a cosine decay brings it back to zero by
the end.
During warmup the rate is the peak times the step
divided by the warmup length, so step 25 of 100 with a
peak of 0.1 gives 0.025.
v
​ =
new
β v + g,
w
​ =
new
w −η v
​
new
Δw = −η
​
​+ ϵ
v^
m^
```
