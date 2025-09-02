 Pneumonia Detection using Deep Learning

#Objective
The purpose of this project is to build an AI-driven model that can detect **pneumonia** from chest X-ray images. Pneumonia is a critical lung infection, and timely diagnosis is essential for effective treatment and reducing mortality. By leveraging **deep learning** with transfer learning, this project aims to classify chest X-rays as either **Normal** or **Pneumonia**.

# Dataset
* Source: **Chest X-ray Pneumonia Dataset** (from Kaggle).
* Structure:
* `train/` → Training set
* `test/` → Testing set
* `val/` → Validation set
* Classes: **Normal** and **Pneumonia**

The dataset was preprocessed and made compatible with **PyTorch DataLoader** for efficient training.

# Methodology
1. **Data Preparation**
   * Images were resized and normalized.
   * Training, validation, and test sets were defined for balanced evaluation.
2. **Model Architecture**
   * Pre-trained **ResNet-50** model applied with **transfer learning**.
   * Final classification layer modified for **binary classification** (Normal vs Pneumonia).
3. **Training Process**
   * Optimizer: Adam
   * Loss Function: CrossEntropyLoss
   * GPU acceleration used for faster training.
4. **Evaluation**
   * Predictions tested on unseen chest X-rays.
   * Model output includes predicted class and probability.

# Results
* *Example Predictions:*
* *Chest X-ray (Pneumonia)* → Prediction: *PNEUMONIA* (Probability: *0.9960*)
  * *Chest X-ray (Normal)* → Prediction: *NORMAL* (Probability: *0.9863*)
* The model achieved **high confidence and accuracy** in distinguishing between normal and pneumonia cases.
* The use of **ResNet-50 transfer learning** significantly boosted performance compared to training from scratch.

# Conclusion
The pneumonia detection model demonstrates **strong reliability** in classifying chest X-rays with high confidence. By using **ResNet-50 transfer learning**, the system efficiently differentiates between pneumonia and normal cases. This approach holds potential as a **clinical decision support tool**, aiding radiologists in early and accurate diagnosis.

*Future Improvements:*
* Expanding dataset with diverse samples.
* Applying advanced augmentation techniques.
* Testing in real-world hospital settings for clinical validation.
