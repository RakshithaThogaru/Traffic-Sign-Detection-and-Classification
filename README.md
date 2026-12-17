# Traffic Sign Detection and Classification Using CNN

## Project Overview

This project focuses on developing a Deep Learning model for Traffic Sign Detection and Classification using a Convolutional Neural Network (CNN).

The model identifies and classifies traffic sign images into 43 different categories using image preprocessing and deep learning techniques.

The project uses the provided DataMites dataset and demonstrates the complete workflow, including data loading, exploratory data analysis, image preprocessing, model development, training, evaluation, and prediction.

## Project Objectives

- Perform image preprocessing on traffic sign images.
- Explore and analyze the traffic sign dataset.
- Develop a CNN model to classify traffic signs.
- Evaluate model performance using appropriate classification metrics.
- Analyze incorrectly classified images.

## Dataset Description

The dataset contains 43 different traffic sign classes.

| Dataset | Number of Images |
|---|---:|
| Training | 39,209 |
| Testing | 12,630 |
| Total Classes | 43 |

**Dataset files:**
- `Train.csv` – Training image information and labels.
- `Test.csv` – Testing image information and labels.
- `Meta.csv` – Traffic sign class metadata.
- `Train/` – Training images.
- `Test/` – Testing images.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- OpenCV
- TensorFlow
- Keras
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. Data Collection and Loading
2. Exploratory Data Analysis (EDA)
3. Missing Value and Duplicate Analysis
4. Image Dimension Analysis
5. Image Resizing to 32 × 32 pixels
6. Image Normalization
7. Label Encoding
8. Training and Validation Split
9. CNN Model Development
10. Model Training and Evaluation
11. Classification Report and Confusion Matrix
12. Misclassification Analysis
13. Model Saving and Prediction

## CNN Model Architecture

The project uses a Convolutional Neural Network consisting of:

- Convolutional layers for feature extraction.
- Max Pooling layers for dimensionality reduction.
- Flatten layer to convert feature maps into a one-dimensional representation.
- Dense layer for classification learning.
- Dropout layer to reduce overfitting.
- Softmax output layer for classifying 43 traffic sign categories.

## Model Performance

The CNN model achieved the following results:

| Evaluation Metric | Result |
|---|---:|
| Validation Accuracy | 99.58% |
| Test Accuracy | 96.62% |
| Test Loss | 0.1774 |
| Macro F1 Score | 0.9470 |
| Weighted F1 Score | 0.9657 |

**Test Evaluation:**
- Total test images: 12,630
- Correct predictions: 12,203
- Misclassified images: 427

## Model Evaluation

The model was evaluated using:

- Accuracy and Loss
- Classification Report
- Confusion Matrix
- Macro and Weighted F1 Scores
- Misclassified Image Analysis

## Challenges and Solutions

- **Different image dimensions:** Standardized all images to 32 × 32 pixels.
- **Image normalization:** Scaled pixel values between 0 and 1.
- **Image path verification:** Checked image availability before preprocessing.
- **GPU availability:** Performed model training using the CPU environment.
- **Incorrect predictions:** Analyzed misclassified images to identify difficult traffic sign categories.

## Conclusion

The Traffic Sign Detection and Classification project was successfully developed using a Convolutional Neural Network.

The model achieved 96.62% test accuracy across 43 traffic sign classes. This project provided practical experience in image preprocessing, exploratory data analysis, CNN architecture, deep learning, model evaluation, and image classification.

## Project Files

- `Traffic_Sign_Detection_Project.ipynb` – Complete project implementation, analysis, model training, evaluation, and prediction.

## Author

**Rakshitha Thogaru**

GitHub: https://github.com/RakshithaThogaru

