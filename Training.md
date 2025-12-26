Training adjusts the model’s parameters to reduce the loss, a numerical measure of how far the model’s predictions are from the correct outputs.

During training, each layer in a neural network computes a weighted sum of its inputs and applies an activation function. The resulting activations are passed to the next layer.

Activation functions introduce non-linearity, allowing the network to represent complex functions that go beyond simple linear mappings. This non-linearity is what enables neural networks to model variation and structure in data, making learning possible across multiple layers.

A neural network represents a parameterized function that partitions the input space into regions and assigns outputs to those regions. Because many real-world input–output relationships cannot be represented by a single linear partition, the network must be able to create non-linear decision boundaries. Non-linear activation functions are what make this possible.

Each layer progressively identifies useful structure in the input and uses it to refine the partitioning of the input space. The final layer maps this transformed representation to the target output.

Each layer has weights and biases that are learned so as to produce progressively more useful representations of the input, in a way that reduces the loss at the final output layer.

Training is an iterative process in which the model repeatedly adjusts its parameters to make predictions closer to the labels, as measured by a loss function, by minimizing that loss.

In each training iteration, the loss is computed at the output, and backpropagation is used to determine how much each parameter (weight and bias) contributed to that loss, layer by layer.

Backpropagation answers the question:  
*How responsible was each parameter in the network for the final error?*

It begins by computing the gradient of the loss with respect to the parameters of the final layer, measuring how much that layer’s weights and biases contributed to the loss.

Formally, backpropagation begins by computing the gradients of the loss with respect to the parameters of the final layer:

$$
\frac{\partial \mathcal{L}}{\partial W^{(L)}}
\quad \text{and} \quad
\frac{\partial \mathcal{L}}{\partial b^{(L)}}.
$$

Backpropagation always starts by computing the gradient of the loss with respect to the pre-activation of the output layer,

$$
\frac{\partial \mathcal{L}}{\partial z},
$$

and then applies the chain rule to propagate gradients backward through earlier layers and their associated weights.

Conceptually, backpropagation starts by answering the question:  
*How wrong was the prediction?*

This “how wrong” signal is exactly what

$$
\frac{\partial \mathcal{L}}{\partial z}
$$

captures at the final layer.

For many common model and loss function combinations, this error signal simplifies to a particularly elegant form.
Why 
$$
𝑦
^
−
𝑦
y
^	​

−y$$ Appears: Softmax + Cross-Entropy
Setup

Consider the common classification setting with a softmax output layer and cross-entropy loss.

Let:

𝑧
z denote the logits

𝑦
^
=
s
o
f
t
m
a
x
(
𝑧
)
y
^
	​

=softmax(z) denote the predicted probabilities

𝑦
y denote the true label encoded as a one-hot vector

Then the gradient of the loss with respect to the logits is:

∂
𝐿
∂
𝑧
=
𝑦
^
−
𝑦
∂z
∂L
	​

=
y
^
	​

−y
	​


This result is not a coincidence. It arises from an elegant cancellation between:

the derivative of the softmax function, and

the derivative of the cross-entropy loss.

The resulting gradient directly encodes how much each logit must change in order to correct the prediction.

Backpropagation Through a Layer

For layer 
𝑙
l, define:

𝑧
(
𝑙
)
=
𝑊
(
𝑙
)
𝑎
(
𝑙
−
1
)
+
𝑏
(
𝑙
)
,
z
(l)
=W
(l)
a
(l−1)
+b
(l)
,

where:

𝑎
(
𝑙
−
1
)
a
(l−1)
 are the activations from the previous layer

𝑧
(
𝑙
)
z
(l)
 is the pre-activation (logits for the final layer)

𝑎
(
𝑙
)
=
𝑔
(
𝑧
(
𝑙
)
)
a
(l)
=g(z
(l)
) are the activations after applying the non-linear activation function 
𝑔
g

Step 1: Known Quantity from the Forward Pass

From the final layer (or from later layers in the network), we already have:

𝛿
(
𝑙
)
≡
∂
𝐿
∂
𝑧
(
𝑙
)
.
δ
(l)
≡
∂z
(l)
∂L
	​

.

For the softmax + cross-entropy case, this simplifies to:

𝛿
(
𝑙
)
=
𝑦
^
−
𝑦
.
δ
(l)
=
y
^
	​

−y.
Step 2: Quantity Needed for Backpropagation

To propagate gradients to the previous layer, we need:

∂
𝐿
∂
𝑎
(
𝑙
−
1
)
,
∂a
(l−1)
∂L
	​

,

since this term feeds directly into layer 
𝑙
−
1
l−1.

Step 3: Apply the Chain Rule

Using the chain rule:

∂
𝐿
∂
𝑎
(
𝑙
−
1
)
=
∂
𝐿
∂
𝑧
(
𝑙
)
⋅
∂
𝑧
(
𝑙
)
∂
𝑎
(
𝑙
−
1
)
.
∂a
(l−1)
∂L
	​

=
∂z
(l)
∂L
	​

⋅
∂a
(l−1)
∂z
(l)
	​

.
Step 4: Compute Each Term

The first term is already known:

∂
𝐿
∂
𝑧
(
𝑙
)
=
𝛿
(
𝑙
)
.
∂z
(l)
∂L
	​

=δ
(l)
.

From the forward equation:

𝑧
(
𝑙
)
=
𝑊
(
𝑙
)
𝑎
(
𝑙
−
1
)
+
𝑏
(
𝑙
)
,
z
(l)
=W
(l)
a
(l−1)
+b
(l)
,

the Jacobian with respect to 
𝑎
(
𝑙
−
1
)
a
(l−1)
 is:

∂
𝑧
(
𝑙
)
∂
𝑎
(
𝑙
−
1
)
=
𝑊
(
𝑙
)
.
∂a
(l−1)
∂z
(l)
	​

=W
(l)
.

Because gradients propagate backward, we use the transpose:

∂
𝐿
∂
𝑎
(
𝑙
−
1
)
=
(
𝑊
(
𝑙
)
)
𝑇
𝛿
(
𝑙
)
∂a
(l−1)
∂L
	​

=(W
(l)
)
T
δ
(l)
	​

Deriving 
𝛿
(
𝑙
−
1
)
=
∂
𝐿
∂
𝑧
(
𝑙
−
1
)
δ
(l−1)
=
∂z
(l−1)
∂L
	​


Recall that for layer 
𝑙
−
1
l−1:

𝑎
(
𝑙
−
1
)
=
𝑔
 ⁣
(
𝑧
(
𝑙
−
1
)
)
,
a
(l−1)
=g(z
(l−1)
),

where 
𝑔
(
⋅
)
g(⋅) is the activation function.

From the previous step in backpropagation, we already have:

∂
𝐿
∂
𝑎
(
𝑙
−
1
)
=
(
𝑊
(
𝑙
)
)
𝑇
𝛿
(
𝑙
)
.
∂a
(l−1)
∂L
	​

=(W
(l)
)
T
δ
(l)
.
Apply the Chain Rule

To obtain the gradient with respect to 
𝑧
(
𝑙
−
1
)
z
(l−1)
, we apply the chain rule:

∂
𝐿
∂
𝑧
(
𝑙
−
1
)
=
∂
𝐿
∂
𝑎
(
𝑙
−
1
)
⊙
∂
𝑎
(
𝑙
−
1
)
∂
𝑧
(
𝑙
−
1
)
,
∂z
(l−1)
∂L
	​

=
∂a
(l−1)
∂L
	​

⊙
∂z
(l−1)
∂a
(l−1)
	​

,

where 
⊙
⊙ denotes element-wise (Hadamard) multiplication.

Compute Each Term

The first term is already known:

∂
𝐿
∂
𝑎
(
𝑙
−
1
)
=
(
𝑊
(
𝑙
)
)
𝑇
𝛿
(
𝑙
)
.
∂a
(l−1)
∂L
	​

=(W
(l)
)
T
δ
(l)
.

The second term is the derivative of the activation function:

∂
𝑎
(
𝑙
−
1
)
∂
𝑧
(
𝑙
−
1
)
=
𝑔
′
 ⁣
(
𝑧
(
𝑙
−
1
)
)
.
∂z
(l−1)
∂a
(l−1)
	​

=g
′
(z
(l−1)
).
Final Result

Combining both terms:

𝛿
(
𝑙
−
1
)
=
∂
𝐿
∂
𝑧
(
𝑙
−
1
)
=
(
(
𝑊
(
𝑙
)
)
𝑇
𝛿
(
𝑙
)
)
⊙
𝑔
′
 ⁣
(
𝑧
(
𝑙
−
1
)
)
δ
(l−1)
=
∂z
(l−1)
∂L
	​

=((W
(l)
)
T
δ
(l)
)⊙g
′
(z
(l−1)
)
	​

