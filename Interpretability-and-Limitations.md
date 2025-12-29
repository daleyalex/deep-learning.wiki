## Interpretability and Limitations

Interpretability concerns understanding *why* a model makes a particular prediction.  
Limitations concern understanding *when* a model is likely to fail.

Both are essential for safe and effective deployment.

---

### Why Interpretability Matters

Neural networks are powerful but opaque.

Without interpretability:
- Errors are hard to diagnose
- Failures are difficult to anticipate
- Trust in predictions is misplaced

Interpretability helps align model behavior with human expectations.

---

### Local vs Global Interpretability

Interpretability can be viewed at two levels:

- **Local interpretability**  
  Explains individual predictions

- **Global interpretability**  
  Explains overall model behavior

A method that works locally may not explain the model globally.

---

### Saliency and Feature Attribution

Saliency methods highlight which inputs influenced a prediction.

They can:
- Reveal which features matter
- Identify spurious correlations
- Aid debugging

However:
- Saliency does not imply causality
- Explanations can be unstable
- Different methods may disagree

Saliency shows *where* the model looks, not *why* it reasons.

---

### Attention Is Not Explanation

Attention weights are often mistaken for explanations.

Attention indicates:
- Which inputs were weighted more heavily

It does not guarantee:
- Causal influence
- Faithful reasoning
- Human-aligned explanations

Attention is a mechanism, not an explanation.

---

### Model Limitations

Neural networks have fundamental limitations:

- They learn correlations, not truth
- They cannot reason outside their training distribution
- They lack common sense unless explicitly trained
- They fail silently under distribution shift

Understanding these limits is critical.

---

### What Models Cannot Know

A model cannot:
- Know when its training data was incomplete
- Recognize unseen concepts reliably
- Reason about intent or meaning beyond patterns

Treating models as reasoning agents leads to misuse.

---

### Responsible Use

Good practice includes:
- Clear communication of model limitations
- Human oversight for high-risk decisions
- Conservative deployment assumptions

Interpretability supports accountability, not certainty.

---

### Key Takeaway

Interpretability is about understanding behavior, not justifying correctness.  
Limitations define the boundaries of safe use.

A trustworthy system is one whose failures are understood before deployment.
