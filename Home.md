A neural network performs a mapping from inputs to outputs. It is fundamentally a parameterized function defined by weights and biases.

Formally, it represents a function

$$
f_\theta : x \rightarrow \hat{y},
$$

where $$x$$ is the input, $$\hat{y}$$ is the model’s prediction, and $$\theta$$ denotes the learned parameters.

<div style="display: flex; gap: 10px;">
<img style="width: 50%;" width="400" height="250" alt="ChatGPT Image Dec 26, 2025, 06_16_00 PM" src="https://github.com/user-attachments/assets/5aee02e4-4280-415f-95e6-e9ecea9e9050" />
<img style="width: 50%;" width="400" height="250" alt="ChatGPT Image Dec 26, 2025, 06_21_01 PM" src="https://github.com/user-attachments/assets/f1c5ed30-5e24-4c8a-925b-5b7937fb00a6" />
</div>

You can think of a neural network like a television.
The input 
$$𝑥$$ is the satellite signal, and the output 
$$\hat{y}$$ is the picture displayed on the screen.
The weights and biases act like tuning knobs on the TV—adjusting brightness, contrast, and alignment—shaping how the incoming signal is transformed into the final image.

<div style="display: flow-root;">
<img align="left" width="500" height="300" style="float: left; margin-right: 15px; width: 200px;" alt="ChatGPT Image Dec 26, 2025, 08_21_10 PM" src="https://github.com/user-attachments/assets/8fe1f62d-4018-432d-9d9e-2e44207abc69" />
<p>


A neural network consists of multiple layers, each with its own set of weights and biases that transform the input representation before passing it to the next layer. The final layer of a neural network is called the output layer, while all intermediate layers between the input and output are referred to as hidden layers.    
</p>
</div>


<hr align="center">





The two figures below illustrate the learning process in neural networks.

In image recognition, early layers learn low-level facial features such as edges, eyes, and noses. Deeper layers combine these features into more abstract face representations, and the final layer maps this representation to an identity.

Similarly, in digit classification, early layers learn strokes and simple shapes. These are then composed into higher-level digit representations, and the final layer assigns a digit label as the output.

<div style="display: flex; gap: 10px;">
<img style="width: 50%;" width="400" height="250" alt="ChatGPT Image Dec 26, 2025, 06_32_17 PM" src="https://github.com/user-attachments/assets/398115f9-dfe2-43b1-b331-05d485fe7cb7" />         
<img style="width: 50%;" width="400" height="250" alt="ChatGPT Image Dec 26, 2025, 06_32_50 PM" src="https://github.com/user-attachments/assets/dd9eadf3-ff68-4091-98c4-f301740affda" />
</div>


Each layer progressively identifies useful structure in the input and uses it to refine the partitioning of the input space. The final layer then maps this transformed representation to the target output. This hierarchical refinement can be seen in the figures above.

Importantly, the input space is not partitioned using simple linear boundaries, but through complex, non-linear patterns. To learn such patterns, neural networks must introduce non-linearity at every layer.

This non-linearity is introduced through an activation function, which is applied after the linear transformation defined by the layer’s weights and biases. Activation functions enable the network to model complex relationships that would be impossible using linear transformations alone.

<div style="display: flex; gap: 10px;">
  <img style="width: 50%;" width="400" height="250" alt="ChatGPT Image Dec 26, 2025, 06_32_04 PM" src="https://github.com/user-attachments/assets/c3af5b65-3e6d-41c4-8b62-7b0352d92172" /> <img style="width: 50%;" width="400" height="250" alt="ChatGPT Image Dec 26, 2025, 06_44_26 PM" src="https://github.com/user-attachments/assets/e84bffa8-37a6-4686-8385-56ae8e230a91" />
</div>


You can imagine the linear weights and bias computing an intermediate value of the form

z = W $$a^{(l-1)}$$ + b.
Here, $$a^{(l-1)}$$ denotes the output (activations) from the previous layer.
An activation function is then applied on top of this linear combination. For example, using the sigmoid activation, the output of the layer becomes $$\sigma(z)$$, where the sigmoid function is defined as $$\sigma(z) = \frac{1}{1 + e^{-z}}$$.

The sigmoid function squashes its input into the range $(0, 1)$, introducing non-linearity and allowing the network to model complex decision boundaries.

So far, we have developed a foundational understanding of neural networks. In the remaining sections of this wiki, we will build on this foundation and explore the following topics in greater depth:


<img align="left" width="500" height="800" alt="ChatGPT Image Dec 27, 2025, 12_32_57 AM" src="https://github.com/user-attachments/assets/b9ac7bed-b16d-4ab3-a802-3aedc6986a01" />

### Part I: Foundations 

a. <a href="https://github.com/daleyalex/deep-learning/wiki/Input-Representation-and-Partitioning"> Representations and partitioning </a>

b. <a href= "https://github.com/daleyalex/deep-learning/wiki/Activation-Functions"> Activation functions </a>

c. <a href= "https://github.com/daleyalex/deep-learning/wiki/Loss-Functions"> Loss functions </a>

d. <a href= "https://github.com/daleyalex/deep-learning/wiki/Initialization-&-Signal-Propagation"> Initialization & signal propagation </a>

e. <a href= "https://github.com/daleyalex/deep-learning/wiki/Normalization-Layers"> Normalization layers </a>

f. <a href= "https://github.com/daleyalex/deep-learning/wiki/Bias-and-Variance"> Bias and Variance

g. <a href= "https://github.com/daleyalex/deep-learning/wiki/Backprop-Math"> Backprop Math



### Part II: Training & Optimization

a. <a href="https://github.com/daleyalex/deep-learning/wiki/Gradient-Descent"> Gradient descent 

b. <a href ="https://github.com/daleyalex/deep-learning/wiki/Gradient-Descent-with-Momentum"> Gradient descent with momentum

c. <a href="https://github.com/daleyalex/deep-learning/wiki/RMSProp"> RMSProp

d. <a href="https://github.com/daleyalex/deep-learning/wiki/Adam"> Adam

e. <a href="https://github.com/daleyalex/deep-learning/wiki/Learning-rate-schedules"> Learning rate schedules

f. <a href= "https://github.com/daleyalex/deep-learning/wiki/Batch-Size-and-Stochasticity"> Batch size & stochasticity

### Part III: Generalization

a. <a href="https://github.com/daleyalex/deep-learning/wiki/Overfitting"> Overfitting

b. <a href="https://github.com/daleyalex/deep-learning/wiki/Regularization"> Regularization

c. <a href="https://github.com/daleyalex/deep-learning/wiki/Data-Augmentation"> Data augmentation

d. <a href="https://github.com/daleyalex/deep-learning/wiki/Implicit-regularization"> Implicit regularization

e. <a href="https://github.com/daleyalex/deep-learning/wiki/_new"> Bias–variance tradeoff (modern view)

### Part IV: Architectures

a. <a href="https://github.com/daleyalex/deep-learning/wiki/Inductive-bias-and-architecture-choice"> Inductive bias & architecture choice

b. <a href="https://github.com/daleyalex/deep-learning/wiki/CNNs"> CNNs

c. <a href="https://github.com/daleyalex/deep-learning/wiki/RNNs"> RNNs

d. <a href="https://github.com/daleyalex/deep-learning/wiki/Transformers"> Transformers

e. <a href="https://github.com/daleyalex/deep-learning/wiki/Embeddings-and-Representation-Spaces"> Embeddings & representation spaces


### Part V: Practice & Systems

a. <a href="https://github.com/daleyalex/deep-learning/wiki/Debugging-models"> Debugging models

b. <a href="https://github.com/daleyalex/deep-learning/wiki/Scaling"> Scaling

c. <a href="https://github.com/daleyalex/deep-learning/wiki/Evaluation"> Evaluation

d. <a href="https://github.com/daleyalex/deep-learning/wiki/Evaluation-metrics-&-calibration"> Evaluation metrics & calibration

e. <a href="https://github.com/daleyalex/deep-learning/wiki/Data-and-Distribution-Shift"> Data & distribution shift

f. <a href="https://github.com/daleyalex/deep-learning/wiki/Interpretability-and-Limitations"> Interpretability & limitations

g. End to End project (Under Construction)

Each section expands on the core ideas introduced here, showing how they are applied in practice across different architectures and learning scenarios.
