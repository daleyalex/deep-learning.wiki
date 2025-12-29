## Normalization Layers

As neural networks become deeper, training can become unstable even with good initialization.  
Normalization layers help stabilize learning by controlling how activations behave as they flow through the network.

---

### Why Normalization Is Needed

During training, the distribution of activations can shift as earlier layers update their weights.

This causes:
- Unstable gradients
- Slower convergence
- Sensitivity to learning rate choices

Normalization reduces this instability by keeping activations in a predictable range.

---

### Batch Normalization (BatchNorm)

Batch Normalization normalizes activations using statistics computed across a mini-batch.

Intuition:
- Each layer sees inputs with a consistent scale
- Learning becomes less sensitive to initialization
- Higher learning rates become possible

Effects:
- Faster convergence
- Reduced internal covariate shift
- Implicit regularization due to batch noise

BatchNorm works best when:
- Batch sizes are reasonably large
- Training and inference behavior are carefully handled

---

### Layer Normalization (LayerNorm)

Layer Normalization normalizes activations within a single data sample rather than across a batch.

Intuition:
- Each sample is normalized independently
- Behavior is consistent between training and inference
- No dependence on batch size

LayerNorm is especially useful for:
- Sequence models
- Transformers
- Small or variable batch sizes

---

### BatchNorm vs LayerNorm

Key differences:
- BatchNorm depends on batch statistics
- LayerNorm depends only on per-sample statistics
- BatchNorm introduces stochasticity
- LayerNorm is deterministic

As a result:
- CNNs often prefer BatchNorm
- Transformers rely on LayerNorm

---

### Why Normalization Stabilizes Training

Normalization stabilizes training by:
- Preventing activations from exploding or vanishing
- Making gradient flow more predictable
- Reducing sensitivity to initialization
- Allowing deeper networks to train reliably

Normalization does not increase model capacity.  
It improves how efficiently that capacity can be trained.

---

### Key Takeaway

Normalization layers do not change what a network can represent.  
They change how easily it can learn.

Stable activations lead to stable gradients, and stable gradients lead to successful training.
