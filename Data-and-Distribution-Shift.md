## Data and Distribution Shift

A model is trained on one data distribution but deployed in another.

When these distributions differ, performance can degrade even if evaluation metrics looked strong during training.

This mismatch is known as distribution shift.

---

### Why Distribution Shift Matters

Most model failures in the real world are not optimization failures.

They are data failures.

A model that performs well on test data can fail when:
- The environment changes
- Inputs drift over time
- Rare cases become common

---

### Types of Distribution Shift

Common forms of shift include:

- **Covariate shift**  
  The input distribution changes, but the task remains the same

- **Label shift**  
  The frequency of labels changes

- **Concept shift**  
  The relationship between inputs and labels changes

Each type affects models differently.

---

### Train vs Test Mismatch

Evaluation assumes that test data reflects deployment conditions.

When this assumption fails:
- Metrics become misleading
- Generalization claims break down
- Confidence estimates become unreliable

Real-world data is rarely static.

---

### Out-of-Distribution Inputs

Models often encounter inputs that differ significantly from training data.

Out-of-distribution inputs can cause:
- Arbitrary predictions
- Overconfident errors
- Silent failures

Detecting such inputs is as important as handling them.

---

### Monitoring in Production

Deployment is not the end of evaluation.

Monitoring should track:
- Input statistics
- Prediction distributions
- Performance proxies
- Failure patterns

Changes over time often reveal emerging shift.

---

### Mitigating Distribution Shift

Common strategies include:
- Data augmentation
- Continual data collection
- Periodic retraining
- Robust evaluation across conditions

No model is immune to shift.

---

### Key Takeaway

Generalization does not end at the test set.

Real-world success depends on anticipating, detecting, and adapting to distribution shift.
