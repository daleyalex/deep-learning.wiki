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

Explicit regularization adds constraints or penalties to the training objective.

Common examples include:
- Penalizing large weights
- Limiting model capacity
- Encouraging sparsity

These methods bias learning toward smoother, less complex solutions.

---

### Weight Decay

Weight decay discourages large parameter values.

Intuition:
- Large weights lead to sharp decision boundaries
- Smaller weights produce smoother functions
- Smoother functions are less sensitive to noise

Weight decay is one of the most widely used regularization techniques.

---

### Dropout

Dropout randomly disables units during training.

Intuition:
- Forces the network to rely on multiple pathways
- Prevents co-adaptation of features
- Acts like training an ensemble of models

At inference time, all units are active, but their contributions are effectively averaged.

---

### Early Stopping

Early stopping halts training before the model begins to overfit.

Intuition:
- Training initially improves generalization
- After a point, the model starts memorizing
- Stopping early captures the best generalizing state

This is a simple and powerful form of regularization.

---

### Regularization Is About Biasing Learning

Regularization does not prevent learning.  
It changes *what* is easy for the model to learn.

Well-chosen regularization:
- Encourages robust representations
- Reduces sensitivity to noise
- Improves performance on unseen data

---

### Key Takeaway

Regularization shapes the solution space explored during training.

It is not about making the model weaker.  
It is about guiding the model toward solutions that generalize.
