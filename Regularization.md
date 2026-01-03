## Regularization

Regularization refers to techniques that reduce overfitting by constraining how a model learns.

Rather than changing the model architecture, regularization influences training so that the learned solution generalizes better.

---

### Why Regularization Is Needed

Modern neural networks often have far more parameters than training examples.

Without regularization:
- Models can memorize training data
- Learned representations become brittle
- Generalization performance degrades

Regularization introduces pressure toward simpler, more stable solutions.

---

### Explicit Regularization

Explicit regularization modifies the training objective to discourage undesirable solutions.

Common forms include:
- Penalizing large weights
- Encouraging sparsity
- Limiting effective model complexity

These methods bias learning toward smoother, less sensitive solutions.

---

### L2 Regularization (Weight Penalty)

L2 regularization penalizes large parameter values by adding a squared-weight penalty to the loss.

Original loss:
- $L(y, \hat{y})$

With L2 regularization:
- $L_{reg} = L(y, \hat{y}) + \lambda \|\theta\|^2$

Where:
- $\theta$ are the model parameters
- $\lambda$ controls regularization strength
- $\|\theta\|^2$ is the sum of squared weights

Intuition:
- Large weights create sharp decision boundaries
- Sharp boundaries are sensitive to noise
- Penalizing large weights encourages smoother functions

L2 regularization:
- Does not remove parameters
- Does not change the architecture
- Changes which solutions are preferred during optimization

Bias terms are often excluded in practice.

---

### Weight Decay

Weight decay is the optimization-time implementation of L2 regularization.

Effectively:
- Each update slightly shrinks weights toward zero
- Large weights shrink more than small ones

For plain SGD:
- L2 regularization and weight decay are equivalent

For adaptive optimizers:
- They are not equivalent
- AdamW decouples weight decay from adaptive scaling

---

### Dropout

Dropout randomly disables units during training.

Intuition:
- Forces the network to rely on multiple pathways
- Prevents co-adaptation of features
- Acts like training many subnetworks

At inference time:
- All units are active
- Their contributions are effectively averaged

Dropout regularizes representations, not weights.

---

### Early Stopping

Early stopping halts training before overfitting begins.

Intuition:
- Early training improves generalization
- Later training memorizes noise
- The best model often appears before convergence

Early stopping acts as an implicit regularizer by limiting effective model capacity.

---

### Regularization Is About Biasing Learning

Regularization does not prevent learning.  
It changes *what* the model finds easy to learn.

Well-chosen regularization:
- Encourages robust representations
- Reduces sensitivity to noise
- Favors flatter, more stable solutions

---

### Bias–Variance Perspective

Regularization typically:
- Increases bias slightly
- Reduces variance significantly

This tradeoff improves performance on unseen data.

---

### Key Takeaway

Regularization shapes the solution space explored during training.

It is not about making the model weaker.  
It is about guiding optimization toward solutions that generalize.
