# Fashion-MNIST Classification Benchmark

This project presents a comparative study of multiple supervised machine learning models for image classification using the Fashion-MNIST dataset.

The goal is to evaluate how different algorithms perform in terms of **accuracy, training time, and prediction efficiency**, and to analyze the trade-offs between classical machine learning methods and neural networks.

---

## 📌 Overview

The Fashion-MNIST dataset contains 70,000 grayscale images of clothing items across 10 classes (28×28 pixels).

This project evaluates:

* Support Vector Machines (Linear, Polynomial, RBF)
* Random Forest
* k-Nearest Neighbors (k-NN)
* Multi-Layer Perceptron (MLP, implemented in PyTorch)

All models are compared under a unified experimental setup using cross-validation and test-set evaluation.

---

## ⚙️ Methods

### Classical Machine Learning

* **SVM (Linear, Polynomial, RBF)**
* **Random Forest**
* **k-NN**

### Neural Network

* **Multi-Layer Perceptron (MLP)**

  * Implemented with PyTorch
  * ReLU activation
  * Adam optimizer

---

## 🧪 Experimental Setup

* Dataset: Fashion-MNIST (60,000 train / 10,000 test)
* Feature preprocessing:

  * Flattened images (784 features)
  * Normalization and standardization
* Hyperparameter tuning:

  * 10-fold cross-validation on 10,000-sample subset
* Final evaluation:

  * Training on full dataset
  * Testing on official test set

---

## 📊 Results

### Key Findings

* **SVM (RBF)** achieved the highest accuracy: **89.86%**
* **Polynomial SVM** performed similarly with slightly lower accuracy
* **MLP** provided the best trade-off between accuracy and prediction speed
* **Random Forest** showed strong and stable performance
* **k-NN** had low training cost but slow prediction time
* **Linear SVM** was fast but less accurate due to limited expressiveness

### Performance Trade-offs

| Model         | Accuracy  | Training Time | Prediction Time | Notes                    |
| ------------- | --------- | ------------- | --------------- | ------------------------ |
| SVM (RBF)     | ⭐ Highest | High          | Slow            | Best accuracy, expensive |
| MLP           | High      | Medium        | ⭐ Fast          | Best practical model     |
| Random Forest | Good      | Medium        | Fast            | Balanced performance     |
| k-NN          | Medium    | Low           | Slow            | Poor scalability         |
| Linear SVM    | Low       | Medium        | Fast            | Simple baseline          |

---

## 📈 Results Visualization

### Test Accuracy Comparison

![Test Accuracy](results/fig2_test_accuracy.png)

### Training Time Comparison

![Training Time](results/fig3_training_time.png)

### Prediction Time Comparison

![Prediction Time](results/fig4_prediction_time.png)

### Confusion Matrix (Best Model: SVM-RBF)

![Confusion Matrix](results/confusion_matrix_svm_rbf.png)

---

## 🚀 How to Run

1. Install dependencies:

```bash
pip install -r requirements.txt
```

2. Open the notebook:

```bash
notebooks/fashion_mnist_benchmark.ipynb
```

3. Run all cells to reproduce results.

---

## 📁 Project Structure

```
fashion-mnist-classification-benchmark/
├── notebooks/
│   └── fashion_mnist_benchmark.ipynb
├── results/
│   ├── plots and figures
├── report/
│   └── fashion_mnist_report.pdf
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 🎯 Why This Project Matters

This project demonstrates:

* Practical application of supervised learning models
* Model comparison and benchmarking
* Hyperparameter tuning using cross-validation
* Trade-off analysis between accuracy and efficiency
* Use of both classical ML (scikit-learn) and deep learning (PyTorch)

---

## 📄 Report

The full analysis is available in:

```
report/fashion_mnist_report.pdf
```

---

## 👤 Author

Michael Mogos Birhanu
MSc in Artificial Intelligence and Data Engineering
Ca' Foscari University of Venice
