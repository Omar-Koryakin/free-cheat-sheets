# 10 Capstone - debug training with calculus cheat sheet (Calculus for machine learning and AI)

Free cheat sheet by Omar Koryakin. PDF version: [10-capstone-debug-training-with-calculus-cheat-sheet.pdf](10-capstone-debug-training-with-calculus-cheat-sheet.pdf). Full course: [Calculus for Machine Learning & AI: Gradients to Diffusion](https://www.udemy.com/course/calculus-for-machine-learning-ai-gradients-to-diffusion/?referralCode=D9E7730D2961B6833489).

```text
Section 10: Capstone: debug training with calculus
Omar Koryakin
C A L C U L U S  F O R  M A C H I N E  L E A R N I N G  &  A I :  G R A D I E N T S  T O  D I F F U S I O N
Section 10: Capstone: debug training with calculus
Key ideas and formulas
Capstone: Build and Train the Dock Model
A healthy baseline is three readings from one good run:
the loss curve, the gradient size of each layer and the
held-out score.
In a healthy run the loss falls fast and then flattens, and
both layers keep gradients of a similar size.
Held-out hours are never used for learning, so their loss
tells you whether the model understood the pattern.
A small gap between training loss and held-out loss is
normal and healthy; a gap that keeps widening is the
warning.
Most debugging is comparing a broken run with a saved
good one.
Read the Gradients Like a Dashboard
A layer's gradient size is the length of its gradient arrow,
found by squaring every number, adding them and
taking the square root.
The update ratio compares the size of a step with the
size of the layer it changes.
In a healthy run both layers keep gradients of a similar
size, and the update ratios stay at a few hundredths.
A needle past the too-big notch means the layer is
pushed too hard; a needle in the dim zone means it has
almost no signal.
Each layer has its own dial, because the other layer is
what shows which one is off.
Broken Run 1: The Learning Rate
A learning rate that is too big makes the loss leap up and
stay jagged, with huge update ratios.
A learning rate that is too small gives a smooth, shallow
curve and update ratios close to zero.
The update ratio grows with the learning rate, because
each step is the rate times the gradient.
A quick test: if the loss ends higher than it started, the
steps are too large; if it barely moves, they are too small.
The first fix is to move the rate by a factor of ten in the
other direction and watch the first few dozen steps.
Broken Run 2: Dead Units and Vanishing Gradients
A ReLU unit whose total is negative on every input
outputs zero and has a slope of zero, so its gradient is
exactly zero.
With no gradient the unit's weights never change, so a
dead unit cannot recover by training alone.
A gradient row of all zeros and a held-out score that falls
behind the healthy run are the fingerprints of dead units.
A leaky ReLU keeps a small slope for negative inputs, so
the gradient is tiny but not zero and the unit can come
back.
Counting the hidden units that output zero on every
input is a one-line check for dead units.
∥g∥=
​
​g
​
∑i
i
2
r =
​
∥w∥
η ∥g∥
r =
​
∥w∥
η ∥g∥
z < 0 ⇒
​ =
dz
da
0

Section 10: Capstone: debug training with calculus
Omar Koryakin
Broken Run 3: Exploding Gradients and Clipping
An exploding gradient arrives all at once, often from one
bad batch, and sends a needle far past the too-big
notch.
Clipping multiplies every part of the gradient by the
threshold over its length, when the length is above the
threshold.
Because every part is scaled by the same factor,
clipping keeps the direction and shrinks only the step.
After clipping, the length of the gradient equals the
threshold, and a gradient under the threshold is left
alone.
Clipping is safe to leave on: it does nothing in a healthy
run and protects the model in a bad moment.
Your Calculus Map for AI, and Where Next
Every training question is a path on one map: loss, chain
rule, gradient and step, with checks beside them.
Each symptom has a starting dot: a jumping loss starts
at the step, a zero gradient at backprop, a norm spike at
the gradient.
A network started with every weight at zero gives every
hidden unit the same output, so only the output bias
learns.
The fix for a zero-start network is to begin from small
random weights, which let the gradient tell the units
apart.
Keep a saved healthy run beside every project, because
most debugging is comparing.
g =
′
​ g
∥g∥
τ
```
