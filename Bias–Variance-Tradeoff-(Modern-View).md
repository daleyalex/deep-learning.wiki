## Bias–Variance Tradeoff (Modern View)

The classical bias–variance tradeoff describes the tension between underfitting and overfitting.

In modern deep learning, this picture changes in important ways.

---

### Classical View

Traditionally:
- High bias models are too simple and underfit
- High variance models are too complex and overfit

Increasing model complexity was believed to:
- Reduce bias
- Increase variance

This led to the idea that there is an optimal model size that balances the two.

---

### What Changes in Deep Learning

Deep neural networks often operate in a highly overparameterized regime.

Surprisingly:
- Training error can go to zero
- Test error can still decrease
- Increasing model size does not always hurt generalization

This behavior does not fit the classical bias–variance curve.

---

### Double Descent

Modern models often exhibit double descent behavior.

As model capacity increases:
- Error decreases (bias reduction)
- Error increases (classical overfitting)
- Error decreases again (overparameterized regime)

In the overparameterized regime:
- Many solutions fit the data
- Optimization selects solutions that generalize

---

### Role of Optimization and Data

Generalization depends not just on model size, but on:
- Optimization dynamics
- Data quality and diversity
- Implicit regularization from SGD
- Data augmentation

These factors reshape the bias–variance relationship.

---

### Bias–Variance Is No Longer a Static Tradeoff

In deep learning:
- Capacity alone does not determine variance
- Training dynamics matter
- More parameters can improve generalization

The tradeoff is dynamic and depends on how the model is trained.

---

### Practical Implications

In practice:
- Larger models often work better
- Regularization comes from training, not just architecture
- Data and optimization choices dominate model size

Modern deep learning favors scaling with careful training rather than restricting capacity.

---

### Key Takeaway

The bias–variance tradeoff still exists, but it looks different in deep learning.

Generalization is shaped by data, optimization, and implicit regularization—not just model complexity.
