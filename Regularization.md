# What is overfitting ?

Overfitting occurs when a machine learning or deep learning model learns the training data too well, including its **noise and random fluctuations**, and as a result **fails to perform well on new (unseen) data**.

In other words, Overfitting is a condition where a model performs **very well on training data but poorly on test or real-world data**.

Overfitting occurs due to low bias(error caused by overly simple assumptions in a model) and high variance(error due to excessive sensitivity of a model to training data.)

<img width="833" height="624" alt="image" src="https://github.com/user-attachments/assets/27d2adb0-9d36-4894-bd59-9465a6f958f5" />

## How to prevent Overfitting ?

Using various Regularization techniques.

<img width="3366" height="2880" alt="image" src="https://github.com/user-attachments/assets/6fac55e2-c236-4791-af2d-e34b62fe9923" />


# What is Regularization ?

Regularization is a technique used to **prevent overfitting** in deep learning models by **adding a penalty term to the loss function**. This penalty discourages complex models, thereby increasing bias slightly and reducing variance, which improves generalization performance.
When completely new data from the problem domain is fed as an input into deep learning models, regularization is a collection of strategies that can assist prevent overfitting in neural networks and improve their accuracy by modifying the learning procedure slightly such that the model generalizes more successfully. The model then performs better on the unobserved data as a result.

<img width="800" height="354" alt="image" src="https://github.com/user-attachments/assets/0057d127-a47e-46d2-aad6-300750724939" />

## Why Regularization?

**Prevents overfitting**: Adds constraints to the model to reduce the risk of memorizing noise in the training data.
**Improves generalization**: Encourages simpler models that perform better on new, unseen data.

Through Regularization the bigger coefficient input parameters receive a "penalty", which ultimately reduces the variance of the model, and particularly in deep learning the nodes' weight matrices are penalized. With regularization, a more optimized and better accurate model for better output is achieved.

Regularization is mainly used to solve the problem of overfitting.

### ❌ Without Regularization

* Model fits training data too closely
* Learns noise instead of patterns
* Performs poorly on new/unseen data

### ✅ With Regularization

* Controls model complexity
* Keeps weights small and stable
* Improves performance on test data

‍Normally, a model minimizes:

> Loss = Error

With regularization:

> Loss = Error + 𝜆 × Penalty

Where:

λ (lambda) = regularization strength

Higher λ → simpler model

Lower λ → complex model

## Types of Regularization 

1. L1 Regularization (Lasso)
2. L2 Regularization (Ridge)
3. Elastic Net Regularization
4. Dropout Regularization
5. Early Stopping
6. Data Augmentation
7. Batch Normalization
8. Weight Constraint Regularization

Let's discuss all types of regularization below 

## 1. Lasso / L1 Regularization

Lasso Regularization (Least Absolute Shrinkage and Selection Operator) is a regularization technique that adds the absolute value of model weights as a penalty to the loss function.

### How it Works

* Lasso penalizes large weights by adding their absolute values to the loss
* This forces some weights to become exactly zero
* As a result, the model automatically selects important features

### Mathematical form

<img width="686" height="211" alt="image" src="https://github.com/user-attachments/assets/98f1ed60-8584-4ca5-a084-879d0acf0622" />

Lasso (L1): Can make weights exactly zero

## 2. Ridge / L2 Regularization (Ridge)

L2 Regularization, also called Ridge Regularization, is a technique used to reduce overfitting by adding the square of the model weights as a penalty to the loss function.

### How it works

* Penalizes large weights more strongly (because of squaring)
* Shrinks weights towards zero, but never exactly zero
* Keeps all features in the model

### Mathematical Form

<img width="669" height="223" alt="image" src="https://github.com/user-attachments/assets/6e346b79-0327-4857-b03c-06fe0a9724a6" />

Ridge (L2): Shrinks weights but keeps all features instead of making weights as zero

## 3. Elastic Net Regularization

Elastic Net Regression is a regularization technique that combines both L1 (Lasso) and L2 (Ridge) regularization.
It overcomes the limitations of using Lasso or Ridge alone by balancing feature selection and model stability.

### Why Elastic Net is Needed

**Lasso (L1)** may select only one feature from a group of correlated features
**Ridge (L2)** keeps all features but cannot eliminate irrelevant ones
  Elastic Net combines both benefits

### How It Works

Elastic Net adds two penalty terms to the loss function:

* Absolute value of weights (L1)
* Square of weights (L2)

### Mathematical form

<img width="753" height="228" alt="image" src="https://github.com/user-attachments/assets/1105fa76-3ed4-46f6-aff0-106e1745fe47" />

It combines both L1 and L2 penalties to perform feature selection while maintaining model stability and reducing overfitting.

## 4. Dropout Regularization

Dropout regularization is a technique that randomly deactivates neurons during training to prevent overfitting and improve generalization in deep learning models.

<img width="1101" height="430" alt="image" src="https://github.com/user-attachments/assets/c7577034-431c-4f95-8b15-1bc87327d119" />

### How Dropout Works

During each training iteration:

* Some neurons are randomly turned off
* Their connections are temporarily removed
* Each iteration trains a different sub-network
* During testing, all neurons are used, but outputs are scaled

### Mathematical Intuition

<img width="842" height="251" alt="image" src="https://github.com/user-attachments/assets/3c6ac1fc-dfb7-4703-9b32-805c39ec8eac" />

It deactivates neurons during training to prevent overfitting and improve generalization in deep learning models.

## 5. Early Stopping

Early stopping is a regularization technique that stops model training when validation performance no longer improves, thereby preventing overfitting. It halts training at the optimal time—before the model starts to overfit the training data.

<img width="550" height="511" alt="image" src="https://github.com/user-attachments/assets/a389eb8e-efde-4b3a-8a95-b3a8c437a18e" />

### How Early Stopping Works

* The model is trained for multiple epochs
* Training loss keeps decreasing
* Validation loss is monitored
* When validation loss stops improving or starts increasing, training is stopped

➡️ This prevents the model from memorizing the training data.

Early Stopping stops training when generalization is best, not when training error is lowest.


## 6. Data Augmentation

Data Augmentation is a regularization technique used mainly in deep learning to increase the size and diversity of training data by creating modified versions of existing data.

### Why Data Augmentation is Needed

* Real-world data is often limited
* Models may memorize small datasets
* Augmentation exposes the model to new variations

### How Data Augmentation Works

Instead of collecting new data, we apply transformations to existing data:

* Rotate
* Flip
* Scale
* Crop
* Add noise
* Change brightness/contrast

These transformations do not change the label, only the appearance.

<img width="700" height="416" alt="image" src="https://github.com/user-attachments/assets/efc3f731-419a-4067-ab2f-d7ca9f7cab83" />

Data augmentation is a regularization technique that artificially increases training data by applying transformations to existing data, thereby improving model generalization and reducing overfitting.

## 7. Batch Normalization

Batch Normalization (BatchNorm) is a technique used in deep learning to normalize the inputs of each layer so that they have zero mean and unit variance, which helps in faster and more stable training.

<img width="898" height="379" alt="image" src="https://github.com/user-attachments/assets/7a0daf3b-ab8a-4f1a-9ea2-53697cf34fa4" />

### Why Batch Normalization is Needed

* During training, the distribution of activations keeps changing
* This slows down learning and makes training unstable
* Batch normalization stabilizes these distributions

### How Batch Normalization Works

For each mini-batch:

* Compute mean and variance
* Normalize the activations
* Apply scaling (γ) and shifting (β) parameters
<img width="198" height="156" alt="image" src="https://github.com/user-attachments/assets/4633663c-941a-4514-803a-a8a24b8789dc" />

## 8. Weight Constraint Regularization

Weight constraint regularization is a technique used in machine learning and deep learning to limit the magnitude of model weights during training, preventing them from becoming too large.

### How Weight Constraint Regularization Works

* Sets a hard constraint on weights
* After each update, weights are clipped or normalized
* Ensures weights stay within a predefined range

### Max-Norm Constraint

<img width="607" height="163" alt="image" src="https://github.com/user-attachments/assets/c8b2d69d-e82d-44c3-992d-b2b96248d9c4" />

Weight constraint regularization limits the magnitude of model weights during training to reduce overfitting and improve training stability.

## Conclusion 

Regularization plays a crucial role in machine learning and deep learning by controlling model complexity and preventing overfitting.
When models become too complex, they tend to memorize training data, leading to poor performance on unseen data.

Techniques such as L1 (Lasso), L2 (Ridge), and Elastic Net add penalty terms to the loss function to restrict large weights and manage the bias–variance trade-off.
Methods like Dropout, Early Stopping, Data Augmentation, Batch Normalization, and Weight Constraints act as implicit or architectural regularizers that improve generalization without directly modifying the loss function.

Overall, regularization improves model robustness, stability, and generalization, ensuring that models perform well not only on training data but also in real-world scenarios.
Choosing the right regularization technique depends on the model type, dataset size, and problem complexity.