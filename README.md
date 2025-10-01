# Iris Classification with PyTorch

A simple machine learning project to classify the well-known **Iris dataset** using a **Multilayer Perceptron (MLP)** built with **PyTorch**.

---

## 🎯 Project Overview

This project demonstrates how to build and train a neural network model in PyTorch to predict the species of an Iris flower (Setosa, Versicolor, Virginica).

It includes data preprocessing, model definition, training, evaluation, and visualization of results.

---

## 📂 Project Structure

iris-mlp-pytorch/
│
├── iris_classifier.ipynb      # Jupyter Notebook with the full workflow
└── README.md                  # Project documentation

## 🧠 Model Workflow
The main steps implemented in this project are:

1.  **Data Loading & Exploration**
    * The Iris dataset is loaded from scikit-learn.
    * Basic statistical analysis and feature visualization.
2.  **Data Preprocessing**
    * Feature normalization/standardization.
    * Splitting into training and test sets.
3.  **Model Definition (MLP)**
    * Custom PyTorch nn.Module defining layers and activations.
    * Configurable hidden layers and activation functions.
4.  **Training**
    * Loss function: CrossEntropyLoss.
    * Optimizer: Adam (or SGD).
    * Training loop with backpropagation and weight updates.
5.  **Evaluation**
    * Accuracy calculation on test set.
    * Confusion matrix to analyze class performance.
    * Visualization of training/validation loss and accuracy curves.

---

## 📈 Results
Achieved approximately **95% accuracy** on the Iris dataset (depending on hyperparameters and random seed).
Training and evaluation results are visualized in the notebook.

---

## 💡 Future Improvements
* Experiment with different architectures (deeper/wider networks).
* Use Dropout or Batch Normalization to reduce overfitting.
* Perform hyperparameter optimization (learning rate, batch size, etc.).
* Compare with other classifiers (SVM, Random Forest, Logistic Regression).
* Implement k-fold cross-validation.
* Deploy the model with a simple API (Flask/FastAPI).

---

## 📚 References
* Scikit-learn Iris Dataset
* PyTorch Documentation

---

## 📄 License
This project is licensed under the MIT License.
