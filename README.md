# AlertX - Drowsiness Detection System 🚘⚠️

AlertX is an advanced, real-time web application designed to monitor driver alertness and prevent accidents caused by drowsiness. Utilizing machine learning-based computer vision, AlertX tracks facial landmarks to detect signs of fatigue, provides immediate voice alerts, and automatically routes the driver to the nearest safe resting location.

## 🌟 Key Features

### 1. Real-Time Biometric Telemetry
Captures continuous webcam feed and leverages the **MediaPipe Face Mesh** engine to calculate critical indicators:
- **EAR (Eye Aspect Ratio)**: Detects prolonged eye closures and blink rates.
- **MAR (Mouth Aspect Ratio)**: Detects yawning frequency.
- **Head Pitch Ratio**: Identifies head drops indicative of micro-sleeps.
- **PERCLOS**: Tracks the percentage of eye closure over time.

### 2. Interactive Voice Assistant & Alerts
When fatigue scores exceed safe thresholds, the system initiates a multi-tiered alert protocol:
- **Audio Alarm**: A high-contrast looping beep alarm to immediately wake the driver.
- **Interactive Voice Dialog**: The AI speaks to the driver (e.g., *"Hello. You seem tired. Would you like to take a short tea break?"*).
- **Speech Recognition**: The driver can respond verbally. If they say "Yes", the AI automatically routes them to the nearest rest stop.

### 3. Intelligent Map & Navigation
Powered by **Leaflet** and **React-Leaflet**:
- Tracks the user's live GPS coordinates.
- Queries nearby amenities (prioritizing Tea Shops and Rest Areas) when fatigue is detected.
- Calculates distance, provides an ETA, and renders a dynamic, animated route to the safe location.

### 4. Premium Sci-Fi User Interface
Designed with a high-tech, "wow" factor aesthetic:
- **Aesthetics**: Deep-space animated gradient backgrounds, glassmorphism panels, and glowing neon accents.
- **Webcam Panel**: Features a sci-fi scanning radar overlay and targeting reticles during tracking.
- **Data Visualization**: Real-time smooth-updating line charts mapping neural fatigue trends over the last 60 seconds.

## 🛠️ Technology Stack

- **Frontend**: React 19, Vite
- **Styling**: Tailwind CSS v4, custom CSS keyframe animations
- **Machine Learning**: MediaPipe Face Mesh API
- **Mapping**: Leaflet, React-Leaflet
- **Data Visualization**: Chart.js, React-Chartjs-2
- **Voice APIs**: Web Speech API (`SpeechRecognition` & `SpeechSynthesisUtterance`)
- **Backend**: FastAPI & MongoDB (optional integration for fleet management telemetry logging)

## 🔒 Security & Privacy
Facial tracking and biometric calculations are performed entirely **client-side** within the driver's browser. **No video feed or images are sent to an external server**, ensuring complete driver privacy and ultra-low latency processing, even with poor network connections.

## 💻 Local Setup Instructions

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Dharshini-narayanan/Drowsiness_Detection.git
   cd Drowsiness_Detection
   ```

2. **Start the Frontend UI:**
   Navigate into the frontend directory and install the dependencies:
   ```bash
   cd frontend
   npm install
   npm run dev
   ```

3. **Start the Backend (Optional):**
   If you want to test the telemetry logging:
   ```bash
   cd backend
   pip install -r requirements.txt
   uvicorn main:app --reload
   ```

4. Open your browser and navigate to the localhost URL provided by Vite (usually `http://localhost:5173`). Allow microphone and camera permissions when prompted.
