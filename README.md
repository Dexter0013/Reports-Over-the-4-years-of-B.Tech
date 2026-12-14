# Reports Over the 4 Years of B.Tech

A compiled archive of academic project reports, internship documentation, and engineering technical write-ups across four years of B.Tech in Computer Science and Engineering.

## Project Tagging Legend

* `[major-proj]` — Final-year major project work
* `[industrial]` — Industry / research internship deliverables
* `[mini]` — College mini-project work
* `[aca]` — Academic / coursework and curriculum-aligned reports
* `[others]` — Additional technical notes, supplementary write-ups, or standalone reports in the repository

## Repository Index & Tagged Projects

| Folder | Project / Report | Tags | Summary |
| :--- | :--- | :--- | :--- |
| `Final Year Project Phase I (TinyML based intrusion detection in SDN-Iot)/` | **Four-Tier EdgeAI-SDN: TinyML DDoS Detection and Mitigation** | `[major-proj]` `[aca]` | TinyML (`emlearn` quantized Decision Trees compiled into `dt_model.h`, under 15 KB) for edge DDoS detection and mitigation on a Mininet, Open vSwitch, and Ryu OpenFlow 1.3 SDN testbed with an operator GUI (`:5000`) and `dataflow.json` logging. |
| `Industrial Internship(DPO Gating Policy)/` | **Temporal Window Selection via Direct Preference Optimization (DPO)** | `[industrial]` `[aca]` | Research and engineering work at Kaliber.ai (Technology Innovation Hub, IIT Guwahati) using a ~1M-parameter DPO Transformer gating policy over frozen DINOv2-Small window embeddings to selectively trigger RF-DETR-Nano, alongside stereo calibration and lightweight ViT studies. |
| `Mini Project( ERP System)/` | **Smart-Class-Tracker (AI-Driven Educational ERP)** | `[mini]` `[aca]` | Full-stack educational ERP built with Next.js (App Router), React 19, Tailwind CSS 4, Prisma ORM, MongoDB Atlas, and Groq AI featuring role-based Admin, Teacher, and Student portals, at-risk student analytics, and Zod/JWT security. |
| `Summer Internship(E-Waste Detector)/` | **Automated E-Waste Detection and Recognition System** | `[industrial]` `[aca]` | Object detection and classification pipeline fine-tuned on YOLOv8n across 8 e-waste categories using 2,400+ augmented images (~66.9% mAP@0.5), paired with a FastAPI inference backend and interactive dashboard. |

## Tagged Directory Breakdown

### `[major-proj]` Major Project
* `Final Year Project Phase I (TinyML based intrusion detection in SDN-Iot)/` — Edge TinyML anomaly detection (`max_depth = 4` Decision Tree in C) integrated with an OpenFlow 1.3 SDN controller (`Ryu`), Mininet/OVS testbed, and operator GUI (`:5000`).

### `[industrial]` Industrial & Research Internships
* `Industrial Internship(DPO Gating Policy)/` — Dynamic temporal window selection via DPO (`DINOv2-Small` + ~1M-param gate + `RF-DETR-Nano` evaluated on EPFL IXMAS) from the internship at Kaliber.ai (IIT Guwahati Technology Innovation Hub).
* `Summer Internship(E-Waste Detector)/` — Fine-tuned `YOLOv8n` e-waste detector with a `FastAPI` backend and dashboard.

### `[mini]` Mini Projects
* `Mini Project( ERP System)/` — `Smart-Class-Tracker` full-stack academic ERP and learning assistant (`Next.js`, `React 19`, `Tailwind CSS 4`, `Prisma`, `MongoDB Atlas`, `Groq AI`).

### `[aca]` Academic & `[others]` Additional Entries
* All four documented folders above serve as `[aca]` B.Tech documentation artifacts.
* `[others]` — Use this tag for any additional standalone reports, lab write-ups, or extra folders added to the repository over time.

## Repository Layout

```text
├── Final Year Project Phase I (TinyML based intrusion detection in SDN-Iot)/
│   └── README.md
├── Industrial Internship(DPO Gating Policy)/
│   └── README.md
├── Mini Project( ERP System)/
│   └── README.md
├── Summer Internship(E-Waste Detector)/
│   └── README.md
└── README.md
```

## License

Add your repository license details here (for example, MIT, Apache-2.0, or academic/educational use).
