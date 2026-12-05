
# L05 – Chihuahua or Muffin with CNN

## Course Information

- Student: Sandhya Chamakuri
- Course: Computer Vision and AI
- Course Number: ITAI 1378
- Institution: Houston Community College
- Assignment: L05
- Project Type: Image Classification

## Project Overview

This project uses a Convolutional Neural Network (CNN) to classify images as either Chihuahuas or muffins. The objective is to understand deep learning, image classification, model training, and performance evaluation.

## Technologies Used

- Python
- Google Colab
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Convolutional Neural Networks (CNN)

## Dataset Information

- Training images: 120
- Validation images: 30
- Number of classes: 2
- Classes: Chihuahua and Muffin
- Image dimensions: 224 x 224 pixels

The dataset was accessed through the GitHub repository provided for the course lab.

## Model Architecture

The CNN architecture includes:

- Three convolutional layers
- 32, 64, and 128 output channels
- ReLU activation functions
- Max-pooling layers
- Fully connected layers

## Project Implementation

1. Set up the environment in Google Colab.
2. Import the required Python libraries.
3. Load and preprocess the image dataset.
4. Apply image transformations and augmentation.
5. Train the CNN classification model.
6. Evaluate model performance.
7. Experiment with different training epochs.
8. Analyze correct and incorrect predictions.

## Model Evaluation Results

| Experiment | Validation Accuracy |
|------------|---------------------|
| 10 Epochs | 96.67% |
| 15 Epochs | 93.33% |

Increasing the number of training epochs did not improve the final validation accuracy. This experiment demonstrated that additional training does not always produce better results.

## Challenges and Solutions

- Resolved Python syntax errors by replacing placeholder values with valid image dimensions.
- Modified the model training parameters from 10 to 15 epochs.
- Examined incorrect predictions to understand model limitations.
- Compared training and validation performance.

## Skills and Learning Outcomes

- Understanding CNN architecture
- Image preprocessing and augmentation
- Training deep learning models
- Evaluating classification accuracy
- Troubleshooting Python errors
- Understanding potential overfitting
- Analyzing model predictions

## Limitations

The dataset is relatively small. Some Chihuahua images were incorrectly classified as muffins because of visually similar features.

Additional training data and further testing could help improve model reliability.

## Ethical Considerations

Image classification models should be evaluated carefully for accuracy, dataset bias, privacy, and reliability before being used in real-world applications.

## Project Files

- Jupyter Notebook: Python implementation and saved outputs
- Reflective Journal: Project explanation, experiments, challenges, and learning outcomes

## Conclusion

This lab provided hands-on experience with CNN-based image classification using PyTorch and Google Colab. It improved my understanding of deep learning, model evaluation, and the importance of experimenting with training parameters.
