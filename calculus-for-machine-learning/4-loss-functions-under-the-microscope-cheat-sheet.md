# 4 Loss functions under the microscope cheat sheet (Calculus for machine learning and AI)

Free cheat sheet by Omar Koryakin. PDF version: [4-loss-functions-under-the-microscope-cheat-sheet.pdf](4-loss-functions-under-the-microscope-cheat-sheet.pdf). Full course: [Calculus for Machine Learning & AI: Gradients to Diffusion](https://www.udemy.com/course/calculus-for-machine-learning-ai-gradients-to-diffusion/?referralCode=D9E7730D2961B6833489).

```text
Section 4: Loss functions under the microscope
Omar Koryakin
C A L C U L U S  F O R  M A C H I N E  L E A R N I N G  &  A I :  G R A D I E N T S  T O  D I F F U S I O N
Section 4: Loss functions under the microscope
Key ideas and formulas
What a Loss Measures
A loss is one number built from every miss, and it says
how wrong a model is.
For a line, square each miss, add them up and divide by
the number of rows.
Squaring stops a miss above from cancelling a miss
below, and it makes a big miss count far more.
The lower loss is the better line, but only when both are
scored on the same rows.
Squared Error and Its Gradient
The gradient of squared error tells each dial how the
loss leans on it: positive means turn it down, negative
means turn it up.
For a line, the push on w is two times the average of
miss times x.
The push on b is two times the average miss.
The gradient points uphill, so a training step moves each
dial against its sign.
Probabilities and Likelihood
For a rainy day the chance given to what happened is p,
and for a dry day it is one minus p.
The likelihood of a run of events is the product of the
chance given to each one.
A higher likelihood means the model made what
happened more likely, so a higher likelihood is a better
model.
A product of many chances is always tiny, which is a
problem the logarithm will solve.
Why Logs: Surprise and Cross-Entropy
Surprise is minus the log of the chance: small for likely
events, large for unlikely ones.
The log of a product is the sum of the logs, so a product
of chances becomes a sum of surprises.
The average surprise of a model on its data is the cross-
entropy, a loss where lower is better.
Bits use the log base two and nats use the natural log,
so quote which one a number is in.
L(w, b) =
​
​(
​
​ −
n
1
i
∑y^i
y
​)
i
2
​ =
∂w
∂L
​
​miss
​x
​
n
2
i
∑
i
i
​ =
∂b
∂L
​
​miss
​
n
2
i
∑
i
L =
​p
​(1 −
i
∏
i
y
​i
p
​)
i
1−y
​i
s = −log
​p
2

Section 4: Loss functions under the microscope
Omar Koryakin
Logistic Regression: Prediction Minus Truth
A logistic model scores the inputs with z, squashes z
into a chance with the sigmoid, and is graded by the
cross-entropy.
The slope of the sigmoid is p times one minus p, which
cancels against the slope of the log loss.
The gradient of the loss with respect to the score is the
prediction minus the truth.
Each weight's push is that error times its input, and the
bias's push is the error itself.
Softmax for Many Classes
Softmax turns raw scores into chances: exponentiate
each score, then divide by the total.
The loss is minus the log of the chance given to the
word that was really typed.
The gradient for every score is its probability minus the
truth, which is one for the right class and zero for the
rest.
Only the differences between scores matter, so
subtracting the biggest score changes nothing.
​ =
∂z
∂L
p −y
​ =
∂w
∂L
(p −y) x,
​ =
∂b
∂L
p −y
p
​ =
k
​
​e
∑j
z
​j
ez
​k
​ =
∂z
​k
∂L
p
​ −
k
y
​k
```
