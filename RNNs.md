## Recurrent Neural Networks (RNNs)

Recurrent Neural Networks are designed for sequential data where order and temporal dependencies matter.

They introduce recurrence, allowing information from previous inputs to influence current predictions.

---

### Why RNNs Exist

Many problems involve sequences rather than independent inputs.

Examples:
- Time series
- Text
- Speech
- Sensor data

RNNs are built to model how information evolves over time.

---

### Recurrence and State

An RNN maintains a hidden state that is updated at each time step.

Intuition:
- The hidden state acts as memory
- Past inputs influence future outputs
- Information flows forward through time

This allows the network to model temporal dependencies.

---

### Parameter Sharing Across Time

RNNs reuse the same parameters at every time step.

Intuition:
- The same transformation applies at each point in the sequence
- The model can process sequences of varying length
- Temporal patterns are learned consistently

This parameter sharing is essential for sequence modeling.

---

### Learning Temporal Patterns

RNNs can learn:
- Short-term dependencies
- Temporal patterns
- Sequential structure

However, basic RNNs struggle with long-term dependencies.

---

### Vanishing and Exploding Gradients

Training RNNs involves backpropagation through time.

This can lead to:
- Vanishing gradients, where early time steps learn slowly
- Exploding gradients, where updates become unstable

These issues make deep or long-sequence RNNs difficult to train.

---

### Gated RNNs

Gated architectures introduce mechanisms to control information flow.

Examples:
- LSTM
- GRU

Gates allow the network to:
- Retain important information
- Forget irrelevant information
- Learn longer-term dependencies

---

### Limitations of RNNs

RNNs have fundamental limitations:
- Sequential computation limits parallelism
- Long-range dependencies remain difficult
- Training can be slow

These limitations motivate alternative architectures.

---

### Key Takeaway

RNNs encode an inductive bias for sequential data.

They are powerful for modeling temporal structure, but their limitations led to the development of more scalable sequence models.
