<div align="center">

<img src="./assets/readme_banner.png" alt="SafeGuard AI — Monochrome Architectural Hero Banner" width="100%" />

<br />
<br />

### Multi-Stage Computer Vision & IoT-Integrated Real-Time Fall Detection and Safety Monitoring System

*An edge-first, privacy-by-design safety platform combining 3-tier AI fall detection, an offline 3D room digital twin, optional 0-Lux LiDAR night vision, a custom wireless ESP32 desktop pod, and two-way caregiver rescue.*

<p>
  <img src="https://img.shields.io/badge/Status-Work%20in%20Progress-F4F4F5?style=flat-square&labelColor=0B0D10" alt="Status: Work in Progress" />
  <img src="https://img.shields.io/badge/Python-3.9%2B-181B20?style=flat-square&labelColor=0B0D10&logo=python&logoColor=white" alt="Python 3.9+" />
  <img src="https://img.shields.io/badge/FastAPI-Backend-181B20?style=flat-square&labelColor=0B0D10&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/PyTorch-BiLSTM-181B20?style=flat-square&labelColor=0B0D10&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/Pose-YOLOv8%20%26%20MediaPipe-181B20?style=flat-square&labelColor=0B0D10" alt="YOLOv8 & MediaPipe" />
  <img src="https://img.shields.io/badge/Three.js-Offline%203D-181B20?style=flat-square&labelColor=0B0D10&logo=threedotjs&logoColor=white" alt="Three.js" />
  <img src="https://img.shields.io/badge/ESP32-24GHz%20Radar-181B20?style=flat-square&labelColor=0B0D10&logo=espressif&logoColor=white" alt="ESP32 + 24GHz Radar" />
  <img src="https://img.shields.io/badge/macOS-Apple%20Silicon-181B20?style=flat-square&labelColor=0B0D10&logo=apple&logoColor=white" alt="macOS Apple Silicon" />
</p>

<p>
  <strong>English</strong> &nbsp;/&nbsp; <a href="./README.vi.md">Tiếng Việt</a>
</p>

<p>
  <a href="#overview">Overview</a> &nbsp;·&nbsp;
  <a href="#system-architecture">Architecture</a> &nbsp;·&nbsp;
  <a href="#core-features">Core Features</a> &nbsp;·&nbsp;
  <a href="#hardware-showcase">Hardware Pod</a> &nbsp;·&nbsp;
  <a href="#tech-stack">Tech Stack</a> &nbsp;·&nbsp;
  <a href="#roadmap">Roadmap</a> &nbsp;·&nbsp;
  <a href="#quick-start">Quick Start</a>
</p>

</div>

---

> [!NOTE]
> **Work in Progress (Academic Preview):** This repository hosts an active **Advanced Major Project** (*Đồ án Chuyên ngành Nâng cao*). At this stage, the initial public commit publishes the **system overview, full-stack architecture, CAD enclosure renders, and development roadmap** for academic review. The local prototype source code (`CODE/`), multi-dataset `FallBiLSTM` training results, and formal ablation benchmarks are being finalized and will be published incrementally.

---

## Overview

Falls are one of the leading causes of severe injury among elderly individuals and patients living alone — especially when the person loses consciousness or cannot call for help during the critical response window. Existing monitoring solutions still face three major bottlenecks:

| Challenge | Why Current Approaches Fall Short | How SafeGuard AI Addresses It |
| :--- | :--- | :--- |
| **Wearable Non-Compliance** | Smartwatches and accelerometer pendants are frequently forgotten, uncharged, or removed indoors. | **Contactless ambient sensing** combining room vision, 24 GHz mmWave presence radar, and bedside voice interaction. |
| **False-Alarm Fatigue** | Single-stage RGB cameras using static thresholds frequently misfire on fast sitting, bending, exercise, lying on beds/sofas, camera tilt changes, or occlusion. | **3-tier filtering pipeline** (normalized biomechanics → temporal `Bi-LSTM + Attention` → fail-safe async VLM verification) plus polygonal **Safe Zones**. |
| **Privacy & One-Way Alerts** | Continuous cloud video streaming raises privacy concerns, bathrooms remain unmonitored blind spots, and one-way alerts offer no local reassurance or cancellation. | **Local-first Edge processing**, no cameras in restrooms (doorway timeout + planned 60 GHz radar), on-site **I'M OK / SOS** buttons, and **two-way Zalo/Telegram rescue with live Vietnamese TTS**. |

### Four Architectural Pillars

1. **Multi-Stage Fall Detection (3 Tiers):** Distance-invariant biomechanical features & 4-stage state machine → lightweight temporal `FallBiLSTM + Attention` → asynchronous, fail-safe Vision-Language Model (VLM) context verification.
2. **Offline 3D Digital Twin & Camera Calibration:** Interactive room simulation in Three.js with geometry-aware biomechanical threshold recommendations, Auto-Follow Digital PTZ, and optional 0-Lux LiDAR Night Mode.
3. **Wireless Companion Hardware (`SafeGuard Desktop Pod`):** Custom 3D-printed 15° angled bedside station powered by `ESP32`, featuring a `0.96"` OLED, 3 status LEDs, backup buzzer, 3W I2S Vietnamese voice speaker, 24 GHz presence/breathing radar, and large tactile `I'M OK` / `SOS` keys.
4. **Two-Way Caregiver Rescue & Evidence:** Rolling ring-buffer records ~6.5s forensic clips (3.5s pre-fall + 3.0s post-fall) into SQLite; caregivers can acknowledge, cancel, request snapshots, or speak directly into the room via Zalo/Telegram.

---

## System Architecture

```mermaid
flowchart TB
    subgraph INPUT["Sensing & Edge Inputs"]
        CAM["RGB Camera / ESP32-CAM / RTSP / MP4"]
        LIDAR["iPhone 15 Pro LiDAR<br/>(Record3D USB, Optional)"]
        POD_IN["SafeGuard Desktop Pod<br/>(ESP32 + 24GHz Radar + I'M OK / SOS)"]
    end

    subgraph EDGE["Edge AI Server (FastAPI + Python — Local Processing)"]
        T1["Tier 1: Dual Pose Engine<br/>(YOLOv8n-pose / MediaPipe Pose)<br/>5 Biomechanical Features + EMA + Visibility Gate<br/>Safe / Intrusion Zones + 4-Stage FSM"]
        T2["Tier 2: Temporal Deep Learning<br/>(FallBiLSTM + Attention, 30 frames × 44D)<br/>NORMAL / ADL / FALL (~500 KB, <1.5 ms)"]
        FUSION["Sensor Fusion & Evidence Engine<br/>(Camera + Radar + 0-Lux LiDAR Night Mode)<br/>6.5s Ring-Buffer MP4 + SQLite Event Log"]
        T1 --> T2 --> FUSION
    end

    subgraph CLOUD["Tier 3: Cloud Verifier (Async & Fail-Safe)"]
        VLM["Vision-Language Model<br/>(Gemini / OpenAI-Compatible API)<br/>Context Check on Suspect Events Only"]
    end

    subgraph UI["Frontend & Native Desktop"]
        WEB["Obsidian Spatial Web Console<br/>(Live HUD + Telemetry Curves + FSM)"]
        TWIN["Offline 3D Room Digital Twin<br/>(Three.js + Geometry Advisor + Point Cloud)"]
        MAC["macOS Native App<br/>(pywebview / WKWebView / .dmg)"]
    end

    subgraph RESCUE["Two-Way Rescue & On-Site Response"]
        BOT["Zalo Caregiver Bot & Telegram<br/>(Alerts + Clip + OK / HUY / ANH / ALO)"]
        POD_OUT["Desktop Pod Output<br/>(OLED + 3-LED + Buzzer + 3W I2S TTS)"]
    end

    CAM --> T1
    LIDAR --> FUSION
    POD_IN <-->|"Wi-Fi HTTP / USB Serial"| FUSION
    FUSION -.->|"4.5s Clip or 3×2 Grid (Fail-Safe)"| VLM
    VLM -.->|"Verdict + Auto-Cancel"| FUSION
    FUSION -->|"MJPEG + REST + WS /ws/pointcloud"| WEB
    FUSION --> TWIN
    WEB --- MAC
    FUSION <--> BOT
    FUSION --> POD_OUT
```

---

## Core Features

### 1. Three-Tier Multi-Stage AI Fall Detection Engine

- **Tier 1 — Biomechanical & Spatial Filtering:**
  - Hot-swappable **Dual Pose Engine**: `YOLOv8n-pose` (multi-person ID tracking, MPS GPU / CPU) and `MediaPipe Pose` (CPU-efficient single-subject monitoring), paired with a live FPS & latency benchmark widget.
  - **Five distance-invariant biomechanical features** normalized by reference body height: hip drop velocity ($V_{\text{hip}}$), head drop velocity ($V_{\text{head}}$), torso tilt angle ($\theta_{\text{torso}}$), bounding-box aspect ratio ($W/H$), and hip-to-ankle geometry.
  - Stabilized with **EMA smoothing** and a joint **Visibility Gate** to suppress noisy detections during partial occlusion.
  - Interactive polygon drawing for **Safe Zones** (beds/sofas to ignore normal resting) and **Intrusion ROIs** (security perimeter monitoring with configurable dwell time).
  - Deterministic **4-Stage Escalation State Machine:** `SAFE` → `IMPACT_CHECK` (1.5s immobility verification) → `WARNING_COUNTDOWN` (10s spoken/visual grace window to cancel false alarms) → `CRITICAL_ALARM` (latched alarm until caregiver acknowledgment).
- **Tier 2 — Temporal Deep Learning (`FallBiLSTM + Attention`):**
  - Extracts a **44-dimensional vector per frame** (13 canonical hip-centered joints × 3 + 5 kinematic features) over a sliding window of **30 frames** (~1 second).
  - Compact **2-layer Bidirectional LSTM with Temporal Attention Pooling** (~500 KB checkpoint, `<1.5 ms` local inference), classifying `NORMAL`, `ADL`, and `FALL`.
  - Augmentation strategy includes *Horizontal Mirror Flip* and *Random Keypoint Dropout (15–30%)* to stay resilient when lower-body joints are occluded by furniture.
  - *Note:* Pipeline architecture and inference integration are verified locally; full-scale training and evaluation across public fall datasets are currently in progress.
- **Tier 3 — Asynchronous Fail-Safe VLM Verification:**
  - Privacy-preserving: **no continuous video is sent to the cloud**. Invoked asynchronously *only* when Tiers 1–2 flag a suspect fall event.
  - Sends a compact **~4.5s MP4 clip** or **3×2 chronological filmstrip** alongside biomechanical metrics to **Google Gemini** or any **OpenAI-compatible vision endpoint** (e.g., Groq/OpenRouter) to distinguish hard-floor impacts from controlled sitting, bending, exercise, or bed rest.
  - **100% Fail-Safe:** Automatically operates strictly on Tiers 1–2 if offline or when API quotas are unavailable.

### 2. Offline 3D Digital Twin, Camera Geometry & 0-Lux LiDAR Night Mode

- **Offline Three.js 3D Room Configurator:** Define real room dimensions ($L \times W \times H$), drag virtual camera placement ($X, Y, Z$) directly inside the 3D scene, adjust `pitch / yaw / FOV`, or apply *Desktop* and *High-Wall* presets.
- **Camera Geometry Threshold Advisor (`POST /api/camera_geometry/suggest`):** First-order pinhole approximation computes viewing elevation and suggests adjusted thresholds ($V_{\text{hip}}$, $V_{\text{head}}$, torso angle, $W/H$, visibility gate). Steep overhead angles (`>70°`) surface non-recommended warnings; settings apply only after explicit user confirmation.
- **Auto-Follow Digital PTZ:** Smoothly crops and tracks the monitored person (*Center Stage* digital zoom) to maintain visibility in wide rooms.
- **Optional iPhone 15 Pro LiDAR & 0-Lux Night Vision:** Streams real-time depth point clouds over WebSocket (`/ws/pointcloud`) via Record3D USB, with hysteresis-controlled **Auto / Manual Night Mode** rendering clean pure-LiDAR silhouettes and geometric person detection in complete darkness (0 lux).

### 3. Wireless IoT Hardware — SafeGuard Desktop Pod

- **Custom Ergonomic Enclosure:** 15° angled bedside housing modeled parametrically in CAD with watertight `.STL` / `.STEP` files ready for FDM 3D printing (zero-support base + two-color tactile keycaps).
- **Hardware Architecture:** `ESP32 DevKit V1` (30-pin) + `OLED 0.96" I2C (SSD1306)` + 3 status LEDs (Green / Yellow / Red) + backup active buzzer + `MAX98357A` I2S amplifier & `3W 4Ω` speaker + `HLK-LD2410C` 24 GHz mmWave presence/breathing radar + oversized `Ø16mm` tactile buttons (**`I'M OK`** & **`SOS / Reset`**) + optional front/detached `ESP32-CAM` (OV2640).
- **Flexible Deployment:** Keep the Desktop Pod on a bedside nightstand (`0.6–1.0 m`) within easy reach for button access and clear audio, while optionally mounting the camera high in a wall corner (`2.0–2.3 m`) to minimize occlusion.
- **Zero-Reprogram Wi-Fi Provisioning:** Update Wi-Fi / hotspot credentials straight from the app UI over USB (`POST /api/pod/wifi_provision`), persisted in ESP32 Flash (`Preferences`) with IP readout on the OLED screen.
- **Privacy-by-Design Bathroom Strategy:** **No cameras are installed inside bathrooms** (protecting dignity and preventing lens fogging). The doorway is monitored indirectly via a configurable **WC Timeout**, with future expansion planned for a standalone 60 GHz ceiling radar node and low-height (`30–50 cm`) SOS button.

### 4. Two-Way Caregiver Rescue & Forensic Evidence

- **Rolling Ring-Buffer Evidence:** Automatically stitches **3.5s pre-fall + 3.0s post-fall** into a ~6.5s `.mp4` clip with snapshot, persisted in **SQLite** with one-click **CSV export**.
- **Zalo Caregiver Bot (Two-Way) & Telegram:** Sends incident alerts, media evidence, and radar status directly to family members or caregivers, supporting interactive remote commands:
  - `1` / `OK` — Acknowledge rescue and silence the room alarm.
  - `0` / `HUY` — Cancel a false alarm and reset the system to `SAFE`.
  - `ANH` — Request an instant room snapshot along with current sensor status.
  - `ALO <message>` — Convert text to Vietnamese speech and **broadcast live through the 3W bedside speaker**.

### 5. Obsidian Spatial Web Console, Native macOS App & Automated Tests

- **Obsidian Spatial UI (Dark & Light Themes):** Engineered around a matte dot-grid workspace featuring real-time telemetry oscilloscope curves (`15s / 60s / 5m`), multi-person tracking table, live AI benchmark panel, and an interactive **ESP32 Digital Twin** (mirrored OLED, LEDs, buzzer, and GPIO status).
- **Native macOS Desktop Packaging:** Bundled as a standalone Apple Silicon application using `pywebview` (`WKWebView`) with a splash screen and `.dmg` build script (`CODE/build_dmg.sh`).
- **Automated Verification:** Includes a 9-module `pytest` suite covering the fall algorithm, BiLSTM pipeline, camera geometry, VLM verifier, LiDAR 3D / Night Mode, Zalo/Pod integration, UI live-view/theme contracts, and performance optimizations.

---

## Hardware Showcase

Below are studio and exploded assembly CAD renders of the custom **SafeGuard Desktop Pod** enclosure *(physical 3D printing, wiring, and field testing are currently in progress)*.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./assets/enclosure_studio.png" alt="SafeGuard Desktop Pod Studio Render" width="100%" />
      <br />
      <sub><strong>Studio Exterior Render</strong> — 15° angled bedside profile, OLED window, 3 status LEDs, front camera bay, and tactile Ø16mm <code>I'M OK</code> / <code>SOS</code> keys.</sub>
    </td>
    <td align="center" width="50%">
      <img src="./assets/enclosure_exploded.png" alt="SafeGuard Desktop Pod Exploded CAD Assembly" width="100%" />
      <br />
      <sub><strong>Internal Exploded Assembly</strong> — Watertight top/base shells, <code>ESP32 DevKit</code> mount, <code>MAX98357A</code> + 3W speaker cavity, and 24 GHz radar clearance.</sub>
    </td>
  </tr>
</table>

> [!TIP]
> **Live UI & Demo Previews Coming Soon:** Screenshots and recorded demo clips of the **Obsidian Spatial Web Console**, **Three.js 3D Room Digital Twin**, **0-Lux LiDAR Night Mode**, and **real-world fall tests** will be added here as the project progresses toward its public source release.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **AI & Deep Learning** | `PyTorch` (`FallBiLSTM + Temporal Attention`), `YOLOv8n-pose` (`Ultralytics`), `MediaPipe Pose`, Cloud VLM (`Gemini API` / `OpenAI-compatible`) |
| **Computer Vision & Depth** | `OpenCV`, `NumPy`, normalized biomechanical heuristics, `EMA` smoothing, `iPhone 15 Pro LiDAR` (`Record3D USB`), 0-Lux Pure-LiDAR Night Vision |
| **3D & Spatial UI** | `Three.js` (offline bundled), first-order pinhole camera geometry, real-time WebSocket point cloud viewer |
| **Backend & Real-Time API** | `Python 3.9+`, `FastAPI`, `Uvicorn`, `Pydantic`, `WebSockets`, `MJPEG` streaming, `SQLite` |
| **Frontend & Desktop** | HTML5 / CSS3 (*Obsidian Spatial Design System*), Vanilla ES Modules, HTML5 Canvas oscilloscope, `pywebview` (`WKWebView` macOS `.dmg`) |
| **Embedded & IoT** | `ESP32 DevKit V1`, `ESP32-CAM (OV2640)`, `HLK-LD2410C` 24 GHz mmWave Radar, `MAX98357A` I2S + 3W speaker, `SSD1306` OLED, `pyserial`, HTTP Wi-Fi, `Preferences` Flash |
| **Caregiver Integrations** | `Zalo Bot Platform` (2-way commands & live TTS), `Telegram Bot API`, Vietnamese TTS |
| **Mechanical CAD & Testing** | Parametric Python CAD (`.STEP` / watertight `.STL` / `.blend`), `pytest` (9 test modules) |

---

## Architecture Details (Upcoming Source Layout)

<details>
<summary><strong>Key REST & WebSocket Endpoints</strong></summary>

| Method | Endpoint | Purpose |
| :---: | :--- | :--- |
| `GET` | `/api/health` | Service readiness & health check |
| `GET` | `/api/telemetry` | Real-time KPI, kinematics, FSM stage, person table, benchmark & ESP32 twin state |
| `GET / POST` | `/api/config` | Read or update thresholds, zones, camera pose, VLM, Zalo, Telegram & LiDAR config |
| `POST` | `/api/camera_geometry/suggest` | Compute elevation-aware biomechanical threshold recommendations from 3D camera pose |
| `POST` | `/api/action/{action_name}` | Trigger monitoring, cancel false alarm, acknowledge rescue, or manual SOS |
| `POST` | `/api/vlm/analyze` · `/api/vlm/test` | Trigger contextual VLM verification or test API connectivity |
| `POST` | `/api/pod/speak` · `/api/pod/wifi_provision` | Send live Vietnamese TTS audio or provision Wi-Fi credentials to the Desktop Pod |
| `POST` | `/api/zalo/test` · `/api/zalo/discover_chat` | Verify Zalo Caregiver Bot & auto-capture caregiver Chat ID |
| `POST` | `/api/telegram_test` | Verify Telegram Bot notification delivery |
| `GET / DELETE` | `/api/events` · `/api/events/export.csv` | Query, clear, or export SQLite incident logs and evidence metadata |
| `GET` | `/api/video_feed` · `/api/frame.jpg` | Live MJPEG stream & single JPEG snapshot |
| `GET` | `/api/lidar/devices` | Enumerate connected LiDAR depth capture devices |
| `WS` | `/ws/pointcloud` | Real-time 3D LiDAR point cloud stream to the Three.js viewport |

</details>

<details>
<summary><strong>Planned Repository Structure (Local Prototype Snapshot)</strong></summary>

```text
.
├── assets/                          # Public README renders & visual assets (staged now)
│   ├── enclosure_studio.png
│   └── enclosure_exploded.png
├── CODE/                            # Full-stack application (to be pushed in upcoming milestones)
│   ├── app.py / desktop_app.py      # Web server entry & native macOS WKWebView launcher
│   ├── server.py / config.py        # FastAPI REST/WS server & SystemConfig manager
│   ├── core/                        # AI & geometry kernels (pose, tracker, FSM, BiLSTM, LiDAR, zones)
│   ├── services/                    # Evidence ring-buffer, VLM, Zalo, Telegram, TTS, ESP32 bridge
│   ├── training/                    # FallBiLSTM architecture & Colab T4 training notebook
│   ├── web/                         # Obsidian Spatial UI & offline Three.js 3D Digital Twin
│   ├── hardware/                    # ESP32 firmware, ESP32-CAM sketch, wiring guide & 3D CAD/STL
│   ├── tests/                       # 9 automated pytest verification suites
│   ├── build_dmg.sh                 # macOS Apple Silicon .dmg packager
│   └── requirements.txt
├── Training/                        # Model training artifacts & evaluation reports (WIP)
├── README.md                        # English overview (Primary)
└── README.vi.md                     # Vietnamese overview (Companion)
```

</details>

---

## Roadmap

| Phase | Milestone | Status | Key Deliverables |
| :---: | :--- | :---: | :--- |
| **0** | **Core Software & CAD Prototype** | 🟡 *Built Locally* | Dual Pose Engine, 4-stage FSM, `FallBiLSTM` pipeline, VLM verifier, 3D Digital Twin, Zalo/Telegram bot, ESP32 firmware, CAD/STL enclosure, 9 `pytest` modules *(pending public push)*. |
| **1** | **Multi-Dataset `FallBiLSTM` Training** | 🚧 *In Progress* | Standardized training on **UR Fall**, **Le2i**, **CAUCAFall**, and custom recordings using strict **video-level splits** to prevent data leakage. |
| **2** | **Hardware Assembly & Sensor Fusion** | 🚧 *In Progress* | 3D printing & assembling `SafeGuard Desktop Pod`; real-time Camera + 24 GHz Radar fusion inside the FSM and 3D viewport. |
| **3** | **Ablation Study & Benchmarking** | 📋 *Planned* | Quantitative comparison of *Tier 1* vs. *Tier 1+2* vs. *Tier 1+2+3* (Precision, Recall, F1, False Alarm Rate, latency, occlusion & low-light trials). |
| **4** | **Public Release & Thesis Defense** | 📋 *Planned* | Incremental source code release, live demo videos, complete technical documentation, thesis report, and defense slides. |

---

## Quick Start

> [!IMPORTANT]
> **Source code release pending:** The commands below document the exact setup workflow for the local prototype and will work out-of-the-box once `CODE/` is pushed to this repository.

```bash
# 1. Clone the repository
git clone https://github.com/juakev1n/Multi-Stage-Computer-Vision-and-IoT-Integrated-Real-Time-Fall-Detection-and-Safety-Monitoring-System.git
cd Multi-Stage-Computer-Vision-and-IoT-Integrated-Real-Time-Fall-Detection-and-Safety-Monitoring-System/CODE

# 2. Create a virtual environment and install dependencies
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# 3a. Run the Web Console (open http://localhost:8000)
python app.py

# 3b. Or launch the Native macOS Desktop App (WKWebView)
python desktop_app.py

# 4. Run the automated verification suite
pytest
```

For ESP32 wiring, 3D printing slicer profiles, firmware flashing, and Zalo Bot onboarding, refer to `CODE/hardware/WIRING_AND_FLASHING.md` (included with the upcoming source release).

---

## Academic Information

| Field | Details |
| :--- | :--- |
| **Project Title** | Multi-Stage Computer Vision & IoT-Integrated Real-Time Fall Detection and Safety Monitoring System (**SafeGuard AI**) |
| **Course** | Advanced Major Project (*Đồ án Chuyên ngành Nâng cao*) |
| **Author** | Van Thanh Vo ([@juakev1n](https://github.com/juakev1n)) |
| **Student ID** | `42200264` |
| **University** | Ton Duc Thang University |
| **Advisor** | Huynh Thanh Thien, Ph.D. |
| **Repository** | [github.com/juakev1n/Multi-Stage-Computer-Vision-and-IoT-Integrated-Real-Time-Fall-Detection-and-Safety-Monitoring-System](https://github.com/juakev1n/Multi-Stage-Computer-Vision-and-IoT-Integrated-Real-Time-Fall-Detection-and-Safety-Monitoring-System) |

<div align="center">
  <sub>Built with focus on reliability, privacy-by-design, and practical human-centered safety engineering.</sub>
</div>
