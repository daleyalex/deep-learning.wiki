## Bias vs Variance (Intuition)

**Bias** and **variance** describe two different ways a learning system can fail.

---

### Bias

Bias means the model is **too constrained** to represent the true underlying function.

- The model is limited by its architecture, capacity, or assumptions
- Important structure cannot be captured
- The model underfits

**Symptoms**
- High training error
- High test error
- Training longer or adding data does not help

**Mental model**
> Bias is about what the model **cannot learn**.

**How to reduce bias**
- Increase model capacity
- Use a more appropriate architecture
- Reduce excessive regularization
- Improve input representations
- Fix optimization issues

---

### Variance

Variance means the model is **too sensitive to the specific training data**.

- The model fits noise along with signal
- Small changes in data lead to large changes in predictions
- The model overfits

**Symptoms**
- Low training error
- High test error
- Large gap between training and test performance

**Mental model**
> Variance is about what the model **learns too specifically**.

**How to reduce variance**
- Increase training data
- Apply regularization (weight decay, dropout)
- Use data augmentation
- Use early stopping
- Inject controlled noise (e.g., SGD stochasticity)

---

### Quick Diagnostic

- Bad on training → **High bias**
- Good on training, bad on test → **High variance**

---

### Key Takeaway

Bias limits **what the model can represent**.  
Variance limits **how well the model generalizes**.

Good models manage both.

## Bias, Variance, and Bayes Error

To reason about bias and variance more precisely, it helps to introduce the idea of **Bayes error**.

---

### Bayes Error (Intuition)

Bayes error is the **lowest possible error** achievable on a task.

It represents:
- Irreducible noise in the data
- Ambiguity in labels
- Uncertainty that no model can eliminate

In practice, Bayes error is unknown.

Human-level performance is often used as a **proxy** for Bayes error when humans are close to optimal.

---

### Using Errors to Diagnose Bias and Variance

Let:
- `E_human` = human-level error (proxy for Bayes error)
- `E_train` = training error
- `E_dev` = dev / validation error

These gaps tell us *why* a model is failing.

---

### Bias as a Gap to Bayes Error

**Bias is reflected by the gap between training error and Bayes error.**

If:
- `E_train` >> `E_human`

Then:
- The model is failing even on the training data
- The limitation is representational
- This indicates **high bias**

Interpretation:
> The model cannot learn the true function, even when shown the data.

---

### Variance as a Gap to Generalization

**Variance is reflected by the gap between dev error and training error.**

If:
- `E_dev` >> `E_train`

Then:
- The model fits the training data
- But does not generalize
- This indicates **high variance**

Interpretation:
> The model learns the training data too specifically.

---

### Putting It Together

| Error Relationship | Diagnosis |
|------------------|-----------|
| `E_train` high, `E_dev` high | High bias |
| `E_train` low, `E_dev` high | High variance |
| `E_train` ≈ `E_dev` ≈ `E_human` | Well-fit model |

---

### Important Clarification

Bias is **not defined** as the difference between training error and human error.

Human-level performance is a **diagnostic reference**, not a definition.

Bias exists because of:
- Model constraints
- Architecture
- Regularization
- Optimization limits

Human error simply helps us *measure* it.
<img width="500" height="300" alt="ChatGPT Image Jan 3, 2026, 12_16_55 AM" src="https://github.com/user-attachments/assets/021c2f1c-425b-4b61-b578-2dff476f2075" />

---

### One-Line Mental Model

> Bias is the gap between what the model learns and what is theoretically possible.  
> Variance is the gap between what the model learns and what generalizes.

---

### Key Takeaway

- Bayes error sets the lower bound
- Bias shows up as a gap to that bound
- Variance shows up as a gap between training and dev performance
- Fix bias by changing representation
- Fix variance by improving generalization
