  

# Image Classification using CNN (Doremon vs Rapunzel)

This project implements an **image classification system** using a **Convolutional Neural Network (CNN)** with **TensorFlow and Keras**.  
The model classifies cartoon images into two categories: **Doremon** and **Rapunzel**.Images are collected programmatically, preprocessed, and organized into training, validation, and test datasets.

---

## 📌 Features
- Automatic image dataset creation
- Image preprocessing and augmentation
- CNN-based binary classification
- Model saving and loading
- Prediction on unseen images

---

## 🛠️ Technologies Used
- Python 3.9
- TensorFlow & Keras
- NumPy
- Bing Image Downloader

---


## 📥 Dataset Creation

Images are downloaded programmatically using Bing Image Downloader.

```python
from bing_image_downloader import downloader

for q in ["Doremon", "Rapunzel"]:
    downloader.download(q, limit=5, output_dir="dataset/train", quiet=True)
```
---
### 🚀 Training the Model

Make sure the dataset is arranged correctly inside the `dataset` folder.

Run the training script:
```bash
python train.py
```
---

## 🚀 Test the Model
```bash
python test.py
```
## Sample output:

```bash
Doremon dataset/test/img1.jpg
Rapunzel dataset/test/img2.jpg
```
