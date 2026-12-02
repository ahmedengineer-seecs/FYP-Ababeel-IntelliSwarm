<div align="center">

# 🦅 Ababeel – IntelliSwarm

### An AI-Driven VTOL Swarming Drone Network

Final Year Project · BEE · NUST SEECS, Islamabad · 2026

![PX4](https://img.shields.io/badge/PX4-Pixhawk_4-1f2d5a?style=flat-square)
![ESP32](https://img.shields.io/badge/ESP32-ESP--NOW-E7352C?style=flat-square&logo=espressif&logoColor=white)
![YOLOv8n](https://img.shields.io/badge/YOLOv8n-Edge_AI-00FFFF?style=flat-square)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi_4-A22846?style=flat-square&logo=raspberrypi&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![MAVLink](https://img.shields.io/badge/MAVLink-pymavlink-blue?style=flat-square)

</div>

---

## 🎥 Demo Video

> 📺 **[Watch the project demo]((https://drive.google.com/file/d/14eiwL2SGwJvmuHE9tH3cVEZ9ivPT8v9L/view?usp=sharing))**

*(Replace the link above with your YouTube / Google Drive link.)*

<div align="center">

![Ababeel IntelliSwarm Poster](media/poster.png)

</div>

---

## 📌 Overview

Commercial autonomous VTOL drones are expensive, hard to repair, and depend on cloud inference and proprietary telemetry hardware, which makes them unsuitable for low-cost swarm surveillance and search-and-rescue in communication-denied environments.

**Ababeel – IntelliSwarm** is a field-repairable, **3D-printed fixed-wing VTOL** that runs **AI object detection on board** and coordinates as a **leader–follower swarm** using open-source, low-cost hardware, with a **custom ESP32 telemetry network** replacing commercial radios.

## 🎯 Objectives

- Build a 3D-printed (PLA) fixed-wing VTOL airframe
- Run real-time aerial detection at the edge on a Raspberry Pi 4
- Replace commercial telemetry with a low-cost ESP32 ESP-NOW network (AES-encrypted)
- Coordinate a multi-drone swarm in a leader–follower formation
- Demonstrate end-to-end autonomy without depending on a cloud or ground link

## ✨ Key Features

| Feature | Detail |
|---|---|
| Airframe | 3D-printed PLA fixed-wing VTOL (quadplane with a pusher propeller), designed in Fusion 360 |
| Flight controller | Pixhawk 4 running PX4 (QuadPlane VTOL configuration) |
| Edge AI | YOLOv8n exported to NCNN on a Raspberry Pi 4 (8 GB), about 6–7 FPS |
| Swarm telemetry | ESP32 per drone, MAVLink over UART, broadcast on 2.4 GHz ESP-NOW with AES |
| Swarm control | `mav.py` (pymavlink) sends `SET_POSITION_TARGET_GLOBAL_INT` to hold a 5 m formation |
| Ground station | QGroundControl for live monitoring of all drones |
| Payload / thrust | 4 kg payload, 12 kg total thrust capability |

## 🏗️ System Architecture

```
 Transmitter ──► Receiver
                    │
              ┌─────▼─────┐   ESP-NOW (2.4 GHz, AES)   ┌──────────────┐
              │ ESP32     │◄──────────────────────────►│ Follower 1   │
              │ MASTER    │                            │ ESP32 + PX4  │
              └─────┬─────┘                            └──────────────┘
          UART/MAVLink│                                 ┌──────────────┐
              ┌─────▼──────┐                            │ Follower 2   │
              │ Pixhawk 4  │                            │ ESP32 + PX4  │
              │ (PX4)      │                            └──────────────┘
              └─────┬──────┘
                    │
              ┌─────▼──────────┐
              │ Raspberry Pi 4 │──► YOLOv8n (NCNN) ──► detections
              └────────────────┘

 Ground laptop: ESP32 receiver + mav.py + QGroundControl
```

### Mission workflow
1. Upload mission waypoints
2. Autonomous AI patrol
3. Target acquisition
4. Loiter and verify, awaiting a human operator decision (green/red signal)

## 🧠 AI Model

| Item | Value |
|---|---|
| Model | YOLOv8n (about 3.0 M parameters) |
| Dataset | VisDrone-2019, merged with the Stanford Drone Dataset for better person detection |
| Export | NCNN (about 5.4 MB) |
| Device | Raspberry Pi 4 (8 GB), about 120–150 ms/frame (6–7 FPS) |
| Preprocessing | 480×480 input, NMS (conf 0.25, IoU 0.45) |

**Model comparison** (VisDrone validation, edge settings):

| Model | mAP@0.5 | FPS on Pi 4 |
|---|---|---|
| MobileNetV2-SSD | 24.7% | 1–2 |
| EfficientDet-D0 | 30.1% | 2–3 |
| **YOLOv8n** | **35.4%** | **6–7** |

**Final YOLOv8n (merged dataset):** mAP@50 = 0.465 overall (person 0.461, car 0.724).

## 🐝 Swarm Communication

- Each drone's ESP32 reads MAVLink from its Pixhawk over UART and acts as a low-cost telemetry radio
- The leader (mothership) broadcasts GPS, heading and altitude over **ESP-NOW with AES**
- `mav.py` on the ground laptop reads the leader's position and sends position targets to the followers, keeping a **5 m** formation in GUIDED mode
- Developed and validated in **SITL** first (zero hardware cost, safe to test), then demonstrated with hardware and QGroundControl

## 📊 Results

| Metric | Result |
|---|---|
| Hover endurance | about 30 min (5200 mAh LiPo) |
| Waypoint accuracy | ±2 m RMS |
| Cruise range | about 200 km at 80 km/h (estimated) |
| Detection speed | 6–7 FPS on Raspberry Pi 4 |
| Swarm formation | 5 m spacing maintained |

## ⚠️ Limitations and Future Work

- Reduced accuracy on small objects from high altitude
- ESP-NOW range is limited (non-line-of-sight at 2.4 GHz)
- The swarm controller is currently centralized (`mav.py` on a laptop). A fully decentralized swarm is planned.
- Planned: high-gain antennas, lighter truss airframe, transformer-based detectors (RT-DETR), DeepSORT/ByteTrack target tracking, thermal camera, 4G/LTE BVLOS link, dynamic formations

## 📁 Repository Structure

```
FYP-Ababeel-IntelliSwarm/
├── README.md
├── docs/
│   ├── Final_Report.pdf
│   ├── FYP_Poster.pdf
│   └── Swarming_SITL_Slides.pptx
├── media/
│   └── poster.png
├── src/
│   ├── swarm/            # mav.py swarm controller
│   ├── esp32/            # ESP-NOW firmware (master + followers)
│   └── ai/               # YOLOv8n training / Raspberry Pi inference
└── hardware/             # CAD files (Fusion 360), wiring diagrams
```

## 🚀 Getting Started

```bash
git clone https://github.com/ahmedengineer-seecs/FYP-Ababeel-IntelliSwarm.git
cd FYP-Ababeel-IntelliSwarm

# Swarm controller (SITL)
pip install pymavlink
python src/swarm/mav.py
```

## 👥 Team

- Sudais Akbar Khan
- Muhammad Atif
- [Ahmed Hussain](https://github.com/ahmedengineer-seecs)

**Advisor:** Dr. Sadiq Amin · **Co-Advisor:** Dr. Salman Ghafoor
School of Electrical Engineering and Computer Science (SEECS), NUST, Islamabad

## 🙏 Acknowledgements

Thanks to the open-source communities behind YOLOv8, PyTorch, PX4/Pixhawk, ArduPilot/pymavlink and the VisDrone dataset, and to Ms. Suneela Zafar for guidance on swarm algorithm implementation.
