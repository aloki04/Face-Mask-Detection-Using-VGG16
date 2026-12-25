# Real-Time Face Mask Detection Using VGG16

## Project Overview

This project implements a Real-Time Face Mask Detection System using Deep Learning and Computer Vision.

The system uses Transfer Learning with the pre-trained VGG16 architecture to classify images into two categories:

- With Mask
- Without Mask

The trained model is integrated with OpenCV to perform real-time face mask detection through a webcam.

## Objectives

- Implement Transfer Learning using the VGG16 architecture.
- Develop an image classification model for face mask detection.
- Classify facial images into mask and no-mask categories.
- Integrate the trained model with OpenCV.
- Perform real-time predictions using a webcam.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| TensorFlow | Deep Learning Framework |
| Keras | Model Development |
| VGG16 | Transfer Learning |
| OpenCV | Real-Time Image Processing |
| NumPy | Numerical Operations |
| Google Colab | Model Development and Training |

## Model Architecture

VGG16 is a pre-trained Convolutional Neural Network (CNN) originally trained on the ImageNet dataset.

In this project, Transfer Learning was applied by leveraging the pre-trained VGG16 architecture for face mask classification.

The model was adapted for binary classification:

1. Load the pre-trained VGG16 model.
2. Utilize the learned features for image classification.
3. Add classification layers for the two target categories.
4. Train the model using the face mask dataset.
5. Use the trained model for predictions.

## Project Workflow

1. Dataset Collection
2. Image Preprocessing
3. Image Resizing
4. Transfer Learning Using VGG16
5. Model Training
6. Model Evaluation
7. Model Saving
8. Real-Time Detection Using OpenCV

## Project Structure

```text
Face-Mask-Detection-Using-VGG16/
│
├── notebooks/
│   └── Face_Mask_Transfer_Learning.ipynb
│
├── model/
│   └── face_mask_model.keras
│
├── results/
│   └── prediction_results.png
│
├── requirements.txt
└── README.md
```

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/Face-Mask-Detection-Using-VGG16.git
```

Navigate to the project directory:

```bash
cd Face-Mask-Detection-Using-VGG16
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

## Real-Time Detection

The trained model is integrated with OpenCV to capture webcam frames and perform face mask predictions in real time.

The system displays the predicted class on the detected face.

## Results

The model performs binary classification:

- With Mask: Identifies faces wearing masks.
- Without Mask: Identifies faces not wearing masks.

Real-time predictions are demonstrated using a webcam.

## Future Improvements

- Improve classification accuracy.
- Test the model under different lighting conditions.
- Extend detection to multiple faces simultaneously.
- Improve real-time prediction performance.
- Deploy the system as a web application.

## Author

**Aloki Umesh**

Computer Science and Engineering

## Acknowledgement

This project was developed as a hands-on learning experience in Deep Learning, Transfer Learning, and Computer Vision.
