# 6 Jacobians - calculus for whole layers cheat sheet (Calculus for machine learning and AI)

Free cheat sheet by Omar Koryakin. PDF version: [6-jacobians-calculus-for-whole-layers-cheat-sheet.pdf](6-jacobians-calculus-for-whole-layers-cheat-sheet.pdf). Full course: [Calculus for Machine Learning & AI: Gradients to Diffusion](https://www.udemy.com/course/calculus-for-machine-learning-ai-gradients-to-diffusion/?referralCode=D9E7730D2961B6833489).

```text
Section 6: Jacobians: calculus for whole layers
Omar Koryakin
C A L C U L U S  F O R  M A C H I N E  L E A R N I N G  &  A I :  G R A D I E N T S  T O  D I F F U S I O N
Section 6: Jacobians: calculus for whole layers
Key ideas and formulas
Vector In, Vector Out
A vector-valued function takes a list of numbers in and
returns a list of numbers out.
Its output is an ordered pair, so every output must be
worked out from all the inputs and kept in order.
You can picture such a function as a grid on an input
sheet carried onto an output sheet, where it bends.
One layer of a neural network is a vector-valued
function: Greenwheel's first layer maps three numbers to
four.
The Jacobian: A Table of Slopes
The Jacobian is a table of partial slopes: one row for
each output, one column for each input.
Its shape is the number of outputs by the number of
inputs, so say outputs first.
Near a point, the Jacobian times a small nudge predicts
the change in the outputs.
A negative entry means that output falls when that input
rises.
The Linear Layer and the Shape Rule
A gradient always has the shape of the thing it updates.
For a linear layer the gradient of the weights is delta
times the input transposed, summed over every row of
the batch.
The gradient for one row's inputs is the weights
transposed times delta, and it has the shape of the row.
The batch size shows up in X, the output and their
gradients, but never in the shape of W or its gradient.
A zero in delta means that ReLU unit was off for that
row, so it passes no gradient back.
Vector-Jacobian Products: Why Backprop Is Cheap
Backprop never builds a Jacobian: it pushes one row
vector back through each layer's small rule.
A row vector times a Jacobian is a vector-Jacobian
product, and its cost is far below multiplying full tables.
Multiplying from the output backwards keeps every
product as a vector times a table, never a table times a
table.
A ReLU's Jacobian is diagonal, so pushing a vector
through it is an element-by-element product with ones
and zeros.
On Greenwheel's network the push costs twenty
multiplications against sixty, and the saving grows with
layer width.
J
​ =
ij
​
∂x
​j
∂f
​i
Δf ≈J Δx
​ =
∂W
∂L
​δ
​x
​
i
∑
i
i
⊤
​ =
∂x
∂L
W δ
⊤
v J
⊤

Section 6: Jacobians: calculus for whole layers
Omar Koryakin
The Hessian: Curvature in Many Directions
The Hessian is the symmetric table of second slopes:
one row and one column for each input.
Its eigenvalues are the curvatures along the surface's
own directions; the diagonal entries alone are not.
The condition number, largest over smallest eigenvalue,
measures how stretched a valley is.
On a quadratic, gradient descent is stable only when the
learning rate is below two over the largest eigenvalue.
A real model's Hessian has the square of the number of
weights as entries, so training never builds it.
Notebook: Jacobians and Shapes in PyTorch
Read shapes before values: print the shape of the input,
every parameter and every gradient.
A gradient has exactly the shape of the parameter it
updates, so a mismatch means a bug upstream.
The Jacobian of a linear layer for one row is the weight
matrix itself.
A shape error such as multiplying an eight by three
batch by a four by three weight comes from disagreeing
inner sizes.
Agreeing shapes can still hide a bug, so check gradients
and meaning as well.
H
​ =
ij
​
∂x
​∂x
​
i
j
∂f
2
η <
​
λ
​
max
2
```
