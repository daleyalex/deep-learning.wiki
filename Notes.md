
### Part I: Foundations 

a. Representations and partitioning

b. Activation functions

c. Loss functions

d. Initialization & signal propagation

     . Why random initialization matters
     . Xavier / He initialization (intuition, not formulas)
     . Vanishing & exploding gradients (before optimizers exist)

e. Normalization layers
     . BatchNorm, LayerNorm (intuition, not math)
     . Why normalization stabilizes training

### Part II: Training & Optimization

a. Gradient descent 

b. Gradient descent with momentum

c. RMSProp

d. Adam

e. Learning rate schedules

     . Warm-up
     . Decay
     . Cosine schedules
     . Why learning rate matters more than optimizer choice

f. Batch size & stochasticity

     . SGD noise as implicit regularization
     . Mini-batch vs full-batch behavior

### Part III: Generalization

a. Overfitting

b. Regularization

c. Data augmentation

     . Why it works
     . Why it often beats architectural changes

d. Implicit regularization

     . Why overparameterized models generalize
     . SGD bias

e. Bias–variance tradeoff (modern view)

### Part IV: Architectures

a. Inductive bias & architecture choice

     . CNNs → locality & translation invariance
     . RNNs → sequence dependence
     . Transformers → global attention

b. CNNs

c. RNNs

d. Transformers

e. Embeddings & representation spaces

     . Token embeddings
     . Positional encodings
     . Learned vs fixed representations

### Part V: Practice & Systems

a. Debugging models

b. Scaling

c. Evaluation

d. End-to-end project

e. Evaluation metrics & calibration

     . Accuracy vs precision/recall/F1
     . Confidence vs correctness
     . When accuracy lies

f. Data & distribution shift

     . Train vs test mismatch
     . Out-of-distribution inputs

g. Interpretability & limitations

     . Saliency, attention ≠ explanation
     . What models cannot know
     . Failure modes

Each section expands on the core ideas introduced here, showing how they are applied in practice across different architectures and learning scenarios.