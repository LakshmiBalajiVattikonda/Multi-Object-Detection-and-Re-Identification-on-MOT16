
# Multi-Object Detection and Re-Identification on MOT16

## Project Overview
This project implements a deep learning-based multi-object detection, tracking, and re-identification system using the MOT16 dataset. It detects pedestrians and maintains unique tracking IDs across video frames, including crowded environments.

## Project Objectives
- Detect multiple pedestrians in video sequences.
- Assign and maintain unique tracking IDs.
- Handle occlusion and crowded environments.
- Reduce missed detections and improve tracking performance.
- Compare baseline and final model performance.

## Methodology
- **Faster R-CNN:** Pedestrian detection.
- **Siamese ResNet-18:** Person re-identification.
- **IoU:** Bounding box matching.
- **Appearance Features:** Identity matching across frames.

## Technologies Used
- Python
- PyTorch
- OpenCV
- NumPy
- Google Colab
- MOT16 Dataset

## Performance Evaluation
- Multiple Object Tracking Accuracy (MOTA)
- Identity F1 Score (IDF1)
- ID Switches
- Missed Detections

## Key Features
- Multi-object detection and tracking.
- Unique pedestrian ID assignment.
- Appearance-based person re-identification.
- Occlusion handling.
- Video visualization with bounding boxes and tracking IDs.
- Baseline and final model comparison.

## Applications
- Intelligent video surveillance
- Crowd monitoring
- Autonomous vehicles
- Pedestrian tracking
- Smart transportation systems

## Conclusion
The proposed system combines deep learning-based object detection and appearance-based re-identification to improve pedestrian tracking performance on the MOT16 dataset.
