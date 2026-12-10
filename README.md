# Plant Leaf Disease Classification

## Project Overview

This project focuses on classifying tomato leaf diseases using Machine Learning and Deep Learning techniques. It compares traditional ML algorithms with deep learning models to identify the most effective approach for disease classification.

The project uses image processing and feature extraction techniques to identify patterns in tomato leaf images and classify them into 10 categories.

## Dataset

- Dataset PlantVillage
- Total Images 16,011
- Number of Classes 10
- Training Images 11,207
- Validation Images 2,402
- Testing Images 2,402

The dataset contains healthy tomato leaves and leaves affected by different diseases.

## Technologies Used

- Python
- NumPy and Pandas
- OpenCV
- Scikit-learn
- TensorFlow  Keras
- Matplotlib and Seaborn
- Scikit-image

## Project Workflow

1. Dataset collection and exploration
2. Image preprocessing and resizing
3. Dataset splitting into training, validation, and testing sets
4. Feature extraction using
   - Histogram of Oriented Gradients (HOG)
   - Local Binary Patterns (LBP)
   - HSV Color Histograms
5. Feature scaling
6. Model development and training
7. Model evaluation and comparison

## Models Implemented

### Traditional Machine Learning
- Support Vector Machine (SVM-style classifier using SGDClassifier)
- Random Forest Classifier

### Deep Learning
- Custom Convolutional Neural Network (CNN)
- MobileNetV2 using Transfer Learning

## Model Performance

Test accuracy comparison

 Model  Test Accuracy 
------
 Random Forest  95.42% 
 SVM (SGDClassifier)  90.47% 
 MobileNetV2  85.76% 
 Custom CNN  69.15% 

Best-performing model Random Forest achieved the highest test accuracy of 95.42%.

## Results

The experiments show that traditional machine learning models using handcrafted image features performed better than the deep learning models in this particular experiment.

The project includes saved model files, confusion matrices, and training histories for further analysis.

## Project Structure

```text
Plant-Leaf-Disease-Classification
├── notebooks
│   └── Plant_Leaf_Disease_Classification.ipynb
├── models
├── results
├── requirements.txt
├── .gitignore
└── README.md
```

## How to Run

1. Clone the repository.
2. Install the required dependencies

```bash
pip install -r requirements.txt
```

3. Download the PlantVillage dataset from Kaggle.
4. Open the notebook in Jupyter Notebook or Google Colab.
5. Update the dataset path if required.
6. Run the notebook cells to reproduce the experiments.

## Dataset Source

[PlantVillage Dataset – Kaggle](httpswww.kaggle.comdatasetsarjuntejaswiplant-village)

## Future Improvements

- Experiment with data augmentation.
- Fine-tune pretrained deep learning models.
- Evaluate performance on real-world tomato leaf images.
- Improve model generalization across different lighting and background conditions.

## Author

Developed as a Machine Learning and Deep Learning project.
