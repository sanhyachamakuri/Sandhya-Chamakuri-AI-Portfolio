
# License Plate Detection Using YOLO

## Course Information

- Course: Computer Vision and AI
- Course Number: ITAI 1378
- Institution: Houston Community College
- Project Type: Final Group Project
- Team Name: Bounding Box Crew

## Team Members

- Sandhya Chamakuri
- Keichara Opara

## Project Overview

This project implements a computer vision system that automatically detects vehicle license plates in images using a trained YOLOv8n object detection model. The system displays bounding boxes and confidence scores for detected license plates.

## Problem Statement

Manually identifying license plates in large numbers of vehicle images can be time-consuming. Automated license plate detection can support parking management, traffic monitoring, and vehicle identification systems.

## Technical Approach

- Prepared and verified the license plate dataset.
- Configured the YOLO dataset using a YAML file.
- Trained a pretrained YOLOv8n model using custom training data.
- Evaluated the model using validation images.
- Analyzed successful and unsuccessful detections.

## Technologies Used

- Python
- Google Colab
- Ultralytics YOLOv8n
- OpenCV
- NVIDIA T4 GPU
- GitHub

## Dataset Information

- Source: Kaggle
- Dataset: License Plate Dataset
- Total Images: 1,695
- Training Images: 1,526
- Validation Images: 169
- Number of Classes: 1
- Class Name: license_plate
- Annotation Format: YOLO bounding boxes

[Download Dataset](https://www.kaggle.com/datasets/ronakgohil/license-plate-dataset)

The dataset can be downloaded using KaggleHub. The complete public dataset is not included in this repository.

## Model Training Configuration

| Parameter | Configuration |
|---|---|
| Model | YOLOv8n |
| Epochs | 20 |
| Image Size | 640 x 640 |
| Batch Size | 16 |
| GPU | NVIDIA T4 |

## Final Model Results

| Metric | Result |
|---|---|
| Precision | 98.73% |
| Recall | 98.82% |
| mAP50 | 99.39% |
| mAP50-95 | 86.74% |

The model exceeded the original project targets for precision, recall, and mAP50. These results were obtained using the validation dataset. Performance on completely unseen real-world datasets has not yet been established.

## My Contributions

- Prepared and verified the dataset in Google Colab.
- Reviewed images, labels, and annotations.
- Configured the dataset for YOLO training.
- Ran the YOLO model training process.
- Tested and evaluated the trained model.
- Reviewed detection results and performance metrics.
- Saved trained model weights and results.
- Contributed to GitHub organization and project documentation.

## How to Run the Project

1. Open the project Jupyter notebook in Google Colab.
2. Install the required Python libraries.
3. Download the dataset using KaggleHub if training is required.
4. Load the saved trained YOLO model for inference.
5. Upload a vehicle image.
6. Run the prediction code.
7. Review the bounding boxes and confidence scores.

## Key Findings and Learning Outcomes

Through this project, I gained hands-on experience in:

- Computer vision and object detection
- Dataset preparation and verification
- GPU-based model training
- Model evaluation and performance metrics
- Python and Google Colab
- Technical troubleshooting
- GitHub project documentation
- Teamwork and collaboration

## Limitations and Future Improvements

- Improve detection under poor lighting conditions.
- Test additional unseen vehicle images.
- Improve detection of small or angled license plates.
- Explore real-time video detection.
- Explore OCR for license plate text recognition.

## Project Resources

- [Original GitHub Repository] https://github.com/sanhyachamakuri/License-Plate-Detection-YOLO
- [Working Demo Video] https://drive.google.com/file/d/1NqIu98LjqKcnVqo9FNlVC7AfIGayO2lh/view?ts=6b1221dd
- [Final Presentation Video] https://drive.google.com/file/d/1EStEVoCRmcRIQgAfg_QAD2duITDut_b3/view?ts=6b12289b

## AI Usage

ChatGPT was used as a learning and development support tool for understanding project requirements, troubleshooting, interpreting results, and organizing documentation.

## Project Status

Completed - Working Computer Vision Proof of Concept.
