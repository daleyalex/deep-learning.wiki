## Gradient Descent with Momentum

Gradient descent with momentum is an extension of basic gradient descent designed to make training faster and more stable.

Instead of relying only on the current gradient, momentum accumulates information from past gradients to guide parameter updates.

---

### Motivation

Plain gradient descent can be inefficient when:
- The loss surface has narrow valleys
- Gradients oscillate across directions
- Progress toward the minimum is slow

In such cases, gradient descent:
- Takes small zig-zag steps
- Wastes updates correcting oscillations
- Converges slowly

Momentum addresses this by smoothing the update direction.

<img width="500" height="300" alt="ChatGPT Image Jan 3, 2026, 09_38_53 AM" src="https://github.com/user-attachments/assets/ef833476-bfc8-4678-aa77-959b1462baec" />


initialize θ
initialize v = 0

repeat:
  compute gradients g = ∇θ L(θ)

  v = β * v + g

  θ = θ - α * v

until stopping condition

---

### Core Intuition

Momentum behaves like rolling a ball down a hill.

- Gradients provide the slope
- Momentum provides inertia
- Consistent directions build speed
- Oscillations are dampened

Updates are influenced by:
- The current gradient
- A running average of past gradients

This allows the optimizer to maintain direction even when gradients fluctuate.

---

### How Momentum Improves Training

Momentum helps by:
- Accelerating learning in consistent directions
- Reducing oscillations across steep dimensions
- Allowing larger effective step sizes
- Improving convergence speed

As a result, momentum often reaches good solutions faster than plain gradient descent.

---

### Effect on Noisy Gradients

In mini-batch training, gradients are noisy.

Momentum:
- Filters out short-term noise
- Emphasizes long-term trends
- Produces smoother parameter updates

This makes training more stable, especially for deep networks.

---

### When Momentum Helps Most

Momentum is especially useful when:
- The loss surface is poorly conditioned
- Gradients vary significantly across dimensions
- Training deep or recurrent networks
- Using higher learning rates

Most modern optimizers build on momentum in some form.

---

### Relationship to Other Optimizers

Momentum is a foundational idea:
- RMSProp adds adaptive scaling
- Adam combines momentum with adaptive learning rates

Understanding momentum makes these optimizers easier to reason about.

---

### Key Takeaway

Momentum does not change the objective being optimized.  
It changes how efficiently the optimizer moves through the loss landscape.

By remembering past gradients, momentum turns slow, unstable descent into smooth, directed progress.
