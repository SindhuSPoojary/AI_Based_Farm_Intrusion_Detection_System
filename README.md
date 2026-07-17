# Farm Security System - Interview Guide

## Project Overview

This is an AI-powered farm security system that uses an ESP32-CAM to monitor a farm in real time. When a threat (person, elephant, or cow) is detected, the system automatically triggers a siren and sends a push notification to the farmer's phone.

---

## System Architecture

The project has 3 main parts:

1. **ESP32-CAM (Hardware)** - A microcontroller with a built-in camera that streams live video and controls a physical siren via GPIO pin 2.
2. **Backend (Python/FastAPI)** - Receives the video stream, runs AI detection, controls the siren, logs events, and sends notifications.
3. **Frontend (React)** - A web dashboard the farmer uses to monitor the live feed, view alerts, and control the system.

```
ESP32-CAM  <--HTTP-->  FastAPI Backend  <--HTTP-->  React Frontend
   |                        |
GPIO Pin 2              SQLite DB
(Siren)              OneSignal API (Push Notifications)
```

---

## Hardware - ESP32-CAM (Arduino C++)

**File:** `aurdino code/CameraWebServer/CameraWebServer.ino`

### What it does:
- Connects to WiFi using credentials defined in the code (`ssid` and `password`)
- Initializes the OV2640 camera sensor
- Starts a camera web server (`startCameraServer()`) that exposes:
  - `/stream` - MJPEG video stream (used by OpenCV in the backend)
  - `/capture` - Single JPEG snapshot
- Starts a siren web server on port 80 that exposes:
  - `/siren/on` - Turns siren ON (sets GPIO pin 2 HIGH)
  - `/siren/off` - Turns siren OFF (sets GPIO pin 2 LOW)
  - `/siren/status` - Returns current siren state

### Key design decisions:
- GPIO pin 2 was chosen for the siren because it's available on the AI Thinker ESP32-CAM board
- The camera uses PSRAM for frame buffering when available, allowing higher resolution
- WiFi sleep is disabled (`WiFi.setSleep(false)`) to prevent connection drops

---

## Backend - FastAPI (Python)

**Directory:** `farm_security_backend/`

### Tech Stack:
- **FastAPI** - Web framework for the REST API
- **Uvicorn** - ASGI server to run FastAPI
- **OpenCV (cv2)** - Connects to the ESP32 camera stream and reads frames
- **Ultralytics YOLOv8** - AI model for object detection (runs on each frame)
- **SQLAlchemy + SQLite** - Database for storing detection events
- **OneSignal** - Push notification service
- **python-dotenv** - Loads configuration from `.env` file

### How it starts:
`app/__main__.py` is the entry point. On startup it:
1. Loads environment variables from `.env`
2. Creates the SQLite database tables if they don't exist
3. Starts a background thread that continuously reads frames from the ESP32 camera and runs detection

### Key Files:








#### `app/services/detection.py`
- Loads the YOLOv8 ONNX model (`best.onnx`) at startup
- `run_detection(frame)` - Takes a video frame (numpy array), runs YOLO inference, and returns detections that match the allowed classes (person, elephant, cow) above the confidence threshold (0.8)
- `set_system_state()` / `get_system_state()` - Controls whether detection is active. When turned OFF, a timer auto-reactivates it after 30 minutes.

#### `app/routes/camera.py`
- `get_camera_capture()` - Tries to connect to the ESP32 stream URL using OpenCV with multiple backends (CAP_ANY, CAP_FFMPEG, CAP_DSHOW). Falls back to snapshot polling if streaming fails.
- `video_processing_loop()` - The main background loop:
  1. Reads a frame from the camera
  2. Stores it as `latest_frame` for the live feed
  3. Every 10 frames, runs YOLO detection (if system is ON)
  4. Requires 3 consecutive detections of the same class before triggering an alert (reduces false alarms)
  5. Enforces a 30-second cooldown between alerts
  6. On confirmed detection: triggers siren, sends push notification, logs to database
  7. Auto-turns siren OFF after 60 seconds
- `/camera/live_feed` - Streams the latest frames as MJPEG to the frontend
- `/camera/status` - Returns connection status

#### `app/services/siren_control.py`
- Sends HTTP GET requests to the ESP32's `/siren/on` or `/siren/off` endpoints
- Uses the `ESP32_CAM_IP` environment variable to know where to send the request
- Has a 2-second timeout on requests
- Falls back gracefully if the ESP32 is unreachable

#### `app/services/push_notification.py`
- Uses the OneSignal REST API to send push notifications
- Reads `ONESIGNAL_APP_ID`, `ONESIGNAL_API_KEY`, and `ONESIGNAL_PLAYER_IDS` from `.env`
- Supports sending to specific device IDs or all subscribed users

#### `app/routes/system.py`
- `GET /api/system/status` - Returns system state, camera connection, and siren state
- `POST /api/system/toggle` - Turns the security system ON or OFF
- `POST /api/system/siren/toggle` - Manually controls the siren

#### `app/routes/event.py`
- Full CRUD API for detection events stored in SQLite
- `GET /alerts` - Returns all detection events (used by the frontend)
- `DELETE /api/events/clear` - Clears all logs

#### `app/models/event.py`
- `DetectionEventDB` - SQLAlchemy model (maps to `detection_events` table in SQLite)
- Fields: `id`, `timestamp`, `detection_type`, `device_id`, `siren_activated`, `notified`, `video_filename`, `confidence`
- `DetectionEvent` - Pydantic model used for API request/response validation

#### `app/database.py`
- Creates a SQLite database at `farm_security.db`
- Uses SQLAlchemy's `sessionmaker` for database sessions

### Configuration (`.env`):
```
ESP32_CAM_IP=10.75.140.133
ESP32_CAM_STREAM_URLS=http://10.75.140.133/stream
ESP32_CAM_SNAPSHOT_URL=http://10.75.140.133/capture
DETECTION_CONFIDENCE_THRESHOLD=0.8
DETECTION_ALLOWED_CLASSES=person,elephant,cow
SYSTEM_OFF_DURATION_MINUTES=30
ONESIGNAL_APP_ID=...
ONESIGNAL_API_KEY=...
ONESIGNAL_PLAYER_IDS=...
```

---

## AI Model - YOLOv8

- **Model file:** `farm_security_backend/app/models/best.onnx`
- **Format:** ONNX (Open Neural Network Exchange) - framework-independent format
- **Architecture:** YOLOv8 (You Only Look Once, version 8) - a real-time object detection model
- **Classes detected:** person, elephant, cow (configurable via env)
- **Confidence threshold:** 0.8 (80%) - only detections above this are considered valid
- **Why ONNX?** ONNX models run faster than PyTorch models and don't require a GPU. They work well on CPU for real-time inference.
- **False alarm reduction:** The system requires 3 consecutive detections of the same class before triggering an alert, and enforces a 30-second cooldown between alerts of the same type.

---

## Frontend - React

**Directory:** `frontend/`

### Tech Stack:
- **React** - UI framework
- **React Router** - Client-side routing between pages
- **Zustand** - Lightweight state management (stores settings and system state in localStorage)
- **Axios** - HTTP client for API calls
- **Tailwind CSS** - Utility-first CSS framework for styling
- **Vite** - Build tool and dev server
- **Lucide React** - Icon library

### Pages:
- **Dashboard** (`/dashboard`) - Quick action links and system ON/OFF toggle
- **Live Feed** (`/live`) - Shows the MJPEG stream from the backend's `/camera/live_feed` endpoint, plus camera connection status
- **Alerts** (`/alerts`) - Lists all detection events from the database, with auto-refresh every 10 seconds and a "Clear All" button
- **Settings** (`/settings`) - Configure API URL, stream URL, and mock mode

### State Management (`useStore.js`):
- `useSettings` - Persisted to localStorage. Stores `apiBaseUrl`, `streamUrl`, and `mock` flag
- `useSystem` - Persisted to localStorage. Stores whether the system is enabled
- `mock` mode - When enabled, the frontend uses local mock data instead of hitting the real API (useful for development without hardware)

### API Layer (`lib/api.js`):
All backend calls go through this file:
- `fetchAlerts()` - GET `/alerts`
- `setSystemEnabled()` - POST `/system`
- `getSystemStatus()` - GET `/api/system/status`
- `toggleSiren()` - POST `/api/system/siren/toggle`
- `getCameraStatus()` - GET `/camera/status`
- `getLiveFeedUrl()` - Returns the MJPEG stream URL

---

## Detection Flow (End to End)

1. ESP32-CAM streams MJPEG video over WiFi
2. Backend's `video_processing_loop` reads frames using OpenCV
3. Every 10 frames, YOLOv8 runs inference on the frame
4. If a detection matches an allowed class with confidence > 0.8, a counter increments
5. After 3 consecutive detections of the same class:
   - Backend sends HTTP GET to `http://ESP32_IP/siren/on`
   - ESP32 sets GPIO pin 2 HIGH → siren activates
   - Backend calls OneSignal API → push notification sent to farmer's phone
   - Event is logged to SQLite database
6. After 60 seconds, backend sends HTTP GET to `http://ESP32_IP/siren/off`
7. The farmer can also manually control the siren from the frontend

---

## How to Run

### Backend:
```bash
cd farm_security_backend
pip install -r requirements.txt
python -m app
```
Server starts at `http://localhost:8000`

### Frontend:
```bash
cd frontend
npm install
npm run dev
```
Frontend starts at `http://localhost:5173`

Or use the provided batch files:
- `start_backend.bat`
- `start_frontend.bat`

---

