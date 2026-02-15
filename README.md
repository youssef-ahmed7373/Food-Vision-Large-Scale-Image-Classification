# 🍔 Food Vision: Large-Scale Image Classification

## 📌 Project Overview
Food Vision is an end-to-end computer vision model capable of identifying **101 different food categories** using the Food101 dataset (101,000 images). This project utilizes **EfficientNetB0** transfer learning and advanced optimization techniques to deliver high-speed, high-accuracy inference.

## 🚀 Performance Benchmarks
* **Accuracy:** Achieved **79% Top-1 Accuracy**, surpassing the original [DeepFood Paper](https://arxiv.org/abs/1606.05675) benchmark of **77.4%**.
* **Training Speed:** Reduced per-epoch training time from **~1,100s to ~300s (3x Faster)**.
* **Hardware Optimization:** Leveraged **Mixed Precision Training** to maximize GPU memory efficiency.

## 🛠️ Key Technical Implementations

### 1. Transfer Learning Architecture
Used **EfficientNetB0** (pre-trained on ImageNet) as the base model for its superior scaling and efficiency.
* **Feature Extraction:** Frozen base layers to learn food-specific patterns.
* **Fine-Tuning:** Unfrozen top layers with custom learning rate schedules to specialize in Food101 nuances.

### 2. Performance Engineering ⚡
* **Mixed Precision Training:** Implemented `mixed_precision` (float16) to speed up computation on compatible GPUs while maintaining `float32` for stability where needed.
* **Data Pipeline:** Used `tf.data` API with **prefetching** and **autotuning** to eliminate CPU bottlenecks during GPU training.

### 3. Training Strategy
* **Callbacks:** Integrated `EarlyStopping`, `ModelCheckpoint`, and `ReduceLROnPlateau` to prevent overfitting and ensure the best model version is saved.
* **Learning Rate:** Custom schedules for the fine-tuning phase to avoid destroying pre-trained weights.

## 📁 Dataset
The project uses the **Food101** dataset, containing 75,750 training images and 25,250 test images, covering 101 classes (e.g., sushi, pizza, baklava, etc.).

## 📊 Results & Visualizations
| Metric | Result |
| :--- | :--- |
| **Model** | EfficientNetB0 |
| **Top-1 Accuracy** | 79.1% |
| **Epoch Duration** | ~300s |
| **Framework** | TensorFlow 2.x |



## ⚙️ Setup & Usage
1. Clone the repo:
   ```bash
   git clone [https://github.com/youssef-ahmed7373/Food-Vision.git](https://github.com/youssef-ahmed7373/Food-Vision.git)