# 8 Integrals for probability and data cheat sheet (Calculus for machine learning and AI)

Free cheat sheet by Omar Koryakin. PDF version: [8-integrals-for-probability-and-data-cheat-sheet.pdf](8-integrals-for-probability-and-data-cheat-sheet.pdf). Full course: [Calculus for Machine Learning & AI: Gradients to Diffusion](https://www.udemy.com/course/calculus-for-machine-learning-ai-gradients-to-diffusion/?referralCode=D9E7730D2961B6833489).

```text
Section 8: Integrals for probability and data
Omar Koryakin
C A L C U L U S  F O R  M A C H I N E  L E A R N I N G  &  A I :  G R A D I E N T S  T O  D I F F U S I O N
Section 8: Integrals for probability and data
Key ideas and formulas
The Integral as Accumulation
When a rate keeps changing, the total it builds is the
area under the rate curve.
Cut the time into slices, multiply each rate by its width
and add: thinner slices give a closer total.
The integral is the limit of those sums as the slices
become as thin as you like.
Multiplying one rate by the whole time is the classic slip,
because the rate was not constant.
From Density to Probability
A density is a curve whose height says how crowded the
values are around each point.
The probability of a stretch of values is the area under
the density over that stretch.
The total area under any density is exactly one, because
something has to happen.
The height of a density is probability per unit, not a
probability, so it can be larger than one.
Expectation and Variance
The mean of a density is its balance point: each value is
a weight, and the mean is where a support keeps the
plank level.
The variance is the average squared distance from the
mean, weighted by the density.
The standard deviation is the square root of the
variance, so it comes back in the original units.
A long tail pulls the mean away from the tallest point of
the density.
An average of random samples is close to the true
mean, but a small sample is off by chance.
Monte Carlo: Integrals by Sampling
An integral is an average: the area under f from a to b is
the width times the average height of f.
Monte Carlo estimates that average with random
samples, so a share of points in a region estimates its
area.
The typical error of the estimate falls like one over the
square root of the number of samples.
A hundred times more samples gives only about ten
times less error, and four times the samples halves it.
A tiny sample can be badly off, so judge an estimate by
how it settles as samples are added.
total =
​r(t) dt
∫
0
T
P(a ≤T ≤b) =
​f(t) dt
∫
a
b
E[T] =
​t f(t) dt
∫
0
∞
Var(T) =
(t −
∫
μ) f(t) dt
2
​f(x) dx ≈
∫
a
b
(b −a)
​
​f(x
​)
N
1
i=1
∑
N
i

Section 8: Integrals for probability and data
Omar Koryakin
Entropy, Cross-Entropy and KL Divergence
The surprise of an event is the log of one over its
probability, measured in bits with base two.
Entropy is the average surprise of a source, and cross-
entropy is the average surprise when you use the wrong
forecast.
The KL divergence is cross-entropy minus entropy: the
extra surprise of using q when p is true.
KL divergence is zero only when the two beliefs match,
and it is not symmetric, so it is not a distance.
Notebook: Numerical Integration and Sampling
The energy of a signal is the area under its square, an
integral you can compute by slicing or by sampling.
The trapezoid rule's error on a smooth signal falls like
one over N squared: ten times more slices gives about a
hundred times less error.
Monte Carlo's error falls like one over the square root of
N: a hundred times more samples gives about ten times
less error.
On a log plot, error curves of the form N to a power are
straight lines, and the slope is the power.
Slicing wins for smooth functions in few dimensions,
while sampling wins as the dimension grows, because a
grid explodes and sampling does not.
surprise = log
​
​
2 p
1
H(p) = −
p log
​p,
CE(p, q) =
∑
2
−
p log
​
∑
2
D
​(p ∥q) =
KL
CE(p, q) −H(p)
E =
​x(t) dt
∫
0
T
2
```
