# CNN for CIFAR-10 Classification (PyTorch)

This project implements a **Convolutional Neural Network (CNN)** using **PyTorch** to classify images from the CIFAR-10 dataset.

---

## 📌 Overview

* Dataset: CIFAR-10
* Task: Image Classification
* Classes: 10 (airplane, automobile, bird, cat, deer, dog, frog, horse, ship, truck)
* Model: Convolutional Neural Network (CNN)

---

## 🧠 Model Architecture

The CNN consists of:

* Convolutional layers (feature extraction)
* Activation functions (ReLU)
* Pooling layers (MaxPooling)
* Fully connected layers (classification)

Typical flow:

```
Conv → ReLU → Pool → Conv → ReLU → Pool → FC → Output
```

---

## ⚙️ Training Details

* **Loss Function:** CrossEntropyLoss
* **Optimizer:** Adam
* **Framework:** PyTorch
* **Evaluation Metric:** Accuracy

---

## ⚙️ Tech Stack

* Python
* NumPy
* Matplotlib
* PyTorch
* Torchvision

---

## How to Run

```bash
git clone https://github.com/Fahad9009/image-classifier-cifar10-cnn.git
cd image-classifier-cifar10-cnn
pip install -r requirements.txt
```

Run the script:

```bash
python CNN_for_CIFAR10.ipynb
```

---

## 📂 Dataset

CIFAR-10 dataset is automatically downloaded using `torchvision.datasets`.

---

## 🔍 Key Concepts Used

* Convolutional Neural Networks (CNN)
* Image preprocessing and normalization
* Forward and backward propagation
* Model training and evaluation


## 👤 Author

Abubakar

## Licence

MIT