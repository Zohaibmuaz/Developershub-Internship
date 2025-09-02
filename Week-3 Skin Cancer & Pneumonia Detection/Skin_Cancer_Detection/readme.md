Skin Cancer Detection using Deep Learning

#Overview
This project focuses on detecting **skin cancer (benign vs malignant)** using deep learning techniques. A pre-trained **ResNet-50** model was fine-tuned with transfer learning to classify dermoscopic images into two categories: **benign** and **malignant**. The goal is to assist in early detection, which is critical for successful treatment outcomes.

#Dataset
- Source: [Kaggle - Skin Cancer (Malignant vs Benign)](https://www.kaggle.com/datasets/fanconic/skin-cancer-malignant-vs-benign)  
- Size: ~325 MB  
- Structure:  
  - `train/` → Training images  
  - `test/` → Testing images  
  - Classes: `benign`, `malignant`

# Methodology
1. **Data Preparation**
   - Images loaded using PyTorch `DataLoader`.
   - Standard transformations and normalization applied.

2. **Model**
   - Pre-trained **ResNet-50** architecture used.
   - Final fully connected layer modified for **binary classification**.
   - Loss Function: `CrossEntropyLoss`
   - Optimizer: `Adam`

3. **Training**
   - Model trained on GPU for efficiency.
   - Fine-tuned to adapt ResNet-50 for the skin cancer dataset.

4. **Evaluation**
   - Tested on unseen images from the test set.
   - Predictions made with both **class labels** and **probability scores**.

# Results
- Example Prediction Outputs:
  - **Benign image → Prediction: Benign (Probability: 0.9968)**
  - **Malignant image → Prediction: Malignant (Probability: 0.9990)**
- Model showed **high accuracy and confidence** in classifying both categories.
- Transfer learning with ResNet-50 proved effective for medical image classification.

#Conclusion
The ResNet-50 based deep learning model provides strong performance for skin cancer detection, accurately distinguishing between **benign** and **malignant** cases. With further improvements such as dataset expansion, augmentation, and testing on clinical data, this model has potential as a reliable **AI-powered diagnostic support tool** for dermatologists.

# How to Run
1. Clone the repository.
2. Download dataset from Kaggle and place it in the working directory.
3. Run the Jupyter Notebook:
   ```bash
   jupyter notebook Skin_Cancer_Detection.ipynb
   ```
4. The notebook will:
   - Load and preprocess data.
   - Train the ResNet-50 model.
   - Show evaluation results and predictions.
