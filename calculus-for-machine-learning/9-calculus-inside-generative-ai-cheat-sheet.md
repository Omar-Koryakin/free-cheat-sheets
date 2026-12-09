# 9 Calculus inside generative AI cheat sheet (Calculus for machine learning and AI)

Free cheat sheet by Omar Koryakin. PDF version: [9-calculus-inside-generative-ai-cheat-sheet.pdf](9-calculus-inside-generative-ai-cheat-sheet.pdf). Full course: [Calculus for Machine Learning & AI: Gradients to Diffusion](https://www.udemy.com/course/calculus-for-machine-learning-ai-gradients-to-diffusion/?referralCode=D9E7730D2961B6833489).

```text
Section 9: Calculus inside generative AI
Omar Koryakin
C A L C U L U S  F O R  M A C H I N E  L E A R N I N G  &  A I :  G R A D I E N T S  T O  D I F F U S I O N
Section 9: Calculus inside generative AI
Key ideas and formulas
Embeddings and the Gradient of Similarity
An embedding is a short list of numbers that gives a
song, a word or a photo a position.
The gradient of a dot product with respect to one vector
is the other vector.
Under softmax, the gradient on A is prediction minus
truth, weighting each candidate's vector.
A training step goes against the gradient: it pulls A
toward the song that was played and pushes it from the
others.
A bigger dot product is not always a better match, so
embeddings are often compared by their angle, the
cosine.
Attention and Its Gradients
Attention weights are a softmax over query dot key
scores, and the output is the weighted sum of the
values.
The gradient at a value is its weight times the gradient
arriving at the output.
The gradient at a score is its weight times how far its
value sits from the weighted average, measured along g.
The score gradients of one row always add to zero,
because the weights add to one.
Dividing the scores by the square root of the key size
keeps rows soft, because a saturated one-hot row
passes almost no gradient.
Residual Paths: Gradient Highways
A residual block adds its input back to its output, so the
input is carried straight across.
Its Jacobian is the identity plus the branch's Jacobian,
so the backward signal always keeps a path of gain one.
In a plain stack each block multiplies the gradient by a
gain below one, so the first layers get almost nothing.
A nearly flat branch costs a residual block nothing,
because the identity part still passes the gradient
through.
A skip connection keeps gradients alive but does not
make the branch useful; it still has to learn.
∇
​(A ⋅
A
B) = B
∇
​L =
A
​(p
​ −
j
∑
j
y
​) E
​
j
j
​ =
∂v
​j
∂L
w
​g
j
​ =
∂s
​j
∂L
w
​(v
​ −
j
j
o) ⋅g
​
​ =
j
∑∂s
​j
∂L
0
y = x + F(x)
​ =
∂x
∂y
I +
​
∂x
∂F

Section 9: Calculus inside generative AI
Omar Koryakin
Gradients Through Randomness
A gradient cannot pass through a random draw made
inside a node, because the draw is not a formula in the
knobs.
Reparameterize: write the draw as mu plus sigma times
epsilon, with epsilon drawn outside the graph.
With epsilon fixed, the slope of z is one for mu and
epsilon for sigma.
Averaging the gradient over many draws of epsilon
estimates the gradient of the expected loss.
The reparameterized estimate scatters much less than
the older score function estimate, so training steps are
steadier.
Diffusion: Following the Gradient of Log Density
The score is the gradient of the log density with respect
to the data point, an arrow toward where the density
rises fastest.
It is a gradient with respect to the data, not with respect
to the model's weights.
The score is learned separately for each noise level: soft
arrows at high noise, sharp arrows at low noise.
Sampling starts from pure noise and repeats a step
along the score plus a small random kick, from loud
levels to quiet ones.
In practice the model predicts the added noise, and the
score is that prediction scaled by minus one over the
noise level.
Fine-Tuning with Low-Rank Updates
A low-rank update freezes W and adds the product of
two thin tables: B with d rows and r columns, A with r
rows and k columns.
The frozen W gets no gradient; B gets G times A
transposed and A gets B transposed times G.
B starts at zero, so on the first step only B receives a
gradient and the update begins as a change of zero.
The trained numbers fall from d times k to r times d plus
k, a small share of the layer.
The rank must be large enough to hold the change the
new task needs, or the loss stalls.
z = μ + σ ε
​ =
∂μ
∂z
1,
​ =
∂σ
∂z
ε
s(x) = ∇
​log p(x)
x
s
​(x) ≈
σ
−
​
σ
(x, σ)
ε^
W =
′
W + B A
​ =
∂B
∂L
G A ,
​ =
⊤
∂A
∂L
B G
⊤
d k →r (d + k)
```
