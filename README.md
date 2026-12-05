<div align="center">

# 👁️ Eye Mouse Tracking System
### Real-Time Hands-Free Gaze-Based Cursor Control

![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer_Vision-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![Domain](https://img.shields.io/badge/Domain-Accessibility_%26_HCI-0284C7?style=for-the-badge)

*A real-time computer vision accessibility tool that translates webcam eye movements and blink gestures into smooth desktop cursor navigation and click actions—requiring zero specialized hardware.*

</div>

---

### 📌 Overview

Standard input peripherals pose significant barriers for users with motor disabilities or hands-free workflow requirements. The **Eye Mouse Tracking System** uses real-time facial and ocular feature detection to map a user's gaze directly to screen coordinates, enabling intuitive pointer control and blink-triggered clicking through a standard built-in webcam.

---

### ✨ Key Features

- **Real-Time Gaze Tracking:** Captures live webcam video and isolates eye landmarks/pupil coordinates at low latency using OpenCV.
- **Adaptive Screen Mapping:** Scales normalized eye-region movement to full desktop screen resolution with coordinate smoothing to reduce cursor jitter.
- **Blink-Triggered Click Actions:** Monitors eye aspect ratio / contour thresholds to distinguish natural blinks from intentional left and right click events.
- **Hardware-Free Accessibility:** Runs locally on standard CPU hardware without external infrared eye trackers or wearable sensors.

---

### ⚙️ System Pipeline

```text
┌───────────────────┐     ┌───────────────────────┐     ┌────────────────────────┐
│  Webcam Capture   │ ──▶ │  Face & Eye Detection │ ──▶ │  Landmark / Pupil ROI  │
│  (OpenCV Stream)  │     │  (Grayscale / Filter) │     │  Coordinate Extraction │
└───────────────────┘     └───────────────────────┘     └────────────────────────┘
                                                                     │
┌───────────────────┐     ┌───────────────────────┐                  ▼
│  OS Cursor Move   │ ◀── │  Coordinate Smoothing │ ◀── ┌────────────────────────┐
│  & Blink Clicks   │     │  & Screen Scaling     │     │  Gaze & Blink Analysis │
└───────────────────┘     └───────────────────────┘     └────────────────────────┘
