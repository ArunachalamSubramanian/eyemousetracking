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
```

---

### 🛠️ Tech Stack

- **Language:** Python
- **Computer Vision:** OpenCV (`opencv-python`), NumPy
- **Landmark & Input Automation:** MediaPipe / PyAutoGUI *(adjust to match your `requirements.txt`)*

---

### 🚀 Getting Started

#### 1. Clone the Repository
```bash
git clone [https://github.com/ArunachalamSubramanian/eyemousetracking.git](https://github.com/ArunachalamSubramanian/eyemousetracking.git)
cd eyemousetracking
```

#### 2. Install Dependencies
```bash
pip install opencv-python numpy pyautogui mediapipe
```

#### 3. Run the Application
```bash
python main.py
```
> **Tip:** Ensure balanced front lighting and position your face roughly 45–60 cm from the webcam for stable landmark detection. Press `q` or `Esc` to exit the tracking window.

---

### 🔮 Roadmap

- [ ] Interactive 5-point screen calibration wizard for multi-monitor setups
- [ ] Dwell-time selection mode as an alternative to blink clicking
- [ ] Vertical/horizontal scroll gestures triggered by sustained upper/lower gaze

---

### 👨‍💻 Author

**Arunachalam Subramanian**  
B.E. Computer Science and Engineering (AI & ML) — Jerusalem College of Engineering, Chennai  
[![GitHub](https://img.shields.io/badge/GitHub-ArunachalamSubramanian-181717?style=flat-square&logo=github)](https://github.com/ArunachalamSubramanian)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-ArunachalamSubramanian-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/ArunachalamSubramanian)
