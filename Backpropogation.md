# Backpropogation
Backpropagation (Backward Propagation of Errors) is the core algorithm for training neural networks, efficiently calculating **how much each weight and bias contributes to the network's error (loss) and adjusting them backward through the layers to improve accuracy**, using calculus's chain rule with gradient descent to minimize errors over time in Supervised Learning. It's how deep learning models learn complex patterns by iteratively correcting mistakes from the output layer back to the input, making automated learning possible

It tells the network:

> _❝ How wrong the prediction is, and how to adjust each weight to reduce the error ❞_

In simple words:

_**Forward pass** → make a prediction_

_**Backward pass (backpropagation)** → fix mistakes by updating weights_

<img width="980" height="542" alt="image" src="https://github.com/user-attachments/assets/5c4cf1b2-9f6d-4878-a3ef-ebc448a750d8" />

## The training process has 4 main steps:

* Forward Propagation
* Loss Calculation
* Backward Propagation
* Weight Update (Gradient Descent)

### 1️⃣. Forward Propagation (Prediction Phase)
This is where the network predicts output.

****What happens ?****

* Input features go into the network
* Each neuron does:
> weighted_sum = (w₁x₁ + w₂x₂ + ... + b)

> output = activation(weighted_sum)
* Final layer gives the predicted output (ŷ)

### 2️⃣. Loss Function (Error Measurement)

_❝ How wrong is the prediction? ❞_

This is measured using a Loss Function.

`Loss=(y−y^​)2`

y = actual output

ŷ = predicted output

Lower loss = better model

### 3️⃣. Backward Propagation

Backpropagation:

* Starts from the output layer
* Moves backwards
* Computes gradients for each weight

<img width="568" height="211" alt="image" src="https://github.com/user-attachments/assets/6d62c2bc-2654-438a-aa49-78d3ce897d14" />

<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/9c6f229f-d99d-4284-a8ad-54ff09ad11f0" />

For each layer:

1. Compute error at output
2. Pass error backward
3. Calculate gradient for:
     * weights
     * biases​
### 4️⃣ Weight Update (Learning Step)

Once gradients are known, weights are updated using Gradient Descent.

<img width="829" height="402" alt="image" src="https://github.com/user-attachments/assets/2d1275c9-3679-4bda-8a51-71db2d828000" />


## Building a neural network that performs Backpropogation from scratch :

The dataset used here is the IRIS Classification datasest

[Backpropogation implemented from Scratch](https://github.com/Shahilasulthana/DeepLearning/blob/main/BP_from_scratch.ipynb)

### Final predicted output for various inputs given

<img width="641" height="421" alt="image" src="https://github.com/user-attachments/assets/8d0f58b5-a85b-4a0a-a22c-16c25a251f04" />

🦋 Let yourself evolve 