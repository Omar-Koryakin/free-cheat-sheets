# 3 Many knobs - partial derivatives and the gradient cheat sheet (Calculus for machine learning and AI)

Free cheat sheet by Omar Koryakin. PDF version: [3-many-knobs-partial-derivatives-and-the-gradient-cheat-sheet.pdf](3-many-knobs-partial-derivatives-and-the-gradient-cheat-sheet.pdf). Full course: [Calculus for Machine Learning & AI: Gradients to Diffusion](https://www.udemy.com/course/calculus-for-machine-learning-ai-gradients-to-diffusion/?referralCode=D9E7730D2961B6833489).

```text
Section 3: Many knobs: partial derivatives and the gradient
Omar Koryakin
C A L C U L U S  F O R  M A C H I N E  L E A R N I N G  &  A I :  G R A D I E N T S  T O  D I F F U S I O N
Section 3: Many knobs: partial derivatives and the gradient
Key ideas and formulas
Functions of Many Inputs
A function with two inputs is a surface: each pair of
inputs is a spot on the floor and the answer is the height
above it.
To read a surface, find the spot for the two inputs and
read the height there.
Imani's loss is a function of two inputs, the dials w and b,
so it is a surface too.
The order of the inputs matters: the comfort at 18
degrees and 55 percent is not the comfort at 55 and 18.
A surface is what a function does with every pair of
inputs, not the measured data.
Contour Maps: Reading Height on Paper
A contour ring joins every spot that has the same height,
so walking along a ring never climbs or descends.
Rings are drawn at equal steps of height, so rings
crossed times the ring step gives the climb.
Rings packed close together mean steep ground and
rings spread apart mean gentle ground.
A spot between two rings has the height of the lower
ring plus a fraction of one step.
The loss block of a model flattens into rings too: each
ring is a set of dial settings with the same loss.
Partial Derivatives: One Knob at a Time
A partial derivative is the slope when one input moves
and every other input is held still.
Geometrically it is the slope of the tangent to one slice
of the surface, cut by a plane through the point.
The sign of a partial says whether turning that knob up
raises or lowers the result; the size says how strongly.
To find one partial, treat the other inputs as plain
numbers.
A partial depends on where all the knobs sit, so it must
be recomputed at each new setting.
The Gradient: One Arrow That Points Uphill
The gradient is the list of all the partial derivatives,
written as a vector.
The gradient points in the direction where the function
rises fastest, uphill.
Its length is the steepness in that best direction: square
the partials, add, take the square root.
The gradient always crosses the contour rings at a right
angle.
At a flat spot such as a summit, the gradient shrinks to
zero.
L(w, b)
steepness ≈
​
ring gap
ring step
​ =
∂h
∂T
​
(h + c)2
45 c
∇f =
​
[∂f/∂x
∂f/∂y]
∥∇f∥=
​
(∂f/∂x) + (∂f/∂y)
2
2

Section 3: Many knobs: partial derivatives and the gradient
Omar Koryakin
Steepest Descent and Any Other Direction
The slope in a direction is the gradient's length times the
cosine of the angle from the gradient.
The slope is largest along the gradient and zero across
it, where you walk along a contour ring.
The steepest way down is minus the gradient, and its
slope is minus the gradient's length.
The angle must be measured from the gradient, not from
east or north.
Training moves the dials against the gradient because
that lowers the loss fastest.
Notebook: Gradients with NumPy and a Gradient
Check
The gradient of a line's loss has two parts: the partial for
w and the partial for b, each a mean of the misses.
A gradient check estimates each partial by nudging the
dial a tiny step up and down and dividing the change in
loss by the width.
The relative error is the length of the difference over the
length of the sum, so it measures the gap whatever the
size.
A relative error far below one in a million passes; a large
one, such as one third, means a bug like a missing factor
of two.
A wrong gradient does not crash a model, it only trains it
badly, which is why the check is worth one line.
s(θ) = ∥∇f∥cos θ
​ =
∂w
∂L
2 mean(miss ⋅z),
​ =
∂b
∂L
2 mean(miss)
rel =
​
∥a + b∥
∥a −b∥
```
