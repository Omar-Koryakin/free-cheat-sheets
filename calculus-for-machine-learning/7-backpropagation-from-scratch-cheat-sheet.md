# 7 Backpropagation from scratch cheat sheet (Calculus for machine learning and AI)

Free cheat sheet by Omar Koryakin. PDF version: [7-backpropagation-from-scratch-cheat-sheet.pdf](7-backpropagation-from-scratch-cheat-sheet.pdf). Full course: [Calculus for Machine Learning & AI: Gradients to Diffusion](https://www.udemy.com/course/calculus-for-machine-learning-ai-gradients-to-diffusion/?referralCode=D9E7730D2961B6833489).

```text
Section 7: Backpropagation from scratch
Omar Koryakin
C A L C U L U S  F O R  M A C H I N E  L E A R N I N G  &  A I :  G R A D I E N T S  T O  D I F F U S I O N
Section 7: Backpropagation from scratch
Key ideas and formulas
A Tiny Network, Forward
A forward pass is a layer, a ReLU bend, a second layer
and a sigmoid, and each step feeds the next.
A hidden unit multiplies each input by its weight, adds
the products and adds its bias.
ReLU passes a positive number through and turns a
negative number into zero, which switches that unit off
for the row.
The sigmoid squeezes the output logit into a probability
between zero and one.
For a true label of one, the loss is minus the log of the
probability, so a low probability gives a large loss.
Backprop by Hand
The slope of the loss at the logit is the prediction minus
the truth, so a low probability for a true one gives a large
negative delta.
An output weight's gradient is delta times the hidden
number that feeds it.
Blame goes back through the weights, then through the
slope of the ReLU: one for a unit that was on, zero for a
unit that was off.
A first-layer weight's gradient is the blame at its unit
times the input it meets.
Every gradient has the shape of its parameter, and each
backward step reuses the one before it.
Build a Tiny Autograd Engine
An autograd engine records each operation's value and
a tiny local rule while the formula runs forward.
The backward walk starts at the final node with gradient
one and visits nodes in reverse order.
Each node hands its gradient to its parents through their
rules and adds it onto theirs.
A value used twice collects the sum of its two
contributions, which is why the update uses plus equals.
A nudged slope is the simple way to check an engine:
the two should agree to many decimals.
z = w
​x
​ +
1
1
w
​x
​ +
2
2
w
​x
​ +
3
3
b
h = max(0, z)
p =
​
1 + e−logit
1
L = −log(p)
δ = p −y
​ =
∂w
​2
∂L
δ h
g
​ =
z
(δ w
​) ⊙
2
1[z > 0]
g
​[i, j] =
W
​1
g
​[i] ⋅
z
x
​j
p.grad += rule(v.grad)

Section 7: Backpropagation from scratch
Omar Koryakin
Autograd in PyTorch and in TensorFlow
PyTorch and TensorFlow both record the forward pass
and replay it backward, adding contributions like our
engine.
In PyTorch you call loss.backward() and read .grad; in
TensorFlow you wrap the forward pass in a
GradientTape and call tape.gradient.
On the five o'clock row both libraries match the hand
gradients to about 1e-17.
PyTorch adds into .grad on every backward call, so zero
the gradients at the start of each step.
A TensorFlow tape is fresh for every forward pass, so it
does not accumulate across steps.
Vanishing and Exploding Gradients
Going backward, each layer multiplies the gradient by an
activation slope and by weights, so the first-layer
gradient is a product of many factors.
Many factors below one make the gradient vanish, and
many factors above one make it explode.
The sigmoid's slope is at most 0.25, so ten sigmoid
layers pass back less than one in a million at best.
A starting weight size that is a bit too large compounds
layer by layer and can blow the gradient up.
ReLU layers with a sensible starting size such as the He
rule keep the factors near one, so watch gradient size
per layer.
A Full Training Loop
One training step is: zero the gradients, forward pass,
loss, backward, optimiser step.
Mini-batches are small groups of rows inside an epoch,
and an epoch is one full pass over the training rows.
Zeroing after backward wipes the gradients before the
step, so the weights never move.
Held-out rows are never used for training, so their loss is
an honest check of the model.
A small gap between training and held-out loss is
healthy; a held-out loss that turns upward means
memorising.
0.25
≈
10
9.5 × 10−7
```
