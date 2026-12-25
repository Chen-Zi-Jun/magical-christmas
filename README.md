# 🎄 Magical Christmas AR

**Magical Christmas AR** is an interactive, browser-based Augmented Reality (AR) experience that brings holiday cheer right to your screen. Using your device's webcam, you can interact with virtual 3D Christmas elements—like falling snow, glowing ornaments, and festive particles—using natural hand gestures in real time.

---

## ✨ Features & Functions

* **Real-Time Hand Tracking:** Detects and tracks your hand landmarks and finger movements directly through the webcam without requiring any special hardware or app downloads.
* **Interactive Festive Gestures:**
  * **Wave / Open Palm:** Generate swirling magic snow and sparkling dust.
  * **Pinch / Grab:** Interact with or summon 3D Christmas ornaments and gifts.
  * **Point:** Draw glowing light trails in the air.
* **Web-Based AR Experience:** Runs smoothly inside modern desktop and mobile web browsers with zero installation required.
* **Privacy-First Processing:** All computer vision and hand-tracking computations happen locally on your device—no video feed or personal data is ever sent to a server.

---

## 🛠️ Technologies Used

This project is built using modern web technologies:

* **HTML5 & CSS3:** Structure and responsive styling for the camera canvas and user interface overlay.
* **JavaScript (ES6+):** Core application logic, gesture recognition handling, animation loops, and DOM interaction.
* **Computer Vision & Hand Tracking:** Powered by **MediaPipe Hands** (or TensorFlow.js Handpose) to perform real-time, low-latency hand landmark detection directly in the browser.
* **WebRTC (`navigator.mediaDevices.getUserMedia`):** Accesses the user's webcam stream safely and smoothly.
* **3D Rendering / Graphics:** **Three.js / WebGL** (or HTML5 Canvas 2D) for rendering interactive 3D Christmas assets, lighting, and particle effects.

---

## 🚀 Getting Started

### Prerequisites
* A modern web browser (Chrome, Edge, Safari, or Firefox).
* A working webcam.
* A local development server (required by browsers for camera permissions).

### Local Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Chen-Zi-Jun/magical-christmas-ar.git
   cd magical-christmas-ar
   ```

2. **Run a local server:**
   You can use VS Code's **Live Server** extension, or run a quick local server using Python or Node.js:
   ```bash
   # Using Python 3
   python -m http.server 8000
   ```
   ```bash
   # Using Node.js (npx)
   npx serve .
   ```

3. **Open in your browser:**
   Navigate to `http://localhost:8000`, allow webcam access when prompted, and start enjoying the Magical Christmas AR experience!

---

## 🔒 Security & Privacy Notice

When contributing to or deploying this project, please strictly follow these guidelines:
* **No Sensitive Data:** Do **not** commit API keys, access tokens, `.env` files, or any personal information to the repository.
* **Use `.gitignore`:** Ensure local configuration files (e.g., `.env`, `config.local.js`) are listed in your `.gitignore` file.
* **Local Camera Processing:** Keep all camera frames processed strictly client-side in memory to protect user privacy.

---

## 📄 License

This project is licensed under the MIT License. Feel free to use, modify, and share it to spread some holiday magic!
