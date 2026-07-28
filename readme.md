Project Overview
This project focuses on detecting and tracking a cricket ball in match videos using Artificial Intelligence (AI), Computer Vision, and Deep Learning techniques. The objective is to automatically detect the cricket ball in each video frame and visualize its trajectory for sports analytics applications.
The cricket ball is one of the smallest and fastest-moving objects in a cricket video, often occupying less than 15 pixels in a frame. Factors such as motion blur, player occlusion, varying lighting conditions, and complex backgrounds make accurate detection a challenging computer vision problem.
To address this challenge, a custom dataset was created by extracting frames from cricket videos, manually annotating the cricket ball using Roboflow, training a deep learning object detection model, and performing inference on unseen videos. The detected ball positions were then used to generate an initial trajectory visualization.

Features
1. Cricket Ball Detection
2. Ball Trajectory Tracking

Project Work Flow 

Input Cricket Video
        │
        ▼
Video Information
        │
        ▼
Frame Extraction
        │
        ▼
Manual Annotation (Roboflow)
        │
        ▼
Model Training
        │
        ▼
Cricket Ball Detection
        │
        ▼
Trajectory Tracking
        │
        ▼
Output Video



Technologies Used
Programming Language
Python 

Libraries
OpenCV
Roboflow Inference SDK
OS

Tools
Roboflow
Visual Studio Code
Jupyter Notebook
Git & GitHub

Dataset Preparation

The dataset preparation process consists of the following steps:

Collect cricket videos.
Extract video frames using OpenCV.
Upload extracted frames to Roboflow.
Manually annotate the cricket ball using bounding boxes.
Split the dataset into training, validation, and testing sets.
Train the object detection model.

Ball Detection Process
The detection pipeline performs the following operations:

•	Load the trained Roboflow model.
•	Read the input video frame by frame.
•	Perform deep learning inference.
•	Detect the cricket ball.
•	Draw bounding boxes around detected balls.
•	Display confidence scores.
•	Save the annotated video.

Cricket-Ball-Detection/
│
├── videos/
│   ├── video64.MP4
│
├── frames/
│   └── video01/
│
├── trajectory/
│   ├── trajectory_output.mp4
│
├── output/
│   └── output.mp4
│
├── first.ipynb
├── requirements.txt
├── README.md

Project Outcome
This project demonstrates the feasibility of using computer vision and deep learning for automated cricket ball detection in match videos. A custom annotated dataset was used to train an object detection model capable of identifying the cricket ball and generating an initial trajectory visualization. The project provides a strong foundation for future work on more accurate and robust cricket ball tracking systems for sports analytics.

