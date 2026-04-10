# Cat's Cradle — Laser Edition 🌟

Welcome to **Cat's Cradle — Laser Edition**! This is an interactive, browser-based augmented reality (AR) experience that brings the classic string game into the digital age using cutting-edge hand tracking and stunning visual effects.

## ✨ Features

- **Real-Time Hand Tracking**: Powered by [MediaPipe](https://google.github.io/mediapipe/solutions/hands), the application detects and tracks up to two hands locally in your browser with high precision.
- **Dynamic Laser Beams**: Glowing neon laser beams dynamically connect corresponding fingertips between your left and right hands.
- **Particle Explosions**: Touch your matching fingertips together to trigger beautiful, physics-based particle explosions.
- **Immersive Visuals**: Features high-performance HTML5 Canvas rendering, customizable laser colors, smooth glowing trails, and a mirrored camera background overlay for a seamless AR feel.
- **Responsive Design**: Automatically adjusts to your screen size for an optimal experience across different devices.

## 🛠 Features Under the Hood

- **Vanilla JavaScript**: Pure JS implementation without heavy framework bloat.
- **HTML5 Canvas**: Handles high frame-rate rendering of particles, glowing lines, and hand skeleton overlays.
- **MediaPipe Hands API**: State-of-the-art machine learning models directly injected via CDN for lightweight usage.

## 🚀 Getting Started

Since this project uses your device's camera via the `getUserMedia` API, it must be run on a secure origin (`localhost` or `https://`).

### Prerequisites
You will need a local web server to serve the HTML file. If you use VS Code, the **Live Server** extension is recommended. Alternatively, you can use Python or Node.js.

### Installation & Execution

1. Clone this repository:
   ```bash
   git clone https://github.com/VarunGovernor/Cats-cradle.git
   cd Cats-cradle
   ```

2. Start a local server:
   - **Using Python 3**:
     ```bash
     python -m http.server 8000
     ```
   - **Using Node.js (http-server)**:
     ```bash
     npx http-server
     ```

3. Open your browser and navigate to `http://localhost:8000/cats-cradle-5.html`.

4. **Grant Camera Permissions** when prompted. Hold up both hands and start playing!

## 📸 How to Play
1. Allow camera access.
2. Hold both of your hands in front of the camera.
3. Watch the tracking skeleton map to your fingers.
4. Move your hands apart to stretch the neon laser strings.
5. Touch your matching fingertips (e.g., left index to right index) to trigger colorful particle explosions!

## 🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/VarunGovernor/Cats-cradle/issues) if you want to contribute. 

## 📝 License
This project is open-source and available under the MIT License.
