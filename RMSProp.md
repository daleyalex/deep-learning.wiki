## RMSProp

RMSProp is an optimization method designed to address a key limitation of basic gradient descent and momentum:  
different parameters can experience gradients of very different magnitudes.

RMSProp adapts the learning rate for each parameter based on the recent history of its gradients.

---

### Motivation

In deep networks, some parameters receive:
- Large gradients
- Small gradients
- Highly variable gradients

Using a single global learning rate causes problems:
- Large gradients lead to unstable updates
- Small gradients lead to slow learning

RMSProp solves this by scaling updates individually for each parameter.

---

### Core Intuition

RMSProp keeps track of how large the gradients have been recently.

- Parameters with consistently large gradients get smaller updates
- Parameters with consistently small gradients get larger updates

This balances learning across the network.

Instead of treating all directions equally, RMSProp adapts to the geometry of the loss surface.

initialize θ

initialize s = 0

repeat:
  compute gradients g = ∇θ L(θ)

  s = β * s + (1 - β) * (g * g)

  θ = θ - α * g / (sqrt(s) + ε)

until stopping condition


---

### How RMSProp Improves Training

RMSProp helps by:
- Preventing overly large parameter updates
- Stabilizing training in deep networks
- Reducing sensitivity to the choice of learning rate
- Handling ill-conditioned loss surfaces more effectively

It is especially useful when gradients vary significantly across dimensions.

---

### Effect on Noisy Gradients

In mini-batch training, gradients are noisy.

RMSProp:
- Averages squared gradients over time
- Dampens the effect of sudden spikes
- Produces smoother and more reliable updates

This leads to more stable convergence.

---

### When RMSProp Works Well

RMSProp is particularly effective for:
- Deep networks
- Recurrent neural networks
- Problems with sparse or uneven gradients

It was one of the first optimizers to work well for training deep recurrent models.

---

### Relationship to Other Optimizers

RMSProp introduced the idea of adaptive learning rates.

- Momentum focuses on direction
- RMSProp focuses on scale
- Adam combines both ideas

Understanding RMSProp makes Adam easier to understand.

---

### Key Takeaway

RMSProp does not change what the model learns.  
It changes how evenly and safely learning progresses across parameters.

By adapting step sizes to gradient magnitudes, RMSProp enables more stable and efficient training.
