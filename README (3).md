# Eye Ball Cursor Movement

A computer vision system that moves the mouse cursor using eye gaze, tracked live from a webcam. Built with OpenCV and MediaPipe Face Mesh.

![Demo](screenshots/demo.gif)

## Features
- Real-time eye and pupil tracking using **MediaPipe Face Mesh (468 landmarks)**
- **Gaze-to-cursor mapping** with a calibrated gaze ratio system
- **Per-user calibration** to adapt to different faces and camera positions
- **Kalman filtering** for smooth, jitter-free cursor movement
- **Hybrid keyboard fallback** for vertical movement
- Detection accuracy above 95% in testing [state how you measured this]

## Tech Stack
| Area | Tools |
|---|---|
| Language | Python 3.10 |
| Computer vision | OpenCV, MediaPipe |
| Cursor control | PyAutoGUI |
| Smoothing | Kalman filter |

## How It Works
1. Webcam frames are captured with OpenCV
2. MediaPipe Face Mesh detects facial landmarks and locates the eyes and pupils
3. A gaze ratio is computed and normalised using the user's calibration
4. A Kalman filter smooths the position
5. PyAutoGUI moves the cursor to the mapped screen coordinates

## Setup
```bash
git clone https://github.com/jayaditya-27/EyeBallCursorMovement.git
cd EyeBallCursorMovement

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt
```
**macOS:** allow your terminal access to the Camera and Accessibility (for cursor control) in System Settings → Privacy & Security.

## Run
```bash
python direct_run.py
```
Follow the on-screen calibration steps, then look around to move the cursor. Press `q` to quit.

## Project Structure
```
├── src/                 # Source modules
├── direct_run.py        # Main entry point
├── requirements.txt
├── docs/                # Project report / presentation
└── README.md
```

## Challenges Solved
- Migrated from a dlib-based script to MediaPipe for more reliable tracking
- Fixed threading conflicts between tkinter and OpenCV
- Removed Windows-only dependencies for macOS support

## Future Improvements
- Blink-to-click
- Multi-monitor support
- Faster calibration

## Team
- Racharla Jayaditya
- Bachu Lokesh
- Thudimilla Vinay

## License
MIT
