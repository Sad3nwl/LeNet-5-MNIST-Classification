<p align="center">
  <img src="./assets/hero.svg" alt="LeNet-5 MNIST Classification banner" width="100%" />
</p>

<p align="center">
  A deep-learning computer vision project that implements the classic LeNet-5 convolutional neural network to recognize handwritten digits (0–9) from the MNIST dataset.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-Deep%20Learning-9b2730?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/TensorFlow-Keras-9b2730?style=for-the-badge&logo=tensorflow&logoColor=white" alt="TensorFlow Keras" />
  <img src="https://img.shields.io/badge/MNIST-Image%20Classification-9b2730?style=for-the-badge" alt="MNIST" />
  <img src="https://img.shields.io/badge/CNN-LeNet--5-9b2730?style=for-the-badge" alt="LeNet-5" />
</p>

## Project Overview

This project implements and evaluates the **LeNet-5 CNN architecture** using TensorFlow and Keras. The model learns visual patterns from grayscale handwritten digit images and predicts one of ten classes (0–9).

The notebook also examines model behavior using training and validation curves, test-set metrics, a confusion matrix, misclassified examples, and architecture experiments.

## Dataset

The project uses the MNIST dataset, loaded directly through `keras.datasets.mnist`.

| Split | Number of images | Image dimensions |
|---|---:|---|
| Training | 60,000 | 28 × 28 grayscale |
| Testing | 10,000 | 28 × 28 grayscale |

Pixel values are converted to `float32` and normalized from the range 0–255 to 0–1. A channel dimension is added to match the CNN input shape of `(28, 28, 1)`.

## LeNet-5 Architecture

The network is implemented with the Keras Sequential API.

| Layer | Type | Configuration | Output shape |
|---|---|---|---|
| 1 | Conv2D | 6 filters, 5×5, same padding, tanh | 28×28×6 |
| 2 | AveragePooling2D | 2×2 | 14×14×6 |
| 3 | Conv2D | 16 filters, 5×5, valid padding, tanh | 10×10×16 |
| 4 | AveragePooling2D | 2×2 | 5×5×16 |
| 5 | Flatten | — | 400 |
| 6 | Dense | 120 units, tanh | 120 |
| 7 | Dense | 84 units, tanh | 84 |
| 8 | Dense | 10 units, softmax | 10 |

**Total trainable parameters: 61,706.**

## Project Workflow

1. Load the MNIST dataset and inspect sample images and shapes.
2. Normalize image pixels and prepare the channel dimension.
3. Build the LeNet-5 architecture.
4. Calculate the trainable parameters manually and verify them against Keras.
5. Compile using Adam, sparse categorical cross-entropy, and accuracy.
6. Train for 5 epochs with batch size 64 and a 10% validation split.
7. Plot training and validation loss and accuracy.
8. Evaluate the model on the test set.
9. Generate a classification report and identify the digit with the lowest F1-score.
10. Plot a confusion matrix and inspect eight misclassified images.
11. Compare against a reference CNN baseline.
12. Run a bonus experiment using ReLU activations and max pooling.

## Evaluation

When the notebook is run, it generates:
- Test loss and test accuracy.
- Per-digit precision, recall, and F1-score.
- The digit class with the lowest F1-score.
- A confusion matrix and the most frequent directed class confusion.
- Examples of incorrectly classified test images.
- A comparison table containing model parameter counts and accuracy.

The notebook calculates these results at runtime; no unexecuted performance values are hard-coded in this README.

## CNN Comparison & Bonus Experiment

A second CNN baseline is included to provide a comparison with LeNet-5. **It is a reference CNN, not a verified copy of the course Experiment 6.2 architecture.** For a direct course comparison, replace the reference architecture with the exact model specified in the course material.

The bonus experiment rebuilds LeNet-5 using **ReLU** activations and **max pooling**, then compares its test accuracy with the original tanh + average-pooling model.

## Libraries & Technologies

<p align="center">
  <img src="./assets/libraries.svg" alt="Libraries and technologies used in the LeNet-5 project" width="100%" />
</p>

| Library / Tool | Purpose |
|---|---|
| **Python** | Main programming language |
| **TensorFlow** | Deep-learning framework |
| **Keras** | Defining, training, and evaluating the CNN |
| **NumPy** | Array operations and prediction processing |
| **Matplotlib** | Displaying digit samples, training curves, and confusion matrix |
| **Pandas** | Organizing the model comparison table |
| **Scikit-learn** | Classification report, confusion matrix, and evaluation metrics |
| **Jupyter Notebook / Google Colab** | Interactive development and execution |

## Installation

Install the required packages:

```bash
pip install -r requirements.txt
```

## Run the Notebook

### Google Colab

[Open LeNet5_MNIST_Classification.ipynb in Google Colab](https://colab.research.google.com/github/Sad3nwl/LeNet-5-MNIST-Classification/blob/main/LeNet5_MNIST_Classification.ipynb)

### Run locally

```bash
git clone https://github.com/Sad3nwl/LeNet-5-MNIST-Classification.git
cd LeNet-5-MNIST-Classification
pip install -r requirements.txt
jupyter notebook LeNet5_MNIST_Classification.ipynb
```

Run the notebook cells from top to bottom to reproduce the training, evaluation, and bonus experiment.

## Repository Structure

```text
LeNet-5-MNIST-Classification/
├── assets/
│   ├── hero.svg
│   └── libraries.svg
├── LeNet5_MNIST_Classification.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

## Author

**Sadeen Abdelrahman**

---

<p align="center">Deep Learning · Computer Vision · Handwritten Digit Recognition</p>
