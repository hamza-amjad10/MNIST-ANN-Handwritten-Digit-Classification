"# MNIST-ANN-Handwritten-Digit-Classification" 

# MNIST Handwritten Digit Classification using ANN

This project demonstrates a simple **Artificial Neural Network (ANN)** for classifying handwritten digits using the **MNIST dataset** in Python with **Keras** and **TensorFlow**.

---

## 🧰 Technologies & Libraries Used

- Python 3.x  
- TensorFlow & Keras  
- NumPy  
- Pandas  
- Matplotlib  
- Scikit-learn  

---

## 📄 Dataset

- **MNIST dataset**: 70,000 images of handwritten digits (0-9)  
  - **Training set**: 60,000 images  
  - **Test set**: 10,000 images  
- Each image is **28x28 pixels**, grayscale  
- Data is loaded directly from `tensorflow.keras.datasets.mnist`

---

## 📝 Features

- Visualize sample digits using `matplotlib`  
- Flatten images for input to ANN  
- ANN architecture:
  - Input layer: Flattened image (28x28 → 784)  
  - Hidden layers: 128 neurons (ReLU) and 30 neurons (ReLU)  
  - Output layer: 10 neurons (Softmax) representing digits 0-9  

- Model compiled with:  
  - Loss: `sparse_categorical_crossentropy`  
  - Optimizer: `adam`  
  - Metric: `accuracy`  

- Train/Validation split: 80% / 20%  
- Model trained for 30 epochs  

---

## 📊 Performance Metrics

- Model accuracy evaluated using `accuracy_score`  
- Confusion matrix generated using `confusion_matrix` from `sklearn`  
- Loss and accuracy plotted for both training and validation sets  

---

## 🔧 How to Run

1. Clone this repository:


git clone https://github.com/hamza-amjad10/MNIST-ANN-Handwritten-Digit-Classification.git
