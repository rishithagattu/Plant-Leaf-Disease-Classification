# Plant Leaf Disease Classification

A Machine Learning and Deep Learning project focused on automated tomato leaf disease classification using image processing, feature extraction, Convolutional Neural Networks, and transfer learning.

## Project Overview

This project explores different Machine Learning and Deep Learning approaches for identifying tomato leaf diseases from images.

The objective is to develop and evaluate image classification models capable of recognizing disease-specific patterns in tomato leaves and classifying them into 10 categories.

The project includes handcrafted feature extraction techniques, a custom Convolutional Neural Network (CNN), and transfer learning using MobileNetV2.

## Dataset

**Dataset:** PlantVillage – Tomato Leaf Images

- Total images: 16,011
- Number of classes: 10
- Training images: 11,207
- Validation images: 2,402
- Testing images: 2,402

**Dataset source:** [PlantVillage Dataset – Kaggle](https://www.kaggle.com/datasets/arjuntejaswi/plant-village)

The dataset contains healthy tomato leaves and leaves affected by various diseases.

The dataset is not included in this repository. Download it from Kaggle before running the notebook.

## Disease Classes

1. Tomato Bacterial Spot
2. Tomato Early Blight
3. Tomato Late Blight
4. Tomato Leaf Mold
5. Tomato Septoria Leaf Spot
6. Tomato Spider Mites
7. Tomato Target Spot
8. Tomato Tomato Mosaic Virus
9. Tomato Yellow Leaf Curl Virus
10. Tomato Healthy

## Technologies Used

- **Programming:** Python
- **Data Processing:** NumPy, Pandas
- **Image Processing:** OpenCV, Pillow
- **Feature Extraction:** HOG, LBP, HSV Histograms
- **Machine Learning:** Scikit-learn
- **Deep Learning:** TensorFlow, Keras
- **Visualization:** Matplotlib, Seaborn

## Project Workflow

1. Dataset collection and exploration
2. Image preprocessing and resizing
3. Stratified dataset splitting into training, validation, and testing sets
4. Handcrafted feature extraction:
   - Histogram of Oriented Gradients (HOG)
   - Local Binary Patterns (LBP)
   - HSV Color Histograms
5. Feature scaling
6. Traditional ML model development
7. Custom CNN architecture development and training
8. Transfer learning using MobileNetV2
9. Model evaluation and performance comparison

## Models Implemented

### Machine Learning Models

- **Support Vector Machine:** Implemented using SGDClassifier with hinge loss.
- **Random Forest Classifier:** Trained using extracted image features.

### Deep Learning Models

- **Custom CNN:** A convolutional neural network developed using TensorFlow and Keras to learn disease-related visual features directly from leaf images.
- **MobileNetV2:** A transfer learning approach using an ImageNet-pretrained architecture with frozen base layers and a custom classification layer for the 10 tomato leaf categories.

## Model Performance

The following table presents the test accuracy obtained by each model.

| Model | Test Accuracy |
|---|---:|
| Random Forest | 95.42% |
| SVM (SGDClassifier) | 90.47% |
| **MobileNetV2** | **85.76%** |
| Custom CNN | 69.15% |

## Key Findings

- Successfully developed an end-to-end image classification workflow for identifying 10 tomato leaf categories.
- Implemented a custom CNN capable of learning visual patterns from leaf images, achieving 69.15% test accuracy.
- Applied transfer learning with MobileNetV2, achieving **85.76% test accuracy**, demonstrating the effectiveness of pretrained image representations for plant disease classification.
- Explored both handcrafted image features and deep learning-based feature learning to understand different approaches to image classification.
- Evaluated all four models using a common test dataset and compared their classification performance.

The experiments provide a foundation for further improving deep learning performance through fine-tuning, data augmentation, and additional architecture experimentation.

## Results and Evaluation

The repository includes:

- Model comparison results
- Confusion matrices
- CNN training history
- MobileNetV2 training history

**Note:** The Random Forest model's training code and evaluation results are included in the notebook, but its trained model file is not included because of its file size.

## Project Structure

```text
Plant-Leaf-Disease-Classification/
│
├── models/
│   ├── svm_model.joblib
│   ├── custom_cnn_model.keras
│   ├── mobilenetv2_model.keras
│   ├── feature_scaler.joblib
│   └── label_encoder.joblib
│
├── results/
│   ├── final_model_comparison.csv
│   ├── confusion matrices
│   └── training histories
│
├── Plant-Leaf-Disease-Classification.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/rishithagattu/Plant-Leaf-Disease-Classification.git
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Download the dataset

Download the PlantVillage dataset from:

[PlantVillage Dataset – Kaggle](https://www.kaggle.com/datasets/arjuntejaswi/plant-village)

Extract the dataset and update the dataset path in the notebook according to your environment.

### 4. Run the notebook

Open `Plant-Leaf-Disease-Classification.ipynb` using Google Colab or Jupyter Notebook and execute the cells in order.

## Future Improvements

- Experiment with data augmentation to improve model generalization.
- Fine-tune pretrained deep learning architectures.
- Explore additional CNN architectures.
- Evaluate models using real-world tomato leaf images.
- Improve classification performance under varying lighting and background conditions.

## Author

**Rishitha Gattu**

[GitHub Profile](https://github.com/rishithagattu)
