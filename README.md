

# Wear It Right: Shemagh Object Detection & Spatial Reasoning

An advanced computer vision project focused on cultural heritage and spatial reasoning, inspired by the Saudi Arabian Shemagh. This project was built for the **DAL "Wear It Right" Challenge**, involving both object detection (localization) and binary classification tasks.

## 215; Project Objective
The goal is to build an end-to-end AI workflow capable of understanding visual context and spatial relationships to determine if a shemagh is being worn correctly on a person's head. 

The model successfully handles complex edge cases, including:
- A person without a shemagh.
- A shemagh without a person.
- Images containing neither.

## 🛠️ Tech Stack & Architecture
- **Framework:** Python, PyTorch / Ultralytics YOLO
- **Task Type:** Object Detection (YOLO format `[class score x y w h]`) + Binary Classification
- **Data Engineering:** Handled intentional dataset class imbalance and normalized bounding box coordinates.

## 📊 Evaluation Metric
Submissions are evaluated using a custom combined metric to balance localization precision and classification accuracy:
$$\text{Final Score} = 0.5 \times \text{mAP\@[0.5:0.95]} + 0.5 \times \text{F1-Score}$$

- **mAP\@[0.5:0.95]:** Evaluates the precision of bounding boxes for the head and shemagh.
- **F1-Score:** Measures the accuracy of the binary classification (`right_place`).

## 📁 Repository Structure
```text
├── train_labels.csv      # Metadata and targets
├── shemagh_detection.ipynb # Main training/inference script
├── README.md             # Project documentation
└── .gitignore            # Excludes heavy image datasets/weights