## Embeddings and Representation Spaces

Embeddings are learned vector representations of discrete or structured inputs.

They map raw inputs into a continuous space where similarity, structure, and meaning can be expressed geometrically.

---

### Why Embeddings Are Needed

Many inputs are discrete:
- Words
- Tokens
- Categories
- IDs

Neural networks operate on continuous values.

Embeddings bridge this gap by converting discrete inputs into vectors that can be processed by neural networks.

---

### Representation Spaces

An embedding defines a representation space.

In this space:
- Similar inputs are close together
- Dissimilar inputs are far apart
- Directions encode meaningful relationships

The geometry of this space reflects what the model has learned about the data.

---

### Learning Representations

Embeddings are learned through training.

They are optimized so that:
- Useful distinctions are preserved
- Irrelevant differences are ignored
- Downstream tasks become easier

The embedding space adapts to the objective defined by the loss function.

---

### Token Embeddings

In language models:
- Each token is mapped to a vector
- Tokens with similar meaning tend to cluster
- Relationships emerge through training

For example:
- Synonyms lie close together
- Analogies correspond to vector directions

These properties are not explicitly programmed.  
They arise from optimization.

---

### Positional Encodings

For sequences, position matters.

Positional encodings provide:
- Information about order
- Relative or absolute position
- Structure within sequences

They allow models like transformers to reason about sequence structure without recurrence.

---

### Learned vs Fixed Representations

Embeddings can be:
- Fixed, based on predefined rules
- Learned, adapted during training

Learned embeddings:
- Adjust to the task
- Capture domain-specific structure
- Often outperform fixed representations

---

### Why Representation Spaces Matter

Good representations:
- Simplify decision boundaries
- Improve generalization
- Transfer across tasks

Much of deep learning success comes from learning powerful representations rather than hand-engineering features.

---

### Key Takeaway

Embeddings turn raw inputs into geometry.

By learning representation spaces aligned with the task, neural networks make complex problems easier to solve.
