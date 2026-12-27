# LeNet-5 MNIST Classification

A deep learning project exploring the **LeNet-5 convolutional neural network** for handwritten digit recognition using the MNIST dataset, TensorFlow, and Keras.

## Overview

This project builds a classic CNN architecture to classify grayscale images of handwritten digits (0–9). It also explores model performance through training curves, classification metrics, confusion-matrix analysis, and a comparison with a second CNN baseline.

## LeNet-5 Architecture

| Layer | Type | Configuration | Output |
|---|---|---|---|
| 1 | Conv2D | 6 filters, 5×5, same, tanh | 28×28×6 |
| 2 | AveragePooling2D | 2×2 | 14×14×6 |
| 3 | Conv2D | 16 filters, 5×5, valid, tanh | 10×10×16 |
| 4 | AveragePooling2D | 2×2 | 5×5×16 |
| 5 | Flatten | — | 400 |
| 6 | Dense | 120 units, tanh | 120 |
| 7 | Dense | 84 units, tanh | 84 |
| 8 | Dense | 10 units, softmax | 10 |

**Total trainable parameters: 61,706.**

## Project Workflow

- Load and explore the MNIST dataset.
- Normalize image pixel values and prepare the input shape.
- Implement LeNet-5 with the Keras Sequential API.
- Calculate and verify the model's trainable parameters.
- Train the network and visualize training/validation performance.
- Evaluate test accuracy and per-class precision, recall, and F1-score.
- Analyze classification errors using a confusion matrix and misclassified examples.
- Compare LeNet-5 with a second CNN baseline.
- Experiment with ReLU activations and max pooling.

## Dataset

MNIST is loaded directly through `keras.datasets.mnist`. It contains 60,000 training images and 10,000 test images, each with a 28×28 grayscale resolution.

## Technologies

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- scikit-learn
- pandas

## Run in Google Colab

[Open the notebook in Google Colab](https://colab.research.google.com/github/Sad3nwl/LeNet-5-MNIST-Classification/blob/main/LeNet5_MNIST_Classification.ipynb)

To run locally:

```bash
pip install -r requirements.txt
jupyter notebook
```

## Results

The notebook generates training and validation curves, test accuracy, a classification report, a confusion matrix, examples of incorrect predictions, and results from the bonus experiment when executed.

## Author

**Sadeen Abdelrahman**
