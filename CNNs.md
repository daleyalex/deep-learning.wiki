## Convolutional Neural Networks (CNNs)

Convolutional Neural Networks are designed for data with spatial structure, such as images.

They encode strong inductive biases that make them especially effective for visual tasks.

---

### Why CNNs Exist

Images have properties that fully connected networks ignore.

Key properties:
- Nearby pixels are more related than distant ones
- Visual patterns repeat across locations
- Objects can appear anywhere in the image

CNNs are built to exploit these properties directly.

---

### Local Connectivity

CNNs connect each neuron to a small local region of the input.

Intuition:
- Early layers detect simple patterns like edges
- Later layers combine these into more complex structures
- Spatial locality is preserved

This drastically reduces the number of parameters compared to fully connected layers.

---

### Weight Sharing

CNNs use the same set of weights across different spatial locations.

Intuition:
- A feature detector should work everywhere
- The same edge can appear in many places
- Learned features are reused across the image

Weight sharing enforces translation invariance.

---

### Hierarchical Feature Learning

CNNs learn features hierarchically:

- Early layers learn edges and textures
- Middle layers learn shapes and parts
- Deep layers learn objects and semantics

Each layer builds on the representations learned by the previous layer.

---

### Pooling and Downsampling

Pooling layers reduce spatial resolution.

Intuition:
- Small spatial shifts should not change predictions
- Reduces sensitivity to exact positions
- Improves robustness and efficiency

Pooling trades spatial precision for invariance.

---

### Why CNNs Generalize Well

CNNs generalize well because:
- They encode strong prior knowledge
- They reduce unnecessary degrees of freedom
- They focus learning on meaningful patterns

This allows CNNs to perform well even with limited data.

---

### Limitations of CNNs

CNNs struggle when:
- Long-range dependencies matter
- Global context is critical
- Input structure is not spatial

These limitations motivate other architectures like Transformers.

---

### Key Takeaway

CNNs succeed because they hard-code assumptions about spatial structure.

By aligning model design with the nature of images, CNNs make learning efficient and robust.
