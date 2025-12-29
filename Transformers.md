## Transformers

Transformers are architectures designed to model relationships between elements in a sequence using attention rather than recurrence.

They remove sequential dependencies in computation while retaining the ability to model long-range interactions.

---

### Why Transformers Exist

RNNs face key limitations:
- Sequential computation limits parallelism
- Long-range dependencies are difficult to learn
- Training becomes slow for long sequences

Transformers address these issues by allowing all elements in a sequence to interact directly.

---

### Attention as the Core Mechanism

Attention allows each element in a sequence to focus on other relevant elements.

Intuition:
- Not all inputs are equally important
- Relationships depend on context
- Information can be combined dynamically

Attention computes weighted interactions between elements based on relevance.

---

### Self-Attention

In self-attention:
- Queries, keys, and values are derived from the same input
- Each element attends to all others
- Context is built globally

This allows the model to capture long-range dependencies efficiently.

---

### Positional Information

Transformers do not inherently encode sequence order.

To model order:
- Positional information is added to input representations
- The model learns how position influences relationships

This enables transformers to reason about sequences without recurrence.

---

### Parallelism and Scalability

Transformers process entire sequences at once.

Benefits:
- High parallelism
- Efficient use of modern hardware
- Better scaling with data and model size

This makes transformers well-suited for large-scale training.

---

### Why Transformers Generalize Well

Transformers generalize well because:
- They learn flexible, context-dependent representations
- Attention adapts to different tasks
- Inductive bias is weaker but more expressive

With enough data, this flexibility becomes an advantage.

---

### Limitations of Transformers

Transformers have tradeoffs:
- Quadratic cost with sequence length
- Large memory requirements
- Require large datasets to train effectively

Many variants address these limitations.

---

### Key Takeaway

Transformers replace recurrence with attention.

By enabling global interaction and parallel computation, they have become the dominant architecture for modern deep learning.
