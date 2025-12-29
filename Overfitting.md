## Overfitting

Overfitting occurs when a model performs well on training data but fails to generalize to new, unseen data.

In this case, the model has learned the training set too specifically, capturing noise or incidental patterns rather than the underlying structure.

---

### Training Error vs Generalization Error

Two types of error matter:
- **Training error** measures performance on data the model has already seen
- **Generalization error** measures performance on new data

Overfitting happens when training error continues to decrease while generalization error stops improving or worsens.

---

### Why Overfitting Happens

Overfitting is more likely when:
- The model has high capacity relative to the dataset size
- Training runs for too many iterations
- The data contains noise or spurious correlations

Modern neural networks are often highly overparameterized, which makes overfitting a constant risk.

---

### Memorization vs Generalization

A model that overfits:
- Memorizes specific examples
- Learns brittle decision boundaries
- Performs poorly under small data shifts

A model that generalizes:
- Learns stable patterns
- Captures shared structure
- Performs well on unseen data

The goal of training is not perfect memorization, but robust generalization.

---

### Symptoms of Overfitting

Common signs include:
- Training loss keeps decreasing
- Validation loss starts increasing
- Large gap between training and validation performance

Monitoring both training and validation metrics is essential.

---

### Why Overfitting Is Subtle in Deep Learning

In deep learning:
- Models can fit random labels
- Zero training error is common
- Overfitting is not prevented by model size alone

Generalization depends heavily on:
- Data quality
- Training dynamics
- Regularization effects

---

### Key Takeaway

Overfitting is not about model complexity alone.  
It is about the mismatch between model capacity, data, and training dynamics.

Understanding overfitting is the foundation for understanding generalization.
