# LeNet-5 MNIST Classification

A deep learning project that implements and evaluates the **LeNet-5 convolutional neural network** on the MNIST handwritten-digit dataset using TensorFlow and Keras.

## Project Overview
Classify 28×28 grayscale handwritten digit images (0–9). The notebook covers preprocessing, architecture construction, parameter calculations, model training, evaluation, error analysis, and a bonus architecture experiment.

## LeNet-5 Architecture

| Layer | Type | Configuration | Output |
|---|---|---|---|
| 1 | Conv2D | 6 filters, 5×5, same, tanh | 28×28×6 |
| 2 | AveragePooling2D | 2×2 | 14×14×6 |
| 3 | Conv2D | 16 filters, 5×5, valid, tanh | 10×10×16 |
| 4 | AveragePooling2D | 2×2 | 5×5×16 |
| 5 | Flatten | — | 400 |
| 6 | Dense | 120, tanh | 120 |
| 7 | Dense | 84, tanh | 84 |
| 8 | Dense | 10, softmax | 10 |

**Total trainable parameters: 61,706.**

## Notebook Contents
1. Load MNIST, inspect dataset shapes, and display ten labelled samples.
2. Normalize pixel values to [0, 1] and add the channel dimension.
3. Build LeNet-5 using Keras Sequential.
4. Calculate parameter counts manually and verify with `model.summary()`.
5. Compile using Adam (learning rate 0.001), sparse categorical cross-entropy, and accuracy.
6. Train for 5 epochs (batch size 64, validation split 0.1).
7. Plot training/validation loss and accuracy; discuss overfitting.
8. Evaluate test accuracy.
9. Display a classification report and identify the lowest digit F1-score.
10. Visualize the confusion matrix and most frequent confusion.
11. Show eight misclassified test images.
12. Compare with a CNN baseline.
13. Bonus: replace tanh with ReLU and average pooling with max pooling.

## Dataset
MNIST is loaded through `keras.datasets.mnist` (60,000 training images and 10,000 test images). No manual download is required.

## Technologies
Python · TensorFlow · Keras · NumPy · Matplotlib · scikit-learn · pandas

## Run in Google Colab

[Open the notebook in Google Colab](https://colab.research.google.com/github/Sad3nwl/LeNet-5-MNIST-Classification/blob/main/LeNet5_MNIST_Classification.ipynb)

Or run locally:

```bash
pip install -r requirements.txt
jupyter notebook
```

## Experiment 6.2 Comparison — Important
The university LMS resource may require login, and the exact Experiment 6.2 CNN architecture was not available when this repository was prepared. The notebook therefore includes a clearly labelled **reference CNN baseline**, not a verified copy of the course model. Replace it with the exact Experiment 6.2 architecture before claiming a direct course-model comparison.

## Results
Training curves, test accuracy, classification metrics, confusion matrix, misclassified examples, and bonus results are generated when the notebook is run. No metrics are hard-coded.

## Author
**Sadeen Abdelrahman**
