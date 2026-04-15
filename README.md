# 🧠 FashionMNIST Classification with PyTorch

## 📌 Project Overview

This project implements image classification models using PyTorch on the FashionMNIST dataset. The goal is to classify grayscale images of clothing items into their respective categories.

The implementation follows the workflow from the Learn PyTorch Computer Vision tutorial and focuses on:

* A **baseline model (Model 0)**
* A **Convolutional Neural Network (CNN)**

---

## 🗂️ Dataset

The project uses the **FashionMNIST dataset**, which consists of:

* 60,000 training images
* 10,000 test images
* 10 classes of clothing (e.g., T-shirt, Trouser, Sneaker)

Each image has shape:

* `1 × 28 × 28` (grayscale) ([Learn PyTorch][1])

---

## ⚙️ Project Workflow

### 1. Data Preparation

* Loaded dataset using `torchvision.datasets`
* Applied transformations (`ToTensor`)
* Used `DataLoader` for batching

### 2. Baseline Model (Model 0)

* Simple fully connected neural network
* Architecture:

  * `Flatten` layer
  * Linear layer
  * Output layer

👉 Purpose:

* Establish a **baseline performance**
* Serve as a comparison point for more complex models

---

### 3. CNN Model

* Implemented a Convolutional Neural Network using:

  * Convolutional layers (`nn.Conv2d`)
  * Activation functions (`ReLU`)
  * Pooling (`MaxPool2d`)
  * Fully connected classifier

👉 Purpose:

* Capture **spatial features** in images
* Improve classification performance over the baseline

---

## 📊 Results

| Model   | Description                  | Performance   |
| ------- | ---------------------------- | ------------- |
| Model 0 | Fully connected baseline     | ~83% accuracy |
| CNN     | Convolutional Neural Network | ~88% accuracy |

The CNN achieved better accuracy due to its ability to extract spatial features from images, though it required more training time ([Learn PyTorch][1]).

---

## 🧪 Training Details

* Loss function: CrossEntropyLoss
* Optimizer: SGD / Adam (depending on implementation)
* Evaluation metrics: Accuracy
* Device: CPU/GPU (device-agnostic code supported)

---

## 📈 Key Learnings

* Baseline models are essential for benchmarking
* CNNs outperform dense networks for image data
* There is a **performance vs. training time trade-off**
* Proper data handling (batching, normalization) is critical

---

## 🚀 Future Improvements

* Add Model 1 (non-linear fully connected network)
* Hyperparameter tuning
* Data augmentation
* Transfer learning (ResNet, EfficientNet)
* Model deployment

---

## 🛠️ Tech Stack

* Python
* PyTorch
* Torchvision
* Matplotlib

---

## 📚 Reference

* Learn PyTorch for Deep Learning – Computer Vision Chapter
  https://www.learnpytorch.io/03_pytorch_computer_vision/

