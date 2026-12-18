<div align="center">

# 🖐️ OpenPalm Blueheaven 1

### Hands-free classroom controls

Control presentation slides, a classroom timer, and video playback with simple hand gestures.

![Status](https://img.shields.io/badge/status-prototype-blue)
![Platform](https://img.shields.io/badge/platform-Raspberry%20Pi%205-red)
![Processing](https://img.shields.io/badge/video-processed%20locally-brightgreen)

</div>

---

## ✨ What is OpenPalm?

**OpenPalm Blueheaven 1** is a gesture-recognition project for classroom presentations. A Logitech webcam captures hand movements, and MediaPipe recognizes gestures so they can be connected to classroom controls.

> **Current status:** The webcam and basic gesture recognition work. PowerPoint, timer, and video controls are planned—not yet complete.

## 🎯 Planned controls

| Gesture | Classroom action | Status |
|---|---|---|
| 👍 Thumbs up | Next slide | 🔧 Planned |
| ✌️ Victory sign | Previous slide | 🔧 Planned |
| ✋ Open palm | Pause or resume video | 🔧 Planned |
| ☝️ Pointing up | Start or reset timer | 🔧 Planned |

*The final gesture mapping may change during testing.*

## 🔄 How it works

```mermaid
flowchart LR
    A[📷 Logitech webcam] --> B[🖐️ MediaPipe gesture recognition]
    B --> C[🖥️ Gesture label in terminal]
    C --> D[🎛️ Control mapping]
    D --> E[📊 Slides]
    D --> F[⏱️ Timer]
    D --> G[▶️ Video playback]
