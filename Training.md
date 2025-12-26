Training adjusts the model’s parameters to reduce the loss, a numerical measure of how far the model’s predictions are from the correct outputs.

During training, each layer in a neural network computes a weighted sum of its inputs and applies an activation function. The resulting activations are passed to the next layer.

Activation functions introduce non-linearity, allowing the network to represent complex functions that go beyond simple linear mappings. This non-linearity is what enables neural networks to model variation and structure in data, making learning possible across multiple layers.

A neural network represents a parameterized function that partitions the input space into regions and assigns outputs to those regions. Because many real-world input–output relationships cannot be represented by a single linear partition, the network must be able to create non-linear decision boundaries. Non-linear activation functions are what make this possible.

Each layer progressively identifies useful structure in the input and uses it to refine the partitioning of the input space. The final layer maps this transformed representation to the target output.

Each layer has weights and biases that are learned so as to produce progressively more useful representations of the input, in a way that reduces the loss at the final output layer.

Training is an iterative process in which the model repeatedly adjusts its parameters to make predictions closer to the labels, as measured by a loss function, by minimizing that loss.

In each training iteration, the loss is computed at the output, and backpropagation is used to determine how much each parameter (weight and bias) contributed to that loss, layer by layer.

Backpropagation answers the question:  
*How responsible was each parameter in the network for the final error?*

It begins by computing the gradient of the loss with respect to the parameters of the final layer, measuring how much that layer’s weights and biases contributed to the loss.

Formally, backpropagation begins by computing the gradients of the loss with respect to the parameters of the final layer:

$$
\frac{\partial \mathcal{L}}{\partial W^{(L)}}
\quad \text{and} \quad
\frac{\partial \mathcal{L}}{\partial b^{(L)}}.
$$

Backpropagation always starts by computing the gradient of the loss with respect to the pre-activation of the output layer,

$$
\frac{\partial \mathcal{L}}{\partial z},
$$

and then applies the chain rule to propagate gradients backward through earlier layers and their associated weights.

Conceptually, backpropagation starts by answering the question:  
*How wrong was the prediction?*

This “how wrong” signal is exactly what

$$
\frac{\partial \mathcal{L}}{\partial z}
$$

captures at the final layer.

