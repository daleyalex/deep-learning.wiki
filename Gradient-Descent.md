## Gradient Descent

Gradient descent is the fundamental algorithm used to train neural networks.  
Its goal is to adjust model parameters so that the loss function becomes as small as possible.

At a high level, gradient descent repeatedly answers one question:

How should the parameters change to reduce the loss?

---

### The Core Idea

A neural network defines a loss value for a given set of parameters.

If we slightly change a parameter:
- The loss may increase
- Or the loss may decrease

The gradient tells us:
- Which direction increases the loss
- Which direction decreases the loss
- How sensitive the loss is to each parameter

Gradient descent moves parameters in the direction that most rapidly decreases the loss.

---

### Parameter Updates

Training proceeds iteratively.

At each step:
- Compute the loss on the current data
- Compute the gradient of the loss with respect to the parameters
- Update the parameters in the opposite direction of the gradient

Intuitively:
- The gradient points uphill
- Gradient descent steps downhill

The size of each step is controlled by the learning rate.

---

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
