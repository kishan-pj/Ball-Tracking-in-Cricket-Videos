# AI-Based Cricket Ball Detection and Trajectory Tracking

## Project Overview
This project focuses on detecting and tracking a cricket ball in match videos using **Artificial Intelligence (AI)**, **Computer Vision**, and **Deep Learning**. The objective is to automatically detect the cricket ball in each video frame and visualize its trajectory for sports analytics applications.

The cricket ball is one of the smallest and fastest-moving objects in a cricket video, often occupying **less than 15 pixels** in a frame. Factors such as motion blur, player occlusion, varying lighting conditions, and complex backgrounds make accurate detection a challenging computer vision problem.

To address this challenge, a custom dataset was created by extracting frames from cricket videos, manually annotating the cricket ball using **Roboflow**, training a deep learning object detection model, and performing inference on unseen videos. The detected ball positions were then used to generate an initial trajectory visualization.

---

## Features
- **Cricket Ball Detection**: Accurately locates the ball across video frames.
- **Bounding Box Prediction**: Draws bounding boxes around detected balls with confidence scores.
- **Ball Trajectory Tracking**: Generates and visualizes the movement path of the ball over time.

---

## Project Workflow
```text
   [ Input Cricket Video ]
              │
              ▼
    [ Video Information ]
              │
              ▼
     [ Frame Extraction ]
              │
              ▼
[ Manual Annotation (Roboflow) ]
              │
              ▼
      [ Model Training ]
              │
              ▼
   [ Cricket Ball Detection ]
              │
              ▼
     [ Trajectory Tracking ]
              │
              ▼
       [ Output Video ]
```

---

## Technologies Used

### Programming Language
- **Python**

### Libraries
- **OpenCV**
- **Roboflow Inference SDK**
- **OS**

### Tools
- **Roboflow**
- **Visual Studio Code**
- **Jupyter Notebook**
- **Git & GitHub**

---

## Dataset Preparation
The dataset preparation process consists of the following steps:

1. **Collect** cricket videos.
2. **Extract** video frames using OpenCV.
3. **Upload** extracted frames to Roboflow.
4. **Manually annotate** the cricket ball using bounding boxes.
5. **Split** the dataset into training, validation, and testing sets.
6. **Train** the object detection model.

---

## Ball Detection Process
The detection pipeline performs the following operations during inference:

* Load the trained Roboflow model.
* Read the input video frame by frame.
* Perform deep learning inference.
* Detect the cricket ball.
* Draw bounding boxes around detected balls.
* Display confidence scores.
* Save the annotated output video.


---

## Project Structure
```text
BALL_TRACKING IN CRICKET VIDEOS/
├── dataset/
├── frames/
├── trajectory/
│   └── trajectory ouputs video link.txt
├── Video detection output/
│   └── Ball detection outputs video link.txt
├── .gitignore
├── first.ipynb
├── readme.md
└── requirements.txt
```

---

## Project Outcome
This project demonstrates the feasibility of using **Computer Vision** and **Deep Learning** for automated cricket ball detection in match videos. A custom annotated dataset was used to train an object detection model capable of identifying the cricket ball and generating an initial trajectory visualization. The developed workflow provides a solid foundation for future improvements in cricket ball tracking systems for sports analytics.

Drive link for output videos - https://drive.google.com/drive/folders/154txSCWcObozvw-rLugEMkDpMjW6U9ls?usp=sharing


---

## Future Improvements
* Improve trajectory accuracy using a **Kalman Filter**.
* Generate **smoother trajectory curves**.
* **Increase the dataset size** for better detection performance under diverse environments.
* **Compare different object detection models** (e.g., YOLO, RF-DETR, Faster R-CNN).
* Estimate **ball speed** and identify the **bounce point**.
* Improve robustness under severe **motion blur** and **player occlusion**.

---


