# Single-Layer Perceptron
* A single layer perceptron is a neural network with **one weight layer** that **maps input features directly to output neurons** using a linear decision function.

* The single layer preceptron considered as the **basic building block of Artificial Neural Network(ANN's)**, serving as the **simplest form of a neuron** or a complete, elementary ANN that learns linear separations, forming the foundation for more complex multi-layer perceptrons (MLPs) and deep learning models.

* A single layer perceptron works by computing a weighted sum of inputs, adding a bias, applying a threshold activation function, and updating weights iteratively to learn a linear decision boundary.

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/47441c8f-e0e9-472a-85b3-caa5ced51250" />

## Features of a Single-Layer Perceptron

A Single Layer Perceptron (SLP) is the most basic form of a neural network. Below are its key features,

### Core Features

* A single layer perceptron has only one trainable weight layer and no hidden layers.

* It is a linear classifier that learns a straight-line decision boundary.

* It performs binary classification with outputs 0 or 1.

* It uses a step (threshold) activation function for decision making.

* It consists of weights and a bias to compute the output.

### Learning Characteristics

* It follows a supervised learning approach using labeled data.

* Weight updates occur only when a prediction error happens.

* Training is done iteratively over multiple epochs.

* It converges quickly if the data is linearly separable.

### Computational Features

* It has a simple and easy-to-implement architecture.

* It requires low computational power and memory.

* It produces deterministic outputs after training.

### Capability & Limitation Features

* It can correctly implement AND and OR logic gates.

* It cannot solve XOR problems due to non-linear separability.

* It can learn only one decision boundary (hyperplane).

## Working of a Single-Layer Perceptron

A Single Layer Perceptron (SLP) works by learning a linear decision boundary that separates two classes using a weighted sum + bias + activation function.

`Inputs → Weights → Weighted Sum (Update weights - learning) → Bias → Activation → Output`

## Pre-defined Single Layer Perceptron (SLP)

A pre-defined single layer perceptron is a ready-made, optimized implementation of the perceptron algorithm provided by machine-learning libraries (most commonly scikit-learn). It performs linear binary classification without hidden layers, just like the manual perceptron—but with better optimization and stability.4

`from sklearn.linear_model import Perceptron`

`model = Perceptron(max_iter=1000, eta0=0.1)`
`model.fit(X, y)`
`predictions = model.predict(X)`

### How it works

* Initialize weights & bias internally (optimized defaults).

* Compute linear score: z=w⋅x+b

* Apply threshold to predict class (0/1).

* Update weights using an optimized rule (hinge-loss style).

* Repeat for epochs until convergence or max iterations.


## Code implementation of Pre-defined Single Layer Perceptron for AND, OR and XOR operations

`from sklearn.linear_model import Perceptron`

[Colab Notebook](https://github.com/Shahilasulthana/DeepLearning/blob/main/Pre_defined_SUP.ipynb)

### Output for AND, OR and XOR-ed data using Single Layer Perceptron

<img width="1681" height="459" alt="image" src="https://github.com/user-attachments/assets/c801fa92-fb07-4eae-9dc9-278556813f01" />


## Manual Single-Layer Perceptron

A manual single layer perceptron is a supervised linear classification model that is implemented from scratch, where the weight updates, bias adjustment, learning rate, and training iterations are explicitly coded by the user to understand the perceptron learning process.

## Code implementation of manually built Single Layer Perceptron for AND, OR and XOR operations

<img width="687" height="447" alt="image" src="https://github.com/user-attachments/assets/8c5f795f-f72b-4ef8-bce8-1e71a83c3df6" />

[Colab Notebook](https://github.com/Shahilasulthana/DeepLearning/blob/main/Manual_SUP.ipynb)

### Output for AND, OR and XOR-ed data using Single Layer Perceptron

<img width="1693" height="449" alt="image" src="https://github.com/user-attachments/assets/72fe01ad-505c-4e30-998d-738464d42571" />

## Difference between Pre-defined and manual Single-Layer Perceptron

<img width="934" height="683" alt="image" src="https://github.com/user-attachments/assets/eaf64115-4f11-4157-9c26-833170d7b44b" />
<img width="856" height="451" alt="image" src="https://github.com/user-attachments/assets/b27f0daf-1065-4637-a70a-4236edbac1de" />

## Conclusion

The single layer perceptron is a simple supervised learning model that can be used only for binary classification tasks involving linearly separable data. It works by learning a single linear decision boundary using weights and a bias, making it effective for basic problems such as AND and OR logic gates. However, due to the absence of hidden layers and non-linear activation functions, it cannot handle non-linearly separable problems such as XOR or complex real-world patterns. While easy to implement and computationally efficient, the single layer perceptron is mainly suitable for educational purposes and simple classification scenarios, and more advanced models like multi-layer perceptrons are required for complex tasks.








                          
