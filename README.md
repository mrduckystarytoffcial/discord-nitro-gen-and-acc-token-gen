# 👁️ GhostVision OS — Touchless Air-Gesture PC Controller

![Python](https://img.shields.io/badge/Python-3.9%2B-blue?style=for-the-badge&logo=python)
![Computer Vision](https://img.shields.io/badge/OpenCV-MediaPipe%20AI-emerald?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-0078D6?style=for-the-badge&logo=windows)
![License](https://img.shields.io/badge/License-MIT-cyan?style=for-the-badge)

**GhostVision OS** turns any standard webcam into a **Minority Report-style touchless air-gesture controller** for Windows. Using real-time 21-point 3D hand landmark tracking (OpenCV + Google MediaPipe), you can move your cursor, click, scroll web pages, and capture screenshots in mid-air without touching a mouse or keyboard.

Developed by **Rana Abdullah Javaid**.

---

## ✨ Features & Air Gestures
| Hand Gesture | PC Action | Description |
| :--- | :--- | :--- |
| ☝️ **Index Finger Up** | **Move Cursor** | Smoothly tracks your index fingertip across your full screen resolution |
| 🤏 **Pinch Index + Thumb** | **Left Click** | Triggers an instant left mouse click with visual HUD confirmation |
| 👌 **Pinch Middle + Thumb** | **Right Click** | Opens context menus anywhere on screen |
| ✌️ **Index + Middle Up** | **Smooth Scroll** | Raise hand to scroll up; lower hand to scroll down |
| 🖐️ **All 5 Fingers Open** | **Instant Screenshot** | Captures your full screen and saves a timestamped PNG |

---

## 🚀 Quick Start (No Git Required)

1. **Download the repository:**
   Click the green **`<> Code`** button above → **Download ZIP** and extract it to your Desktop.

2. **Open Command Prompt inside the extracted folder:**
   Click the folder's top address bar, type `cmd`, and press **Enter**.

3. **Install dependencies & launch GhostVision OS:**
   ```bash
   pip install -r requirements.txt && python ghost_vision.py
