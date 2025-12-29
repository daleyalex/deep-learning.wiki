## Batch Size and Stochasticity

Batch size determines how many training examples are used to compute each parameter update.  
It directly affects optimization dynamics, stability, and generalization.

Smaller batches introduce noise into training, while larger batches reduce it.

---

### Stochastic Gradient Descent Noise

When using mini-batches, the gradient computed at each step is only an approximation of the true gradient.

This approximation introduces noise:
- Different batches produce different gradients
- Updates vary from step to step

This noise is not always harmful.  
In many cases, it acts as a form of implicit regularization.

---

### SGD Noise as Implicit Regularization

Noisy updates help optimization by:
- Preventing the model from settling into sharp minima
- Encouraging exploration of flatter regions
- Reducing overfitting

Flatter minima tend to generalize better because:
- Small parameter changes do not drastically affect performance
- The model is less sensitive to noise in the data

This is one reason why smaller batch sizes often generalize better than very large ones.

---

### Mini-Batch vs Full-Batch Gradient Descent

**Full-batch gradient descent:**
- Uses the entire dataset for each update
- Produces smooth, deterministic updates
- Is computationally expensive
- Can converge to sharp minima

**Mini-batch gradient descent:**
- Uses a subset of the data for each update
- Produces noisy but efficient updates
- Scales well to large datasets
- Often generalizes better

In practice, mini-batch gradient descent is the standard choice.

---

### Tradeoffs in Batch Size

Smaller batches:
- Increase noise
- Improve generalization
- Slow down per-step computation

Larger batches:
- Reduce noise
- Improve hardware efficiency
- Require careful learning rate tuning

The optimal batch size depends on both the model and the hardware.

---

### Interaction with Learning Rate

Batch size and learning rate are tightly coupled.

- Larger batches often require larger learning rates
- Smaller batches tolerate smaller learning rates
- Poor combinations can destabilize training

Batch size should be tuned together with the learning rate.

---

### Key Takeaway

Batch size controls the amount of stochasticity in training.

Noise is not merely a side effect.  
It plays an active role in shaping optimization and generalization.

Choosing the right batch size is as important as choosing the optimizer.
