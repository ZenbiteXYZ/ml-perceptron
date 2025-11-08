# Multi-Layer Perceptron from Scratch

A complete implementation of a Multi-Layer Perceptron (MLP) from scratch using only NumPy.
This project demonstrates the fundamental concepts of neural networks, including forward propagation, backpropagation, and various activation functions.

## 🧠 Features

- **Custom Neural Network Framework**:
  - Linear layers
  - ReLU and Sigmoid activation functions
  - Mean Squared Error (MSE) and Log Loss (Binary Cross-Entropy) loss functions
  - Gradient descent with backpropagation

- **Complete Training Pipeline**:
  - Forward and backward propagation
  - Gradient computation and weight updates
  - Training monitoring with loss tracking

- **Practical Application**:
  - Breast Cancer dataset classification
  - Binary classification task (malignant vs benign tumors)
  - Model evaluation

## 🏗️ Architecture
The implemented MLP supports:
```
ppn = MLPerceptron([
    LinearLayer(30, 16),    # Input: 30 features → 16 neurons
    ReLU(),                 # ReLU activation
    LinearLayer(16, 8),     # 16 → 8 neurons
    ReLU(),                 # ReLU activation  
    LinearLayer(8, 1),      # 8 → 1 output neuron
    Sigmoid()               # Sigmoid for binary classification
])
```

## 📝 License

This project is open source and available under the MIT License.
