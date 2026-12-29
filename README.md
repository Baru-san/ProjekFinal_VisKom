# Hand-Gesture Computer Vision Mini-Apps

A final project for Computer Vision combining webcam, hand tracking, and on-screen
interaction. Two small apps run in the same style: a **virtual calculator** that you control
by pinching in front of the camera, and **Beat the Virus**, a game where you pop moving
targets with the same pinch gesture.

## Features

- **Virtual calculator** (`virtual_calc.py`) — draws a calculator over the webcam feed and
  detects a pinch between the index finger and thumb to click buttons. Supports digits,
  arithmetic operators, clear, and evaluation of the expression.
- **Beat the Virus** (`beat_vir.py`) — spawns moving circular targets, tracks a score and
  three health points, and lets you pop targets by pinching them. Targets time out and cost
  health when ignored.
- Hand landmarks and pinch detection via MediaPipe through `cvzone`.
- Real-time visual feedback drawn with OpenCV.

## Team

1. Muhammad Akbarul Ihsan (2108107010044)
2. Rendika Rahmaturrizki (2108107010066)
3. Askar Aziz (2108107010069)

## Tech stack

- Python
- OpenCV
- [cvzone](https://github.com/cvzone/cvzone) HandTrackingModule
- MediaPipe hand landmarks
- `schedule` (imported by the game script)

## Requirements

A webcam and Python 3.10+ are required. Install the dependencies:

```bash
pip install -r requirements.txt
```

## Run

From the repository root:

```bash
python3 virtual_calc.py
```

or:

```bash
python3 beat_vir.py
```

Keep your hand in view of the webcam. The apps use camera index `0` by default; change
`cv2.VideoCapture(0)` if your webcam is on another index.

### Controls

- **Pinch** index finger and thumb together to click a calculator button or a game target.
- Press **q** to quit either app.
- In the calculator, pressing **c** clears the current expression.

## Project layout

```text
virtual_calc.py   hand-controlled calculator
beat_vir.py       pinch-to-pop game
requirements.txt  Python dependencies
```

## Notes

- The apps read directly from the webcam and are designed for a local desktop session.
- Good, even lighting improves hand-tracking reliability.
- The calculator uses `eval` on the on-screen expression; it is intended as a local demo,
  not for untrusted input.
