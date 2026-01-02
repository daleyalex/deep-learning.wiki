## Normalization Layers

As neural networks become deeper, training can become unstable even with good initialization.  
Normalization layers stabilize learning by controlling how activations behave as they flow through the network.

---

### Why Normalization Is Needed

During training, the distribution of activations shifts as earlier layers update their weights.

This leads to:
- Unstable gradients
- Slower convergence
- High sensitivity to learning rate choices

Normalization reduces this instability by keeping activations within a predictable range.

---

## Batch Normalization (BatchNorm)

Batch Normalization normalizes activations using statistics computed across a mini-batch.

**Intuition**
- Each layer sees inputs with consistent scale
- Learning becomes less sensitive to initialization
- Higher learning rates become possible

**Effects**
- Faster convergence
- Improved gradient flow
- Implicit regularization from batch noise

BatchNorm works best when:
- Batch sizes are reasonably large
- Training and inference behavior are handled carefully

<img width="500" height="300" src="https://github.com/user-attachments/assets/0d95c3df-a9b9-47c6-8cb6-7a5053904b78" />

Batch normalization is applied between the linear transformation and the activation function.

---

### BatchNorm: Computation Steps

**Step 1: Linear transformation**

z = W a^(l-1) + b

**Step 2: Compute batch statistics**

mean_batch = mean(z over batch)  
var_batch = variance(z over batch)

Statistics are computed per feature across the mini-batch.

**Step 3: Normalize**

z_norm = (z - mean_batch) / sqrt(var_batch + eps)

**Step 4: Scale and shift (learned)**

y = gamma * z_norm + beta

**Step 5: Apply activation**

a^(l) = g(y)

---

### Training vs Inference (BatchNorm)

During training:
- Batch statistics are computed from the mini-batch

During inference:
- Running averages of mean and variance are used

---

### Key Intuition (BatchNorm)

Batch normalization stabilizes signal propagation by keeping activations well-scaled.

It improves optimization, not expressive power.

---

## Layer Normalization (LayerNorm)

Layer Normalization normalizes activations **within a single example**, not across a batch.

**Intuition**
- Each sample is normalized independently
- Behavior is identical during training and inference
- No dependence on batch size

LayerNorm is especially useful for:
- Sequence models
- Transformers
- Small or variable batch sizes

<img width="500" height="300" src="https://github.com/user-attachments/assets/3b1fc4fc-6440-4e3b-9dbb-0f09aa566319" />

Layer normalization is applied between the linear transformation and the activation function.

---

### LayerNorm: Computation Steps

**Step 1: Linear transformation**

z = W a^(l-1) + b

**Step 2: Compute feature statistics**

mean_layer = mean(z across features)  
var_layer = variance(z across features)

**Step 3: Normalize**

z_norm = (z - mean_layer) / sqrt(var_layer + eps)

**Step 4: Scale and shift (learned)**

y = gamma * z_norm + beta

**Step 5: Apply activation**

a^(l) = g(y)

---

### Why Layer Normalization Works

Layer normalization:
- Stabilizes activations per example
- Is independent of batch size
- Works well for sequential and attention-based models

It improves optimization stability rather than model capacity.

---

## BatchNorm vs LayerNorm

Key differences:
- BatchNorm depends on batch statistics
- LayerNorm depends only on per-sample statistics
- BatchNorm introduces stochasticity
- LayerNorm is deterministic

As a result:
- CNNs often prefer BatchNorm
- Transformers rely on LayerNorm

---

## Why Normalization Stabilizes Training

Normalization stabilizes training by:
- Preventing activations from exploding or vanishing
- Making gradient flow predictable
- Reducing sensitivity to initialization
- Enabling deeper networks to train reliably

Normalization does not increase model capacity.  
It improves how efficiently that capacity can be trained.

---

## Where Normalization Fits in a Layer

A typical layer follows:

linear → normalize → activate

---

### Why This Ordering Matters

**Linear transformation**

z = W a^(l-1) + b

- Mixes features
- Scales features
- Shifts distributions

This is where most instability is introduced.

**Normalization**
- Stabilizes scale and offset
- Resets statistics at the layer boundary

**Activation**
- Applies nonlinearity without saturating too early

Normalization is preventive, not corrective.

---

## What Normalization Removes vs Preserves

<img width="500" height="300" src="https://github.com/user-attachments/assets/41be11f2-c84a-47c9-b63c-516091e7f4bb" />

**Removes**
- Arbitrary scale
- Arbitrary offset
- Batch- or layer-specific drift

**Preserves**
- Relative feature relationships
- Directional structure in representation space
- Relative importance between features

Any useful scale or shift can be reintroduced via learned gamma and beta.

---

## What Normalization Acts As a Counterweight To

Normalization counteracts instability introduced by:
- Initialization
- Depth
- Learning rate
- Gradient scale imbalance
- Feature scale mismatch
- Internal distribution drift
- Batch-level noise (BatchNorm)

---

## What Normalization Does Not Do

Normalization does not:
- Increase model capacity
- Learn task semantics
- Replace good architectures
- Fix bad data

It stabilizes optimization, not expressiveness.

---

## Final Takeaway

Normalization layers do not change what a network can represent.  
They change how easily it can learn.

Stable activations lead to stable gradients,  
and stable gradients make deep learning possible.
