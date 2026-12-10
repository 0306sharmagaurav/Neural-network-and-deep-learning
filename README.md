# Neural Network Architectures: An Experimental Study

## Overview

This project explores the implementation and evaluation of neural network architectures across different learning tasks, with an emphasis on understanding model behaviour, generalization, regularization, and learned representations.

The experiments investigate how different architectures learn from natural language, structured text, synthetic datasets, and handwritten images. Particular attention is given to the differences between fully connected networks and convolutional architectures, as well as the effects of regularization and model complexity on classification performance.

## Research Objectives

- Investigate the use of Multilayer Perceptrons (MLPs) for next-word prediction and text generation.
- Examine how neural language models learn word representations from natural language and structured text.
- Study the effects of L1 and L2 regularization and early stopping on model complexity and generalization.
- Analyse the impact of data noise and class imbalance on classification performance.
- Compare MLP-based and CNN-based approaches for handwritten digit recognition.
- Evaluate learned representations through dimensionality reduction and embedding visualization.

## Experimental Studies

### 1. Neural Language Modelling with MLPs

Develop neural language models for next-word prediction using two distinct categories of text: natural language and structured text.

**Key components:**
- Text preprocessing and vocabulary construction.
- Sliding-window context generation for next-word prediction.
- Embedding-based MLP architecture with hidden layers.
- Training and validation performance analysis.
- Word embedding visualization using t-SNE.
- Interactive text-generation application using Streamlit.
- Comparative analysis of language models trained on different text categories.

### 2. Regularization and Generalization in Neural Networks

Investigate the behaviour of different classification models on synthetic two-dimensional datasets, with particular emphasis on the two-moons classification problem.

**Key components:**
- Synthetic dataset generation under varying noise conditions.
- MLP training with early stopping.
- L1 and L2 regularization experiments.
- Analysis of weight sparsity and model complexity.
- Polynomial logistic regression as a baseline.
- Decision boundary visualization.
- Robustness evaluation under distributional noise changes.
- Analysis of class imbalance using accuracy and AUROC.

### 3. Image Classification: MLPs and CNNs

Explore neural network approaches to image classification using MNIST and Fashion-MNIST datasets.

**Key components:**
- MLP-based handwritten digit classification.
- Comparison with Random Forest and Logistic Regression.
- CNN implementation for image classification.
- Evaluation of pretrained CNN architectures.
- Performance comparison using accuracy, F1-score and confusion matrices.
- Analysis of learned hidden-layer representations using t-SNE.
- Cross-domain evaluation using Fashion-MNIST.

## Technologies and Frameworks

- Python
- NumPy
- Matplotlib
- PyTorch / TensorFlow (as applicable to the implementation)
- Scikit-learn
- Streamlit
- Jupyter Notebook

## Evaluation Metrics

The experiments use a range of evaluation measures depending on the learning task:

- Training and validation loss
- Classification accuracy
- F1-score
- AUROC
- Confusion matrices
- Model parameter counts
- Inference time
- Layer-wise weight sparsity

## Repository Structure

```text
Neural-Networks-Experimental-Study/
│
├── question1.ipynb
├── question2.ipynb
├── question3.ipynb
│
└── README.md
```

## Experimental Scope

The project combines implementation, experimentation, and comparative analysis to examine how architectural choices, regularization strategies, and data characteristics influence neural network performance and generalization.

## Academic Context

This work originated as part of an academic coursework exercise in neural networks and machine learning. The repository documents the associated implementations and experiments.
