\# 🧪 Breast Cancer Detection Using Histopathological Images



This project is part of Week 2 of a deep learning practice series. The goal is to build and train convolutional neural networks (CNNs) to detect breast cancer using histopathological images.



---



\## 🗂 Dataset



\- \*\*Source\*\*: Kaggle Breast Cancer Histopathology Dataset  

\- \*\*Subset Used\*\*: 500+ images  

\- \*\*Classes\*\*: 

&nbsp; - `benign` (no cancer)

&nbsp; - `malignant` (cancer)



---



\## 📊 Project Objective



\- Preprocess image data

\- Build a basic CNN from scratch

\- Fine-tune a pre-trained model (VGG16 or ResNet)

\- Evaluate performance using accuracy and loss

\- Visualize predictions



---



\## 🔧 Data Preprocessing



\- All images resized to \*\*128×128\*\* (or 224×224 for pre-trained models)

\- Pixel values \*\*normalized to \[0, 1]\*\*

\- Converted to \*\*RGB\*\* if needed

\- Used PyTorch’s `ImageFolder` and `DataLoader` for loading



---



\## 🧠 Model Architectures



\### 1. 🏗️ Basic CNN

\- 3 Convolutional layers

\- MaxPooling and ReLU activations

\- Fully connected classifier

\- Achieved \*\*~73% accuracy\*\*



\### 2. 🧠 VGG16 (Transfer Learning)

\- Used pre-trained VGG16 from `torchvision.models`

\- Frozen all layers except the \*\*last classifier layer\*\*

\- Replaced final `Linear(4096, 1000)` with `Linear(4096, 2)`

\- Initially poor accuracy due to improper freezing — \*\*later fixed\*\*



\### 3. 🧠 ResNet50 (Transfer Learning)

\- Used pre-trained ResNet50

\- Replaced `fc` with a custom classifier

\- Mixed results due to too many frozen/unfrozen layers — \*\*alternative suggested: ResNet18\*\*



---



\## 📈 Evaluation Metrics



\- \*\*Training \& Validation Accuracy\*\*

\- \*\*CrossEntropyLoss\*\*

\- Model stuck at ~50% accuracy when:

&nbsp; - Layers not properly unfrozen

&nbsp; - Pre-trained models not normalized

\- \*\*Best performance\*\* from simple custom CNN



---



\## 📷 Visualization



\- Used `matplotlib` to visualize 10 random images from each class

\- Also implemented a function to predict and show \*\*individual test images\*\*



---



\## 📌 How to Run



```bash

\# 1. Upload dataset or use KaggleHub to fetch

\# 2. Run preprocessing and transformations

\# 3. Choose a model block (Simple CNN / VGG16 / ResNet50)

\# 4. Train for 10–25 epochs

\# 5. Evaluate and visualize results



