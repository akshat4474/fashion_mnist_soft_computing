# 📌 Fashion-MNIST Preprocessing  

This folder contains the **preprocessing pipeline** for the Fashion-MNIST dataset.  
The goal is to prepare the dataset for training **ANN** and **CNN** models in our Soft Computing project.  

---

## 📖 Steps Performed
1. **Dataset Loading**  
   - Source: Keras `fashion_mnist`  
   - Train: 60,000 images (28×28 grayscale)  
   - Test: 10,000 images  

2. **Normalization**  
   - Pixel values scaled from **[0–255] → [0–1]**  

3. **Reshaping**  
   - **ANN version** → Flattened (784 features per image)  
   - **CNN version** → 28×28×1 tensors (keeps spatial structure)  

4. **One-Hot Encoding**  
   - Labels (0–9) converted to categorical vectors (10 classes)  

5. **Train/Validation Split**  
   - 80% Training, 20% Validation  
   - Applied separately for ANN and CNN inputs  

6. **Visualization**  
   - Plots a grid of 9 sample images with their class labels  

---

## 📂 Outputs
After preprocessing, you will have:  

### 🔹 ANN-ready data
- `X_train_flat` → (48,000, 784)  
- `X_val_flat` → (12,000, 784)  
- `X_test_flat` → (10,000, 784)  
- `y_train_ann`, `y_val_ann`, `y_test_cat` → one-hot labels  

### 🔹 CNN-ready data
- `X_train_cnn` → (48,000, 28, 28, 1)  
- `X_val_cnn` → (12,000, 28, 28, 1)  
- `X_test_cnn` → (10,000, 28, 28, 1)  
- `y_train_cnn`, `y_val_cnn`, `y_test_cat` → one-hot labels  

---

## 📦 Saved File
All preprocessed arrays are bundled into one file:  

