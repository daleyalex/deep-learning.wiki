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

## Why $\hat{y} - y$ Appears: Softmax + Cross-Entropy

### Setup

Consider the common classification setting with a softmax output layer and cross-entropy loss.

Let:

- $z$ denote the logits  
- $\hat{y} = \mathrm{softmax}(z)$ denote the predicted probabilities  
- $y$ denote the true label encoded as a one-hot vector  

Then the gradient of the loss with respect to the logits is:

$$
\frac{\partial \mathcal{L}}{\partial z} = \hat{y} - y
$$

This result is not a coincidence. It arises from an elegant cancellation between:
- the derivative of the softmax function, and
- the derivative of the cross-entropy loss.

The resulting gradient directly encodes how much each logit must change in order to correct the prediction.

---

## Backpropagation Through a Layer

For layer $l$, define:

$$
z^{(l)} = W^{(l)} a^{(l-1)} + b^{(l)}
$$

where:
- $a^{(l-1)}$ are the activations from the previous layer  
- $z^{(l)}$ is the pre-activation (logits for the final layer)  
- $a^{(l)} = g(z^{(l)})$ are the activations after applying the non-linear activation function $g$

---

### Step 1: Known Quantity from the Forward Pass

From the final layer (or from later layers in the network), we already have:

$$
\delta^{(l)} \equiv \frac{\partial \mathcal{L}}{\partial z^{(l)}}
$$

For the softmax + cross-entropy case, this simplifies to:

$$
\delta^{(l)} = \hat{y} - y
$$

---

### Step 2: Quantity Needed for Backpropagation

To propagate gradients to the previous layer, we need:

$$
\frac{\partial \mathcal{L}}{\partial a^{(l-1)}}
$$

since this term feeds directly into layer $l-1$.

---

### Step 3: Apply the Chain Rule

Using the chain rule:

$$
\frac{\partial \mathcal{L}}{\partial a^{(l-1)}} = \frac{\partial \mathcal{L}}{\partial z^{(l)}} \cdot \frac{\partial z^{(l)}}{\partial a^{(l-1)}}
$$

---

### Step 4: Compute Each Term

The first term is already known:

$$
\frac{\partial \mathcal{L}}{\partial z^{(l)}} = \delta^{(l)}
$$

From the forward equation:

$$
z^{(l)} = W^{(l)} a^{(l-1)} + b^{(l)}
$$

the Jacobian with respect to $a^{(l-1)}$ is:

$$
\frac{\partial z^{(l)}}{\partial a^{(l-1)}} = W^{(l)}
$$

Because gradients propagate backward, we use the transpose:

$$
\frac{\partial \mathcal{L}}{\partial a^{(l-1)}} = (W^{(l)})^{T} \delta^{(l)}
$$

---

## Deriving $\delta^{(l-1)}$

Recall that for layer $l-1$:

$$
a^{(l-1)} = g(z^{(l-1)})
$$

From the previous step in backpropagation:

$$
\frac{\partial \mathcal{L}}{\partial a^{(l-1)}} = (W^{(l)})^{T} \delta^{(l)}
$$

---

### Apply the Chain Rule

To obtain the gradient with respect to $z^{(l-1)}$:

$$
\frac{\partial \mathcal{L}}{\partial z^{(l-1)}} = \frac{\partial \mathcal{L}}{\partial a^{(l-1)}} \odot \frac{\partial a^{(l-1)}}{\partial z^{(l-1)}}
$$

where $\odot$ denotes element-wise (Hadamard) multiplication.

---

### Compute Each Term

The first term is already known:

$$
\frac{\partial \mathcal{L}}{\partial a^{(l-1)}} = (W^{(l)})^{T} \delta^{(l)}
$$

The second term is the derivative of the activation function:

$$
\frac{\partial a^{(l-1)}}{\partial z^{(l-1)}} = g'(z^{(l-1)})
$$

---

### Final Result

Combining both terms:

$$
\delta^{(l-1)} = \frac{\partial \mathcal{L}}{\partial z^{(l-1)}} = \left( (W^{(l)})^{T} \delta^{(l)} \right) \odot g'(z^{(l-1)})
$$
