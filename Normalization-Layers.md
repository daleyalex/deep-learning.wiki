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

This enforces approximately zero mean and unit variance.

**Step 4: Scale and shift (learned)**

y = gamma * z_norm + beta

gamma and beta are learnable and restore representational flexibility.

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

Layer Normalization normalizes activations **within a single example**, rather than across a batch.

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

Statistics are computed independently per sample.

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

Each step has a distinct role.

---

### What the Linear Transformation Does

z = W a^(l-1) + b

The linear step:
- Mixes features via weighted sums
- Scales features via weights
- Shifts features via bias

This is where most instability is introduced:
- Large weights amplify signals
- Many summed inputs increase variance
- Biases shift distributions

As a result, z can have wildly different statistics across layers.

---

### Why Normalize After the Linear Step

Normalization must act on the raw signal produced by the weights.

If normalization were applied before the linear step:
- The linear transformation would immediately undo it
- Scale and shift would reappear
- The wrong interface would be stabilized

Normalization belongs at the boundary between transformations.

---

### Why Normalize Before the Activation

Activations are nonlinear and often saturating.

Examples:
- Sigmoid squashes large magnitudes
- ReLU discards negative values

If normalization were applied after activation:
- Information may already be lost
- Saturation may already have occurred
- Gradients may already be damaged

Normalization is preventive, not corrective.

---

### Preventing Saturation Is Key

If z becomes too large or too small:
- Activations saturate
- Gradients approach zero
- Learning stalls

Normalization keeps z in a range where:
- Activations remain responsive
- Gradients remain healthy

Once saturation occurs, normalization cannot undo it.

---

## What Normalization Removes vs Preserves

<img width="500" height="300" src="https://github.com/user-attachments/assets/41be11f2-c84a-47c9-b63c-516091e7f4bb" />

**Normalization removes**
- Arbitrary scale
- Arbitrary offset
- Batch- or layer-specific drift

These are nuisance degrees of freedom caused by:
- Initialization
- Parameter updates
- Network depth
- Batch composition

**Normalization preserves**
- Relative feature relationships
- Directional structure in representation space
- Which features are large or small relative to others

Crucially, the model can reintroduce any useful scale or shift using learned gamma and beta.

---

## What Does Normalization Act As a Counterweight To?

Normalization acts as a stabilizing force against multiple sources of instability in deep neural networks — not just initialization and depth.

---

### 1. Initialization

Weight initialization sets the initial scale of activations.

Without normalization:
- Poor initialization can cause exploding or vanishing activations
- Early layers may saturate before learning starts

With normalization:
- Arbitrary scale and offset from initialization are removed
- Training becomes less sensitive to how weights were initialized

Effect:  
Initialization matters less because normalization recenters and rescales activations every step.

---

### 2. Depth

Each layer:
- Mixes features
- Sums many inputs
- Applies nonlinearities

As depth increases:
- Variance compounds
- Distributions drift layer by layer

Normalization:
- Resets activation statistics at each layer
- Prevents variance from exploding or vanishing across depth

Effect:  
Each layer receives a statistically stable input.

---

### 3. Learning Rate

Large learning rates:
- Cause large weight updates
- Lead to sudden shifts in activation distributions
- Can destabilize training

Normalization:
- Dampens the effect of large parameter updates
- Keeps activations in a safe range

Effect:  
Normalization often allows much higher learning rates.

---

### 4. Gradient Scale and Flow

Without normalization:
- Some layers receive huge gradients
- Others receive tiny gradients
- Optimization becomes uneven and brittle

Normalization:
- Keeps activations in ranges where derivatives are well-behaved
- Makes gradient magnitudes more uniform across layers

Effect:  
More predictable and stable gradient flow.

---

### 5. Feature Scale Mismatch

Different features can have:
- Different natural scales
- Different variances
- Different dynamic ranges

Normalization:
- Removes scale dominance
- Forces features to compete based on relative importance

Effect:  
Better feature learning and more balanced representations.

---

### 6. Internal Distribution Drift During Training

As weights update:
- Earlier layers change
- Downstream layers see shifting input distributions

Normalization:
- Reduces how much downstream layers are affected by upstream changes
- Makes training more modular and stable

---

### 7. Batch-to-Batch Noise (BatchNorm only)

BatchNorm introduces:
- Controlled stochasticity
- Slight randomness in normalization statistics

Effect:  
Acts as implicit regularization and reduces overfitting.

---

## What Normalization Does Not Do

Normalization does not:
- Increase model capacity
- Learn task semantics
- Replace good architectures
- Fix bad data

It stabilizes optimization, not expressiveness.

---

## One-Line Intuition

Normalization counteracts instability introduced by initialization, depth, learning rate, feature scale, and training dynamics — allowing learning to focus on structure rather than scale.

---

### Final Takeaway

Normalization layers do not change what a network can represent.  
They change how easily it can learn.

Stable activations lead to stable gradients,  
and stable gradients make deep learning possible.
