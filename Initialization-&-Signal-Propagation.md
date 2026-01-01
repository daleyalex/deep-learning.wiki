## Initialization & Signal Propagation

Before a neural network can learn anything meaningful, information must be able to **flow forward** through the network and **flow backward** during training.  
Initialization determines whether this signal propagation is stable or breaks down.

---

### Why Random Initialization Matters

If all weights in a network were initialized to the same value, every neuron in a layer would compute the same output and receive the same gradient.

This symmetry means:
- Neurons cannot specialize
- All neurons learn the same features
- The network effectively behaves like a much smaller model

Random initialization breaks this symmetry by ensuring different neurons start with slightly different parameters, allowing them to learn different features.

---

### Signal Propagation Through Layers

Each layer applies a linear transformation followed by a non-linearity.

As inputs pass through many layers:
- Activations can grow larger and larger
- Or shrink toward zero

If this growth or shrinkage is uncontrolled, learning becomes unstable.

This problem exists **before** we consider optimizers like Adam or RMSProp.

---

### Vanishing Gradients

Vanishing gradients occur when signals shrink as they move backward through the network.

Consequences:
- Early layers learn extremely slowly
- Deeper networks become difficult to train
- Learning appears to “stall”

This commonly happens when:
- Activations saturate (e.g., sigmoid or tanh)
- Weights are initialized too small

---

### Exploding Gradients

Exploding gradients occur when signals grow rapidly as they move backward.

Consequences:
- Large, unstable parameter updates
- Training divergence
- Numerical instability

This commonly happens when:
- Weights are initialized too large
- Deep networks amplify signals excessively

---

### Xavier Initialization (Intuition)

Xavier initialization aims to keep signal magnitudes **roughly constant** across layers.

The idea:
- Forward activations should not grow or shrink
- Backward gradients should not grow or shrink

This makes training deep networks with symmetric activations more stable.

Xavier initialization is commonly used with:
- Tanh
- Sigmoid (with care)

---

### He Initialization (Intuition)

He initialization is designed specifically for ReLU-based networks.

The idea:
- ReLU discards half of its inputs
- Weights must compensate to preserve signal strength

He initialization scales weights so that:
- Activations remain stable
- Gradients remain stable

This is the default choice for most modern deep networks using ReLU or its variants.

---
### What initialization is typically used for the output layer
Weights

The output layer weights are usually initialized using:

- Xavier initialization (for tanh / linear / softmax logits)

- He initialization (if the preceding activation is ReLU)

The same rules apply as for hidden layers.

In practice:

Most frameworks apply the same initializer to all layers by default

You rarely need to special-case the output weights

---


### Key Takeaway

Initialization controls whether information can propagate through a network.

- Bad initialization prevents learning entirely
- Good initialization enables depth
- Optimizers cannot fix broken signal propagation

Stable learning starts with stable initialization.
