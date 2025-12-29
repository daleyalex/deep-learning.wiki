## Activation Functions

Activation functions are what make neural networks **non-linear**.

Without activation functions, a neural network—no matter how deep—would collapse into a single linear transformation. Activation functions prevent this collapse and allow networks to model complex patterns in data.

---

### Where Activation Functions Appear

In each layer, the network first computes a linear transformation:
$$\[z^{(l)} = W^{(l)} a^{(l-1)} + b^{(l)}\]
$$

An activation function \( g(\cdot) \) is then applied element-wise:

$$\[a^{(l)} = g\!\left(z^{(l)}\right)\]
$$

This step is what gives neural networks their expressive power.

---

### Why Non-Linearity Is Essential

If the activation function \( g \) were linear, the composition of layers would reduce to:

$$\[f(x) = W x + b\]
$$

regardless of how many layers the network has.

Non-linear activation functions allow the network to:
- Bend decision boundaries
- Create disconnected regions in the input space
- Model non-linearly separable data

---

### Common Activation Functions

#### Sigmoid

$$\[\sigma(z) = \frac{1}{1 + e^{-z}}\]
$$

- Outputs values in $$\( (0, 1) \)$$
- Historically used for probabilities
- Suffers from vanishing gradients for large $$\( |z| \)$$

Used today mainly for:
- Binary classification outputs
- Gating mechanisms (e.g., LSTMs)

---

#### Tanh

$$\[
\tanh(z) = \frac{e^z - e^{-z}}{e^z + e^{-z}}
\]
$$

- Outputs values in $$\( (-1, 1) \)$$
- Zero-centered
- Still suffers from vanishing gradients

---

#### ReLU (Rectified Linear Unit)

$$\[
\mathrm{ReLU}(z) = \max(0, z)
\]
$$

- Simple and computationally efficient
- Enables deep networks to train effectively
- Can suffer from the “dying ReLU” problem

ReLU is the default choice in most modern deep networks.

---

#### Variants of ReLU

- **Leaky ReLU**: allows a small slope for $$\( z < 0 \)$$
- **GELU**: smooth activation commonly used in Transformers

$$\[
\mathrm{GELU}(z) = z \cdot \Phi(z)
\]
$$

where $$\( \Phi(z) \)$$ is the standard normal cumulative distribution function.

---

### Activation Functions and Gradients

During backpropagation, gradients flow through activation functions via their derivatives:

$$\[
\frac{\partial a^{(l)}}{\partial z^{(l)}} = g'\!\left(z^{(l)}\right)
\]$$

Activation functions therefore directly affect:
- Gradient magnitude
- Training stability
- Convergence speed

---

### Choosing an Activation Function

A practical rule of thumb:

- **Hidden layers** → ReLU or GELU  
- **Binary output layer** → Sigmoid  
- **Multi-class output layer** → Softmax  
- **Sequence models** → GELU or Tanh (with care)

