## Evaluation Metrics and Calibration

Evaluation metrics determine how model performance is measured.  
Calibration determines how much trust we can place in the model’s confidence.

A model can score well on metrics and still be unreliable in practice.

---

### Accuracy Is Not Enough

Accuracy measures the fraction of correct predictions.

While useful, accuracy can be misleading when:
- Classes are imbalanced
- Errors have different costs
- Confidence matters

High accuracy does not guarantee good behavior.

---

### Precision and Recall

Precision measures how often positive predictions are correct.  
Recall measures how many true positives are recovered.

Tradeoffs:
- High precision favors correctness
- High recall favors coverage

Different applications require different balances.

---

### F1 Score

The F1 score balances precision and recall.

It is useful when:
- Both false positives and false negatives matter
- Class imbalance exists
- Accuracy hides important failures

F1 summarizes tradeoffs, but still loses detail.

---

### Metrics Reflect Objectives

Metrics encode what the system cares about.

Choosing a metric implicitly answers:
- Which errors are acceptable?
- Which errors are costly?
- What behavior is rewarded?

A mismatch between metric and objective leads to poor real-world outcomes.

---

### Confidence Scores

Many models output confidence or probability estimates.

These scores are often used to:
- Rank predictions
- Trigger human review
- Control downstream decisions

Confidence only helps if it is meaningful.

---

### Calibration

Calibration measures whether predicted confidence matches reality.

A calibrated model:
- Is correct about 80% of the time when it predicts 0.8 confidence
- Is uncertain when it should be

An uncalibrated model can be confidently wrong.

---

### Why Calibration Matters

Poor calibration leads to:
- Overconfident failures
- Unsafe automation
- Misleading uncertainty estimates

Calibration is especially important in:
- Medical systems
- Safety-critical applications
- Decision-making pipelines

---

### Improving Calibration

Calibration can be improved by:
- Better training objectives
- Proper regularization
- Post-training calibration methods

Calibration should be evaluated explicitly, not assumed.

---

### Key Takeaway

Metrics measure correctness.  
Calibration measures trustworthiness.

A good model is not just accurate — it knows when it might be wrong.
