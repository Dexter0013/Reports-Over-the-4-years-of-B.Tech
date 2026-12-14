# Automated E-Waste Detection and Recognition System

An automated computer vision system for detecting and classifying electronic waste (e-waste) components using a fine-tuned **YOLOv8n** object detection model, paired with a **FastAPI** inference backend and an interactive frontend dashboard. Developed as part of an internship at **IIT Guwahati Technology Innovation and Development Foundation (IITG-TIDF)**.

## Overview

Growing volumes of electronic waste pose environmental, health, and economic challenges, while manual sorting and recycling can be inefficient, hazardous, and prone to resource loss. This project provides a lightweight, scalable detection pipeline to identify e-waste items across varied sizes, orientations, and cluttered real-world scenes, supporting safer handling and better resource recovery[cite: 1].

## Key Features

* **YOLOv8n Object Detection:** Uses the lightweight YOLOv8n architecture fine-tuned for e-waste recognition, achieving approximately **80% mAP@0.5** on the custom dataset.
* **Custom E-Waste Dataset:** Built on a curated and augmented dataset of **2,400+ annotated images** covering diverse real-world placements, scales, and cluttered backgrounds.
* **8 Target Categories:** Detects batteries, cables, keyboards, laptops, monitors, mice, printed circuit boards (PCBs), and phones.
* **Real-Time Inference & Dashboard:** Combines a FastAPI backend for image inference with an interactive frontend dashboard to inspect detected objects and confidence metrics.
* **Evaluation & Diagnostics:** Supports model performance analysis via confusion matrices and precision-recall curves[cite: 1].

## Dataset & Model Performance

* **Dataset Size:** 2,400+ annotated images (with data augmentation applied to improve robustness)
* **Classes (8):** Batteries, Cables, Keyboards, Laptops, Monitors, Mice, Printed Circuit Boards (PCBs), Phones
* **Benchmark Metric:** ~66.9% mAP@0.5 (fine-tuned YOLOv8n)
* **Evaluation Artifacts:** Confusion matrices and precision-recall curves[cite: 1]

## System Architecture

* **Model Layer:** Fine-tuned `YOLOv8n` weights for e-waste object detection.
* **Backend (`FastAPI`):** Exposes inference endpoints to process input images and return detections and confidence scores.
* **Frontend Dashboard:** Interactive UI for uploading/viewing images, inspecting bounding boxes/labels, and reviewing confidence metrics[cite: 1].

## Project Structure
To find out about the project, check out this GitHub repo: https://github.com/Dexter0013/ewaste-fastapi
