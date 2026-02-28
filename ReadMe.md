🦺 Construction Site Safety Detection System (YOLOv8)
📌 Overview

This project focuses on improving safety compliance at construction sites using computer vision. The system detects whether workers are wearing essential safety equipment (such as helmets and safety vests) in real time.

Using a pretrained YOLOv8 object detection model along with custom-trained data, the system analyzes images or video frames and identifies safety violations automatically.

The main objective of this project is to demonstrate how AI-powered monitoring can reduce workplace accidents and improve safety enforcement.

🚀 Problem Statement

Construction sites are high-risk environments where failure to wear protective gear can lead to serious injuries. Manual monitoring is time-consuming and error-prone.

This project aims to build an automated system that:

Detects workers in real-time

Identifies whether safety gear is present

Flags potential violations instantly

🧠 Approach

The system was built using the following steps:

Data collection and labeling of safety equipment images

Training a YOLOv8 model on labeled data

Integrating OpenCV for real-time frame capture

Performing inference on live webcam/video feed

Displaying detection results with bounding boxes and labels

The model classifies objects such as:

Helmet

No Helmet

Safety Vest

No Safety Vest

🛠️ Technologies Used

Python

YOLOv8

OpenCV

NumPy

Roboflow (for dataset preparation and labeling)

📊 Features

✔ Real-time detection using webcam/video input
✔ Bounding box visualization
✔ Classification of safety compliance
✔ Custom-trained model support
✔ Expandable for additional safety gear detection

▶️ How to Run
1️⃣ Clone the repository
git clone https://github.com/your-username/construction-safety-detection.git
2️⃣ Install dependencies
pip install ultralytics opencv-python numpy
3️⃣ Run the notebook

Open:

Construction_SiteChecking.ipynb

Run all cells to start detection.

📈 Results

Successfully detected safety equipment in test images and video frames

Demonstrated real-time inference capability

Reduced need for manual monitoring

(You can add screenshots in this section for better presentation.)

📚 Learning Outcomes

Through this project, I gained practical experience in:

Object detection using YOLOv8

Image preprocessing and dataset labeling

Model training and evaluation

Real-time computer vision deployment

🔮 Future Improvements

Deploying as a web application

Adding alert/notification system

Improving accuracy with larger datasets

Integrating with CCTV systems for real-world deployment
