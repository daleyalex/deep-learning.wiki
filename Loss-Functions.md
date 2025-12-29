## Loss Functions

A loss function measures how wrong a model’s predictions are compared to the true targets.
Training a neural network means adjusting its parameters to minimize this loss.

Formally, given a prediction $$\( \hat{y} \)$$ and a true label $$\( y \)$$, a loss function defines a scalar error:

$$
\[
\mathcal{L}(y, \hat{y})
\]
$$

---

### Why Loss Functions Matter

The loss function defines:
- What “correct” means
- Which errors matter more than others
- What tradeoffs the model is allowed to make

A neural network learns exactly what the loss function rewards.

---

### Empirical Risk Minimization

Given a dataset $$\( \{(x_i, y_i)\}_{i=1}^N \)$$, training minimizes the average loss:

$$\mathcal{L_empirical}(\theta) = \frac{1}{N} \sum_{i=1}^{N} \mathcal{L}\!\left(y_i, f_\theta(x_i)\right) 
$$
---

### Mean Squared Error (Regression)
Used when predicting continuous values.

$$\mathcal{L}_{\mathrm{MSE}}(y, \hat{y}) = \frac{1}{2} \left(y - \hat{y}\right)^2 
$$

- Penalizes large errors strongly
- Smooth and easy to optimize
- Sensitive to outliers


---

### Binary Cross-Entropy

Used for binary classification.

$$ \mathcal{L}_{\mathrm{BCE}}(y, \hat{y}) = - \left[ y \log(\hat{y}) + (1 - y)\log(1 - \hat{y}) \right]
$$

- Works with sigmoid outputs
- Encourages confident correct predictions
- Penalizes confident wrong predictions heavily

---

### Categorical Cross-Entropy (Softmax)

Used for multi-class classification.

Let $$z$$ be logits, $$\( \hat{y} = \mathrm{softmax}(z) \)$$ and $$\( y \)$$ be a one-hot encoded label.

$$\mathcal{L}_{\mathrm{CE}}(y, \hat{y}) = - \sum_{k=1}^{K} y_k \log(\hat{y}_k) 
$$

This loss pairs naturally with softmax and leads to clean gradients.
---

### Gradient of Softmax + Cross-Entropy

For softmax outputs with cross-entropy loss, the gradient with respect to the logits simplifies to:

$$\frac{\partial \mathcal{L}}{\partial z} = \hat{y} - y
$$

This simplicity is a major reason for its widespread use.

- Aligns with probabilistic interpretation
- Produces well-behaved gradients
- Penalizes overconfident mistakes