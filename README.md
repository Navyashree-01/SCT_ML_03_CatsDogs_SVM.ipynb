# SCT_ML_03_CatsDogs_SVM.ipynb
# SCT_ML_03_CatsDogsClassification

## Project Overview

This project implements a Support Vector Machine (SVM) model to classify images of cats and dogs. The model is trained on image data from a Kaggle Cats vs Dogs dataset and predicts whether a given image belongs to a cat or a dog.

## Objective

To build an image classification model using Support Vector Machine (SVM) and classify images into two categories:

* Cat
* Dog

## Dataset

Dataset: Dogs vs Cats Dataset (Kaggle)

The dataset contains images of cats and dogs. Images were resized and converted into numerical feature vectors before training the model.

## Technologies Used

* Python
* Google Colab
* NumPy
* OpenCV
* Scikit-learn
* Matplotlib

## Machine Learning Algorithm

Support Vector Machine (SVM)

Kernel Used:

* Linear Kernel

## Project Workflow

1. Download and load the dataset.
2. Extract image files.
3. Resize images to 64 × 64 pixels.
4. Convert images into feature vectors.
5. Assign labels:

   * Cat = 0
   * Dog = 1
6. Split the dataset into training and testing sets.
7. Train the SVM classifier.
8. Evaluate model accuracy.
9. Predict whether a test image is a cat or dog.
10. Visualize sample predictions.

## Results

The SVM model successfully classified cat and dog images and achieved satisfactory accuracy on the test dataset.

## Files Included

* SCT_ML_03_CatsDogs_SVM.ipynb
* README.md
* Screenshots

  * dataset_loaded.png
  * training_complete.png
  * accuracy.png
  * prediction.png
  * sample_image.png
  
<img width="441" height="681" alt="Screenshot 2026-06-18 170418" src="https://github.com/user-attachments/assets/a23cd9f5-ad1c-4bfe-a227-ab0fdeeee5e2" />
