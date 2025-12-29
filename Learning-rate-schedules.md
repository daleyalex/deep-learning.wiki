## Learning Rate Schedules

The learning rate controls how large each parameter update is during training.  
A learning rate schedule changes this value over time to improve stability and convergence.

In practice, learning rate choice often has a larger impact on training than the choice of optimizer.

---

### Why Learning Rate Scheduling Matters

A single fixed learning rate is rarely optimal throughout training.

Early in training:
- Parameters are far from good solutions
- Large steps help make rapid progress

Later in training:
- Parameters are near good solutions
- Large steps cause instability
- Smaller steps enable fine-grained refinement

Learning rate schedules adapt to these different phases.

---

### Warm-Up

Warm-up gradually increases the learning rate from a small value to a target value over the first few training steps.

Intuition:
- Early gradients can be unstable
- Large initial updates can disrupt signal propagation
- Gradually increasing the learning rate stabilizes early training

Warm-up is especially important for:
- Very deep networks
- Large batch sizes
- Transformer-based models

---

### Learning Rate Decay

Learning rate decay gradually reduces the learning rate over time.

Intuition:
- Large steps are useful early
- Small steps are useful later
- Decay allows smooth convergence

Common decay strategies include:
- Step decay
- Exponential decay
- Linear decay

All decay methods aim to reduce oscillations and improve convergence near the minimum.

---

### Cosine Schedules

Cosine learning rate schedules vary the learning rate smoothly following a cosine curve.

Intuition:
- Large learning rates at the start
- Gradual reduction without sharp drops
- Smooth transitions prevent sudden training disruptions

Cosine schedules are often combined with warm-up and are widely used in modern deep learning systems.

---

### Why Learning Rate Matters More Than Optimizer Choice

Across many architectures and tasks:
- Changing the learning rate can dramatically affect results
- Switching optimizers often has a smaller effect

Reasons:
- Learning rate directly controls update magnitude
- Poor learning rates can break otherwise good optimizers
- Well-chosen schedules make simple optimizers competitive

Many training failures are learning rate failures, not optimizer failures.

---

### Practical Guidance

A strong default strategy:
- Use warm-up at the start
- Use decay or cosine scheduling over training
- Tune the learning rate before changing optimizers

This approach leads to more predictable and stable training.

---

### Key Takeaway

The learning rate determines how learning unfolds over time.

A good schedule:
- Accelerates early learning
- Stabilizes late training
- Often matters more than the optimizer itself
