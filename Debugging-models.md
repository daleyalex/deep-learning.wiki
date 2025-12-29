## Debugging Models

Training a neural network is rarely a one-shot process.  
Most failures come not from theory, but from silent bugs, bad assumptions, or misaligned objectives.

Effective debugging focuses on understanding *why* a model behaves the way it does.

---

### Start with the Simplest Checks

Before changing architectures or optimizers, verify the basics:

- The loss decreases on training data
- The model can overfit a very small dataset
- Inputs and labels are correctly aligned
- Data preprocessing is consistent between train and evaluation

If a model cannot fit a small batch, something is fundamentally broken.

---

### Overfit a Small Subset

A powerful debugging technique is to train on a tiny subset of data.

Expected behavior:
- Training loss should go near zero
- Predictions should become nearly perfect

If this fails:
- There may be a bug in the loss
- Gradients may not be flowing
- The model architecture may be incorrect

---

### Monitor the Right Signals

Track more than just loss.

Useful signals include:
- Training vs validation loss
- Gradient magnitudes
- Parameter update sizes
- Prediction distributions

Sudden spikes or flat lines often indicate instability or bugs.

---

### Check Gradient Flow

Many training failures are gradient failures.

Common issues:
- Gradients vanish in early layers
- Gradients explode in deep models
- Some parameters never update

Verifying that gradients are non-zero and well-scaled is critical.

---

### Inspect Predictions, Not Just Metrics

Metrics summarize behavior, but hide details.

Always inspect:
- Sample predictions
- Failure cases
- Confidence vs correctness

This often reveals:
- Label noise
- Data leakage
- Mismatched objectives

---

### Data Issues Are Model Issues

Many apparent model problems are actually data problems.

Watch for:
- Incorrect labels
- Distribution mismatch
- Class imbalance
- Leakage between train and test sets

Better data often beats better models.

---

### Change One Thing at a Time

When debugging:
- Modify a single component
- Observe the effect
- Keep detailed notes

Changing multiple variables at once makes failures impossible to diagnose.

---

### Key Takeaway

Debugging is about narrowing uncertainty.

A well-debugged model:
- Fails for understandable reasons
- Improves predictably
- Behaves consistently

Most training success comes from disciplined debugging, not clever tricks.
