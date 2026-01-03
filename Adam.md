## Adam

Adam is one of the most widely used optimization algorithms for training deep neural networks.  
It combines the key ideas of momentum and RMSProp into a single method.

Adam stands for Adaptive Moment Estimation.

---

### Motivation

Momentum helps optimization by:
- Smoothing noisy gradients
- Accelerating movement in consistent directions

RMSProp helps optimization by:
- Adapting learning rates per parameter
- Stabilizing updates across different gradient scales

Adam combines both advantages.

---

### Core Intuition

Adam maintains two running estimates for each parameter:

- A running average of past gradients  
- A running average of past squared gradients  

These estimates allow Adam to:
- Track direction using momentum
- Adjust step size using gradient magnitude

As a result, each parameter gets its own adaptive and momentum-informed update.

initialize θ

initialize m = 0

initialize v = 0

t = 0

repeat:

  t = t + 1

  g = ∇θ L(θ)

  m = β1 * m + (1 - β1) * g

  v = β2 * v + (1 - β2) * (g * g)

  m_hat = m / (1 - β1^t)

  v_hat = v / (1 - β2^t)

  θ = θ - α * m_hat / (sqrt(v_hat) + ε)

until stopping condition


---

### Why Adam Works Well in Practice

Adam improves training by:
- Handling noisy gradients effectively
- Being robust to learning rate choices
- Working well across many architectures
- Providing fast initial convergence

Because of this robustness, Adam is often the default optimizer for many tasks.

---

### Bias Correction (High-Level)

At the start of training, the running averages used by Adam are biased toward zero.

Adam corrects this bias so that:
- Early updates are not artificially small
- Training progresses smoothly from the beginning

This makes Adam reliable even in the first few iterations.

---

### When Adam Is a Good Choice

Adam works particularly well for:
- Deep neural networks
- Sparse gradients
- Large-scale problems
- Rapid prototyping and experimentation

However, it is not always the best choice for final generalization performance.

---

### Limitations of Adam

Despite its strengths, Adam can:
- Converge to sharper minima. Adam tends to find sharper minima. SGD tends to find flatter minima.
- Generalize worse than SGD with momentum in some cases
- Mask poorly chosen learning rates
<img width="1536" height="1024" alt="ChatGPT Image Jan 3, 2026, 10_53_06 AM" src="https://github.com/user-attachments/assets/e9fa08ca-8f02-4ec9-8fc7-5f266d529e68" />

For this reason, some workflows switch from Adam to SGD later in training.

---

### Key Takeaway

Adam combines direction and scale into a single optimizer.

It is fast, robust, and easy to use — which is why it is so popular — but it should be chosen thoughtfully depending on the task and training goals.
