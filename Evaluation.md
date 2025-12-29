## Evaluation

Evaluation measures how well a trained model performs on data it has not seen during training.

Good evaluation answers not just “how accurate is the model?”, but “when does the model fail, and why?”.

---

### Train, Validation, and Test Sets

Proper evaluation relies on data separation.

- Training data is used to fit parameters
- Validation data is used to tune decisions
- Test data is used for final assessment

Mixing these sets leads to overly optimistic results.

---

### Choosing the Right Metrics

Different tasks require different metrics.

Examples:
- Classification accuracy measures overall correctness
- Precision and recall capture class-specific behavior
- F1 balances precision and recall
- Regression errors measure magnitude of mistakes

A single metric rarely tells the full story.

---

### Aggregate Metrics vs Individual Behavior

Aggregate metrics summarize performance, but hide details.

Important questions include:
- Which examples fail?
- Are errors systematic?
- Do failures cluster in specific regions?

Inspecting individual predictions is essential.

---

### Confidence and Calibration

Models often produce confidence scores.

Good evaluation checks:
- Whether confidence reflects correctness
- Whether high confidence errors occur
- Whether uncertainty is meaningful

A well-calibrated model knows when it is unsure.

---

### Evaluation Under Distribution Shift

Performance on test data does not guarantee performance in the real world.

Evaluation should consider:
- Data collected under different conditions
- Changes in input distributions
- Rare or extreme cases

Robust evaluation goes beyond static benchmarks.

---

### Avoiding Evaluation Pitfalls

Common mistakes include:
- Tuning on test data
- Overfitting to benchmarks
- Reporting only best-case results

Evaluation should inform decisions, not justify them.

---

### Key Takeaway

Evaluation is not a single number.

It is a process of understanding model behavior, limitations, and failure modes before deployment.
