# Temporal Window Selection via Direct Preference Optimization (DPO) for Edge Computer Vision

A research and engineering project focused on dynamic temporal window selection for edge computer vision using **Direct Preference Optimization (DPO)**, developed during a summer internship at **Kaliber.ai** (hosted at **IIT Guwahati**).

## Overview

Running heavy object detectors on every frame or window is often wasteful on compute-constrained edge devices. This project introduces a lightweight **~1M-parameter Transformer gating policy** trained with **Direct Preference Optimization (DPO)** to select informative temporal windows dynamically.

Given **8-frame window embeddings** extracted from a frozen **DINOv2-Small** backbone, the gating policy decides when to invoke a heavier object detector (**RF-DETR-Nano**), balancing detection coverage against compute overhead.

## Key Contributions & Results

* **DPO Transformer Gating Policy (~1M Parameters):** Learns to prioritize high-value temporal windows over redundant frames without relying on fixed uniform sampling.
* **Frozen Backbone + Selective Detector Pipeline:** Pairs 8-frame representations from a frozen **DINOv2-Small** encoder with selective execution of **RF-DETR-Nano**.
* **Benchmark Performance (EPFL IXMAS):**
  * **95% pairwise validation accuracy**.
  * **Up to 49.4% reduction** in computational load.
  * **~1.8× more relevant frames captured** compared to uniform-stride baselines under an equivalent compute budget.
* **Foundational R&D Modules:** Supported by earlier internship investigations into **multi-camera stereo calibration** and **comparative case studies on lightweight Vision Transformers (ViTs)** to map geometric and real-time latency constraints.

## Project Structure
Find out more about this project in this GitHub repo: https://github.com/Dexter0013/Direct-Preference-Optimization-Case-Studies
