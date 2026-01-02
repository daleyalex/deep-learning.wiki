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

<img width="500" height="300" alt="ChatGPT Image Jan 2, 2026, 08_55_38 PM" src="https://github.com/user-attachments/assets/0d95c3df-a9b9-47c6-8cb6-7a5053904b78" />


Batch normalization is applied between the linear transformation and the activation function.

---

### Step 1: Linear transformation

z = W a^(l-1) + b

---

### Step 2: Compute batch statistics

mean_batch = mean(z over batch)  
var_batch = variance(z over batch)

These are computed per feature across the mini-batch.

---

### Step 3: Normalize

z_norm = (z - mean_batch) / sqrt(var_batch + eps)

This forces activations to have approximately zero mean and unit variance.

---

### Step 4: Scale and shift (learned)

y = gamma * z_norm + beta

gamma and beta are learnable parameters.

They allow the network to control how much normalization is applied.

---

### Step 5: Apply activation

a^(l) = g(y)

The activation function is applied after batch normalization.

---

### Training vs Inference

During training:
- mean_batch and var_batch are computed from the mini-batch

During inference:
- running_mean and running_var are used instead

---

### Key intuition

Batch normalization stabilizes signal propagation by keeping activations well-scaled.

It improves optimization, not expressive power.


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
<img width="500" height="300" alt="ChatGPT Image Jan 2, 2026, 08_55_54 PM" src="https://github.com/user-attachments/assets/3b1fc4fc-6440-4e3b-9dbb-0f09aa566319" />

## Layer Normalization (GitHub-friendly)

Layer normalization is applied between the linear transformation and the activation function.

Unlike batch normalization, it normalizes **across features within a single example**, not across the batch.

---

### Step 1: Linear transformation

z = W a^(l-1) + b

---

### Step 2: Compute feature statistics

For each example:

mean_layer = mean(z across features)  
var_layer = variance(z across features)

These statistics are computed independently for each sample.

---

### Step 3: Normalize

z_norm = (z - mean_layer) / sqrt(var_layer + eps)

This normalizes the activations within a layer for a single example.

---

### Step 4: Scale and shift (learned)

y = gamma * z_norm + beta

gamma and beta are learnable parameters per feature.

They restore representational flexibility.

---

### Step 5: Apply activation

a^(l) = g(y)

The activation function is applied after normalization.

---

### Why Layer Normalization Works

Layer normalization:
- Stabilizes activations per example
- Is independent of batch size
- Works well with sequential models

It improves optimization stability rather than model capacity.

---

### Key Takeaway

Layer normalization keeps each example well-scaled.

It removes batch dependence and is ideal for RNNs and Transformers.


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
