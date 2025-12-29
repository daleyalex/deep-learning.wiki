## Inductive Bias and Architecture Choice

Inductive bias refers to the assumptions a model makes about the structure of the problem before seeing any data.

Architecture choice determines which patterns are easy for the model to learn and which are hard.

---

### What Is Inductive Bias

Every learning algorithm has bias.

Inductive bias answers the question:
- What kinds of patterns does the model expect the data to contain?

These biases are not learned from data.  
They are built into the model design.

---

### Why Inductive Bias Matters

Without inductive bias:
- The model must learn everything from scratch
- More data is required
- Generalization becomes harder

With the right inductive bias:
- Learning becomes more efficient
- Generalization improves
- Less data is needed

Good architectures align model assumptions with the structure of the task.

---

### Architecture as Bias

Different architectures encode different assumptions:

- Fully connected networks assume all inputs interact equally
- Convolutional networks assume locality and translation invariance
- Recurrent networks assume sequential dependence
- Transformers assume global interactions via attention

These assumptions guide how representations are formed.

---

### Convolutional Neural Networks (CNNs)

CNNs encode strong inductive biases for spatial data.

They assume:
- Nearby inputs are more related than distant ones
- Patterns repeat across space
- The same feature can appear in different locations

These biases make CNNs highly effective for images and vision tasks.

---

### Recurrent Neural Networks (RNNs)

RNNs encode inductive bias for sequential data.

They assume:
- Order matters
- Past inputs influence future predictions
- Information flows through time

This makes them suitable for time series and sequential modeling.

---

### Transformers

Transformers use attention to model relationships between all elements.

They assume:
- Any input can interact with any other input
- Relationships are learned dynamically
- Sequence structure can be modeled without recurrence

This bias favors flexibility and global context.

---

### Choosing the Right Architecture

Architecture choice should reflect:
- The structure of the data
- The type of invariances expected
- The scale of the problem
- Available data and compute

A mismatched architecture forces the model to learn structure the hard way.

---

### Key Takeaway

Architectures are not neutral.

They encode assumptions about the world.  
Choosing the right inductive bias makes learning easier and generalization stronger.
