\# 🤖 Internship Project Portfolio: AI in Medical Diagnostics



This repository showcases a collection of projects completed during my internship, focusing on the application of \*\*Machine Learning\*\* and \*\*Deep Learning\*\* to solve challenges in medical diagnostics. The projects demonstrate a range of skills from classical machine learning on tabular data to advanced deep learning techniques for medical image analysis.



---



\## 📂 Projects at a Glance



| # | Project Title                                  | Domain                | Key Techniques                                    | Technologies Used                                |

|:-:|------------------------------------------------|-----------------------|---------------------------------------------------|--------------------------------------------------|

| 1 | \*\*Heart Disease Prediction\*\* | Predictive Analytics  | Logistic Regression, Random Forest, Data Viz      | `scikit-learn`, `pandas`, `seaborn`                |

| 2 | \*\*Breast Cancer Detection\*\* | Medical Imaging       | Custom CNN, Transfer Learning (VGG16, ResNet50)   | `PyTorch`, `torchvision`, `matplotlib`             |

| 3 | \*\*Skin Cancer Detection\*\* | Dermatology Imaging   | Transfer Learning (Fine-tuned ResNet-50)          | `PyTorch`, `DataLoader`, `Kaggle`                  |

| 4 | \*\*Pneumonia Detection from Chest X-rays\*\* | Radiology Imaging     | Transfer Learning (Fine-tuned ResNet-50)          | `PyTorch`, `DataLoader`, `Kaggle`                  |



---



\## 💻 Detailed Project Descriptions



\### ❤️ 1. Heart Disease Prediction

A machine learning project to predict the presence of heart disease based on various medical attributes.



\* \*\*Objective\*\*: To build a robust classifier to identify patients at risk of heart disease, aiding in early diagnosis.

\* \*\*Methodology\*\*:

&nbsp;   \* Performed data loading, cleaning, and exploratory data analysis.

&nbsp;   \* Visualized feature correlations with a heatmap to understand inter-variable relationships.

&nbsp;   \* Trained and evaluated classical machine learning models.

\* \*\*Models\*\*: Logistic Regression, Random Forest.

\* \*\*Evaluation\*\*: Assessed model performance using \*\*Accuracy\*\*, \*\*Precision\*\*, \*\*Recall\*\*, and the \*\*Confusion Matrix\*\*.



\### 🧪 2. Breast Cancer Detection from Histopathological Images

A deep learning project to detect breast cancer from microscopic images of tissue samples.



\* \*\*Objective\*\*: To accurately classify histopathological images as either \*\*benign\*\* (non-cancerous) or \*\*malignant\*\* (cancerous).

\* \*\*Methodology\*\*:

&nbsp;   \* Preprocessed over 500 images from a Kaggle dataset, including resizing to 128x128 and pixel normalization.

&nbsp;   \* Built a custom Convolutional Neural Network (CNN) from scratch, achieving \*\*~73% accuracy\*\*.

&nbsp;   \* Implemented transfer learning by fine-tuning pre-trained models like \*\*VGG16\*\* and \*\*ResNet50\*\*.

\* \*\*Models\*\*: Custom CNN, VGG16, ResNet50.

\* \*\*Tools\*\*: Utilized PyTorch’s `ImageFolder` and `DataLoader` for efficient data handling.



\### 🔬 3. Skin Cancer Detection using Deep Learning

A deep learning model fine-tuned to classify dermoscopic images for early skin cancer detection.



\* \*\*Objective\*\*: To create an AI-powered tool to assist dermatologists by distinguishing between \*\*benign\*\* and \*\*malignant\*\* skin lesions.

\* \*\*Methodology\*\*:

&nbsp;   \* Leveraged a pre-trained \*\*ResNet-50\*\* model and applied transfer learning on a Kaggle dataset.

&nbsp;   \* Modified the final fully connected layer for binary classification.

&nbsp;   \* Trained the model using `Adam` optimizer and `CrossEntropyLoss` on a GPU for efficiency.

\* \*\*Model\*\*: Fine-tuned ResNet-50.

\* \*\*Results\*\*: The model demonstrated \*\*high accuracy and confidence\*\*, producing probability scores over \*\*99%\*\* for correct predictions.



\### 🫁 4. Pneumonia Detection from Chest X-rays

An AI-driven model to detect pneumonia from chest X-ray images, providing a crucial tool for timely diagnosis.



\* \*\*Objective\*\*: To classify chest X-rays as \*\*Normal\*\* or \*\*Pneumonia\*\* to support clinical decision-making.

\* \*\*Methodology\*\*:

&nbsp;   \* Used a pre-trained \*\*ResNet-50\*\* architecture with transfer learning on the Kaggle Chest X-ray Pneumonia Dataset.

&nbsp;   \* The model's final layer was adapted for binary classification.

&nbsp;   \* The system was trained to output both a class prediction and a confidence probability.

\* \*\*Model\*\*: Fine-tuned ResNet-50.

\* \*\*Results\*\*: The model achieved \*\*strong reliability and high confidence\*\*, accurately classifying test images with probabilities like \*\*99.6%\*\* for Pneumonia and \*\*98.6%\*\* for Normal cases.



---



\## 🛠️ Consolidated Technical Skills



\* \*\*Programming Language\*\*: Python

\* \*\*Data Science \& Machine Learning\*\*:

&nbsp;   \* \*\*Libraries\*\*: Pandas, NumPy, Scikit-learn

&nbsp;   \* \*\*Algorithms\*\*: Logistic Regression, Random Forest

\* \*\*Deep Learning\*\*:

&nbsp;   \* \*\*Framework\*\*: PyTorch, Torchvision

&nbsp;   \* \*\*Architectures\*\*: CNNs, ResNet-50, VGG16

&nbsp;   \* \*\*Concepts\*\*: Transfer Learning, Fine-Tuning, Data Augmentation, Image Classification

\* \*\*Data Visualization\*\*: Matplotlib, Seaborn

\* \*\*Tools\*\*: Jupyter Notebook, VS Code, Kaggle

