## Representation and Partitioning

At its core, a neural network learns a **representation** of the input that makes the desired output easy to compute.

### Representation

A *representation* is the way the input data is encoded inside the network.

Given an input \( x \), a neural network applies a sequence of transformations across layers:

$$\[x \;\rightarrow\; a^{(1)} \;\rightarrow\; a^{(2)} \;\rightarrow\; \dots \;\rightarrow\; a^{(L)}\]
$$
where $$\( a^{(l)} \)$$ denotes the activations (representation) at layer $$\( l \)$$.

Each layer computes:
$$\[z^{(l)} = W^{(l)} a^{(l-1)} + b^{(l)}, \qquad a^{(l)} = g\!\left(z^{(l)}\right),\]
$$
where $$\( g(\cdot) \)$$ is a non-linear activation function.

As depth increases, representations become more abstract:
- Early layers capture low-level structure.
- Intermediate layers capture higher-level patterns.
- Final layers capture task-relevant concepts.

---

### Partitioning the Input Space

A neural network does not memorize individual inputs.  
Instead, it **partitions the input space** into regions and assigns outputs to those regions.

Formally, the input space $$\( \mathcal{X} \)$$ is divided into subsets:

$$\[\mathcal{X} = \bigcup_i \mathcal{R}_i,\]$$
such that for all \( x \in \mathcal{R}_i \), the network produces similar outputs.

Each neuron contributes a decision boundary of the form:
$$\[W^{(l)} a^{(l-1)} + b^{(l)} = 0,\]
$$
which defines a hyperplane in the representation space.

---

### Why Depth Matters

Each layer **re-partitions** the space produced by the previous layer.

Instead of partitioning the raw input space directly, the network partitions a transformed space:
$$\[\mathcal{X}\;\xrightarrow{\;f^{(1)}\;}\;\mathcal{H}_1\;\xrightarrow{\;f^{(2)}\;}\;\mathcal{H}_2\;\xrightarrow{\;\dots\;}\mathcal{H}_L\]
$$

This composition allows complex decision boundaries to emerge from simple ones.

---

### Role of Non-Linearity

If the activation function $$\( g \)$$ is linear, then the entire network collapses into a single linear transformation:
$$\[f(x) = W x + b.\]
$$
Non-linear activation functions prevent this collapse and allow the network to:
- Bend decision boundaries
- Create disconnected regions
- Model non-linearly separable data

---

### Summary

- **Representation** determines what information is preserved.
- **Partitioning** determines how the input space is divided.
- **Depth** enables progressive refinement.
- **Non-linearity** makes complex partitioning possible.

\[
\text{Deep learning works by transforming inputs into representations where simple decisions suffice.}
\]