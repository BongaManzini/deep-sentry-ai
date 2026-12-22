# DeepSentryAI

**Discipline:** Cybersecurity

DeepSentryAI is a local background daemon and browser console for detecting deepfake audio and video in call center environments. It monitors desktop audio streams and webcam feeds for signs of voice cloning or face-swap manipulation, then streams live risk scores to an agent dashboard over a local WebSocket connection.

## Features

- **Audio analysis**: Evaluates live desktop audio using spectral feature variance and acoustic timbre profiling to flag synthetic speech.
- **Video analysis**: Captures webcam frames with OpenCV to check for static geometric coordinates, missing blink profiles, and spatial liveness mesh anomalies.
- **Real-time risk scoring**: Computes per-channel risk scores (0–100%) and triggers a `[VIDEO ATTACK DETECTED]` terminal log and UI HUD alert when video risk exceeds 50%.
- **Threaded daemon with WebSocket IPC**: Runs audio and video capture in background threads while the main thread broadcasts updates over `127.0.0.1:8888` using `asyncio` and WebSockets.
- **Browser console UI**: A dark-themed dashboard (`index.html`) showing live video, audio telemetry, and security status without extra frontend build tooling.
- **Graceful shutdown**: Handles `SIGINT` (`Ctrl+C`) to release webcam and audio hardware locks before exiting.

## Risk score thresholds

| Score | Status |
|-------|--------|
| 0–30% | Target Compliant |
| 31–60% | Elevated Suspicion |
| 61–100% | Biometric Tampering Detected |

## Stack

- **Backend**: Python 3.10+, `asyncio`, WebSockets
- **Media capture**: OpenCV (`cv2`), custom desktop audio stream module
- **Frontend**: HTML5, Tailwind CSS (CDN)
- **ML models (planned)**: `.h5` / `.pt` deepfake classifier weights

## Running locally

### Prerequisites

- Python 3.10 or higher
- OS-accessible webcam and microphone/desktop audio
- A modern web browser

### Setup and run

1. Clone the repository and create a virtual environment:

   ```bash
   git clone https://github.com/your-username/deep-sentry-ai.git
   cd deep-sentry-ai
   python -m venv sentry_env
   source sentry_env/bin/activate  # Linux / macOS
   # sentry_env\Scripts\activate   # Windows
   ```

2. Install Python dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Start the detection daemon (binds to `127.0.0.1:8888` by default):

   ```bash
   python src/main.py
   ```

   Or run with verbose terminal logging:

   ```bash
   python src/main_daemon.py
   ```

4. Open `index.html` directly in your browser. It connects to the local WebSocket server automatically.

### Configuration

To change the IPC host or port, update the `IPCServer` initialization in `src/main.py`:

```python
self.ipc = IPCServer(host="127.0.0.1", port=8888)
```

## License

MIT License — Copyright (c) 2026 DeepSentryAI Contributors.
