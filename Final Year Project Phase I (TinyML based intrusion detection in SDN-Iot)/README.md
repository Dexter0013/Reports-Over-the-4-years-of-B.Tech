# Four-Tier EdgeAI-SDN: TinyML DDoS Detection and Mitigation

A **Four-Tier EdgeAI-SDN** anomaly detection and mitigation framework for identifying and blocking volumetric Distributed Denial-of-Service (DDoS) attacks, such as TCP SYN, UDP, and ICMP flooding, at the edge using **TinyML** (`emlearn` quantized Decision Trees) and **OpenFlow 1.3** Software-Defined Networking. Developed as a final-year major project (Phase 1) in college.

## Overview

Centralized controller or cloud-based DDoS detection in Software-Defined Networking (SDN) can introduce telemetry overhead, bandwidth bottlenecks, controller CPU saturation, and higher detection latency. This project offloads real-time anomaly classification to lightweight edge nodes using depth-bounded Decision Trees (`max_depth = 4`) compiled into a standalone C header (`dt_model.h`, under 15 KB) with 16-bit integer boundary clamping. When an attack is detected, alerts are raised and the **Ryu** SDN controller installs high-priority `DROP` rules on switch `s1` while recording event logs to `dataflow.json`.

## Four-Tier Architecture

The testbed runs in an isolated Ubuntu Linux environment inside Oracle VM VirtualBox:
* **Data Plane:** Mininet and Open vSwitch (OVS) with OpenFlow 1.3, collecting flow telemetry (`rate`, `var`, `syn`, `dur`, `packet count`, and `byte count`)
* **Edge TinyML Layer:** Quantized Decision Tree (`max_depth = 4`, 16-bit integer boundary clamping) compiled via `emlearn` into `dt_model.h` (`ddos_model_predict()`, `< 15 KB`) for simulated ESP32 and Raspberry Pi OS / Pico W nodes
* **Control Plane:** Ryu SDN controller pushing high-priority `DROP` flow rules to switch `s1` upon attack detection
* **Operator & Monitoring Layer:** Interactive Control & Operator GUI (port `:5000`) and event logging to `dataflow.json`

## Key Results & Benchmarks

* **Classification Metrics:** Over **90+ precision, recall, and F1-score** on flood test traffic with clear separation between normal traffic and flood attacks
* **Edge Inference Latency:** **10–30 microseconds** on edge targets (**7–21 microseconds** in Wokwi hardware-in-the-loop tests)
* **Central Controller Comparison:** Compared against **354–803 milliseconds** when handled by a central controller
* **Automated Mitigation & Logging:** Triggers alerts, installs high-priority `DROP` rules on switch `s1`, and writes event logs to `dataflow.json`

## Tech Stack

* **SDN & Virtualization:** Ubuntu Linux (Oracle VM VirtualBox), Mininet, Open vSwitch (OVS), OpenFlow 1.3, Ryu SDN Controller
* **TinyML & Edge:** Depth-bounded Decision Trees (`max_depth = 4`), 16-bit integer clamping, `emlearn`, C (`dt_model.h` / `ddos_model_predict()`), ESP32 (simulated / Wokwi), Raspberry Pi OS / Pico W
* **Operator Interface & Logs:** Control & Operator GUI (`:5000`), `dataflow.json`

## Project Structure
Find out more about the project in this Github repo: https://github.com/Dexter0013/Tiny-ML-Case-Study
