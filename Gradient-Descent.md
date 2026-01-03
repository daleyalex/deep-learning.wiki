# Gradient Descent

Gradient descent is the core optimization algorithm used to train neural networks.  
Its goal is to adjust model parameters so that the loss becomes as small as possible.

At a high level, it answers one question:

**How should the parameters change to reduce the loss?**

---

## Parameters and Loss

A neural network is a parameterized function $f_\theta(x)$.

- $\theta$ represents all trainable parameters (weights, biases, embeddings)
- The loss $L(y, \hat{y})$ measures how incorrect the model’s predictions are

Training means finding $\theta$ such that $L$ is minimized.

---

## Core Idea

If we slightly change a parameter:
- The loss may increase
- Or the loss may decrease

The **gradient** tells us:
- Which direction increases the loss
- Which direction decreases the loss
- How sensitive the loss is to each parameter

Formally, the gradient is $\nabla_\theta L(\theta)$.

The gradient points **uphill**.  
Gradient descent moves parameters **downhill**.

---

## Forward Pass

Each training step starts with a **forward pass**.

- Input data flows through the network layer by layer
- Each layer applies a linear transformation followed by an activation
- The model produces a prediction $\hat{y}$
- The loss $L(y, \hat{y})$ is computed

This answers:

**Given the current parameters, how wrong is the model?**

---

## Backward Pass (Backpropagation)

After computing the loss, the **backward pass** runs.

- Gradients are propagated from the loss back through the network
- Each parameter receives $\partial L / \partial \theta$
- The result is the full gradient $\nabla_\theta L(\theta)$

Important:
- Backpropagation **does not update parameters**
- It only computes gradients

---

## Parameter Update Rule

Once gradients are available, parameters are updated.

Let:
- $\theta_t$ be the parameters at step $t$
- $\alpha$ be the learning rate
- $\nabla_\theta L(\theta_t)$ be the gradients

The update rule is:

$\theta_{t+1} = \theta_t - \alpha \nabla_\theta L(\theta_t)$

This equation defines gradient descent:
- The gradient gives the direction
- The learning rate controls the step size
- Parameters move toward lower loss

---

## Role of the Learning Rate

The learning rate controls how large each update step is.

- Too large → unstable training, divergence
- Too small → slow progress, stalled learning

Choosing a good learning rate is often more important than choosing a sophisticated optimizer.

---

## Batch vs Stochastic Gradient Descent

The difference lies in how the gradient is estimated.

### Full-batch gradient descent
- Uses the entire dataset per update
- Stable but expensive

### Stochastic gradient descent (SGD)
- Uses one example per update
- Fast but noisy

### Mini-batch gradient descent
- Uses small batches
- Best balance of efficiency and stability
- Most common in practice

The update rule stays the same; only the gradient estimate changes.

---

## Complete Training Loop

repeat:
  forward pass → compute loss
  backward pass → compute gradients
  update parameters using gradient descent
until stopping condition


### Role of the Learning Rate

The learning rate determines how large each update step is.

If the learning rate is too large:
- Training becomes unstable
- The loss may oscillate or diverge

If the learning rate is too small:
- Training is very slow
- The model may get stuck making little progress

Choosing an appropriate learning rate is often more important than the choice of optimizer.

---

### Batch vs Stochastic Gradient Descent

There are multiple ways to compute gradients:

- **Full-batch gradient descent**  
  Uses the entire dataset to compute each update  
  Stable but computationally expensive

- **Stochastic gradient descent (SGD)**  
  Uses a single example per update  
  Fast but noisy

- **Mini-batch gradient descent**  
  Uses small batches of data  
  Balances efficiency and stability  
  Most commonly used in practice

---

### Why Gradient Descent Works for Deep Learning

Despite non-convex loss surfaces, gradient descent works well because:
- High-dimensional spaces contain many descent directions
- Overparameterized models have wide, flat minima
- Noise from mini-batches helps escape poor solutions

Gradient descent does not guarantee the global minimum, but it reliably finds solutions that generalize well.

---

###
