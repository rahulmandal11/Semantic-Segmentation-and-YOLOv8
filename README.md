# Semantic Segmentation and YOLOv8 Labs (Computer Vision)

This repository contains Computer Vision practical lab implementations:

- **Lab 3:** Semantic Segmentation using **U-Net** (TensorFlow / Keras)  
- **Lab 4:** Object Detection using **YOLOv8** (Ultralytics) on Video  

Both labs include:
- Step-by-step workflow
- Professor-style comments
- Output visualization
- Conclusion at the end of each lab

---

## 📂 Repository Structure

Semantic-Segmentation-and-YOLOv8-Labs/
│
├── Lab-3-Semantic-Segmentation-UNet/
│   ├── Lab_3_Semantic_Segmentation_UNet.ipynb
│   └── README.md
│
├── Lab-4-YOLOv8-Object-Detection/
│   ├── Lab_4_Object_Detection_YOLOv8.ipynb
│   └── README.md
│
├── requirements.txt
└── README.md

---

##  Lab 3: Semantic Segmentation using U-Net

### Aim
To implement semantic segmentation using a U-Net architecture and understand the complete workflow:
dataset loading, preprocessing, model building, training, and prediction.

### Key Concepts
- Encoder–Decoder CNN architecture  
- Skip connections for preserving spatial details  
- Dice Loss for segmentation tasks  
- Visualization of predicted masks  


---

##  Lab 4: Object Detection using YOLOv8

### Aim
To perform real-time object detection on a video using a pre-trained YOLOv8 model.

### Key Concepts
- YOLOv8 pre-trained model inference  
- Video processing using OpenCV  
- Bounding box visualization  
- Saving output video  
---

## ⚙️ Installation

Install all required dependencies using:

```bash
pip install -r requirements.txt
