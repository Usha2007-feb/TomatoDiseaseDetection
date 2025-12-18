# 🍅 Tomato Leaf Disease Classification using CNN

## 📌 Project Overview
This project uses a Convolutional Neural Network (CNN) to classify tomato leaf images into healthy or diseased categories using the PlantVillage dataset.

## 🎯 Objective
Given an image of a tomato leaf, the model predicts the disease class such as:
- Tomato_healthy
- Tomato_Early_blight
- Tomato_Late_blight
- Tomato_Bacterial_spot
- Tomato_Leaf_Mold
- Tomato_Septoria_leaf_spot
- Tomato_Spider_mites
- Tomato_Target_Spot
- Tomato_Tomato_mosaic_virus
- Tomato_YellowLeaf_Curl_Virus

## 🧠 Model Architecture
- Input image size: 224 × 224 × 3
- CNN with 3 convolutional layers
- ReLU activation
- MaxPooling layers
- Fully connected Dense layers
- Softmax output for multi-class classification

## 🗂 Dataset
- Source: PlantVillage Dataset (Kaggle)
- Images organized by class folders
- Dataset not uploaded to GitHub due to size

## ⚙️ Tech Stack
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Pillow
- Jupyter Notebook

## 🚀 How to Run
1. Clone the repository
2. Create virtual environment
3. Install dependencies  
   ```bash
   pip install -r requirements.txt


