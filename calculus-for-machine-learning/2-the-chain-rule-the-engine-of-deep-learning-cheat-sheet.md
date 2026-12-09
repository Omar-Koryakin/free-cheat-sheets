# 2 The chain rule, the engine of deep learning cheat sheet (Calculus for machine learning and AI)

Free cheat sheet by Omar Koryakin. PDF version: [2-the-chain-rule-the-engine-of-deep-learning-cheat-sheet.pdf](2-the-chain-rule-the-engine-of-deep-learning-cheat-sheet.pdf). Full course: [Calculus for Machine Learning & AI: Gradients to Diffusion](https://www.udemy.com/course/calculus-for-machine-learning-ai-gradients-to-diffusion/?referralCode=D9E7730D2961B6833489).

```text
Section 2: The chain rule, the engine of deep learning
Omar Koryakin
C A L C U L U S  F O R  M A C H I N E  L E A R N I N G  &  A I :  G R A D I E N T S  T O  D I F F U S I O N
Section 2: The chain rule, the engine of deep learning
Key ideas and formulas
Models Are Pipelines
A model is a pipeline: a row of small functions where
each one takes the answer of the one before it.
A pipeline is written as one nested expression and read
from the inside out, because the innermost function
meets the input first.
Imani's ride model is three machines: a scaler, a line and
a loss.
Skipping a stage, such as feeding raw temperature to a
line fitted on scaled temperature, gives a nonsense
answer from a good model.
The dials sit in a middle stage, and the loss at the end is
what we want to move, which is the question of the
whole section.
The Chain Rule: Multiply the Sensitivities
The slope of a chain is the product of the slopes of its
links, just as gear ratios multiply.
In symbols: the slope of y against x is the slope of y
against u times the slope of u against x.
Each link acts on the whole turn it receives, so slopes
multiply and never add.
For Imani's line, the slope of the loss against the weight
is the loss slope times the scaled input.
A negative slope means that raising the dial slightly
would lower the loss.
Long Chains and Branches
When a nudge reaches the output along two paths,
multiply the slopes along each path and then add the
two products.
The slope of a branch is the sum of its path products.
Count the roads to the output: there is one product to
add for each road.
Multiplying all the local slopes together is the usual
wrong turn, because multiplication runs only along a
single road.
A weight that reaches the loss through several units has
a slope that is a sum over all those paths.
Activation Functions and Their Slopes
An activation function turns the signal coming into a unit
into the signal going out, and its slope decides how
much of a nudge passes back.
The sigmoid's slope is largest at zero, where it is one
quarter, and nearly flat far from zero.
A ReLU passes a nudge at full size for positive inputs
and blocks it completely for negative ones.
The GELU is a smooth ReLU whose slope overshoots
one a little and is slightly negative just below zero.
Chains of sigmoids shrink a nudge at every step, which
is why very deep sigmoid networks were hard to train.
y = f
​(f
​(f
​(x)))
3
2
1
​ =
dx
dy
​ ⋅
du
dy
​
dx
du
​ =
dx
dy
a
​a
​ +
1
2
b
​b
​
1 2
σ (z) =
′
σ(z) (1 −σ(z))

Section 2: The chain rule, the engine of deep learning
Omar Koryakin
Computation Graphs: Values Forward, Gradients
Back
Any formula is a graph of small operations: values run
forward through it, and gradients run backward.
At every box, the gradient going back is the gradient
arriving from the right times that box's own local slope.
An input reaches the output through several boxes, so
its gradient is the product of the local slopes along the
route.
When an input reaches the output by two routes, add
the route products.
A deep learning library records the graph while the
model runs forward, then walks it backward to get every
gradient.
Notebook: The Chain Rule by Hand and by Code
To check a derivative, work it out by hand with the chain
rule, then nudge the input in code and compare the two
slopes.
The hand derivative of a pipeline is the product of the
local slopes along it.
A gap near the rounding error means the two slopes
agree, and a large gap means a factor was dropped or
misused.
A hand derivative, a nudged slope and a graph that
lights back should all give the same number.
The same check works on a real model, such as Imani's
dock classifier.
g
​ =
box
g
​ ×
right
local slope
​ =
dx
ds
3 ⋅2a ⋅
​ ⋅
10
1
(1 −s )
2
```
