
# Virtual Mouse Using Hand Gestures 🖐️

A Python-based Virtual Mouse application that allows users to control their computer using hand gestures through a webcam.

## 📌 About the Project

This project uses computer vision and hand tracking to perform mouse operations without a physical mouse. It detects hand gestures through a webcam and converts them into computer actions.

It also includes a simple login interface built using Tkinter.

## 🛠️ Technologies Used

- Python
- OpenCV
- MediaPipe
- PyAutoGUI
- Tkinter

## ✨ Features

- Login interface using Tkinter
- Hand detection and tracking using MediaPipe
- Cursor movement using index finger
- Left click using thumb and index finger
- Right click using all five fingers
- Screenshot capture using closed fist
- Scroll up using two fingers
- Scroll down using three fingers
- Zoom in using four fingers
- Zoom out using thumb gesture
- Smooth cursor movement

## 🖐️ Hand Gesture Controls

| Hand Gesture | Action |
|---|---|
| Index finger only | Cursor movement |
| Thumb + Index finger | Left click |
| All five fingers | Right click |
| Closed fist | Take screenshot |
| Two fingers | Scroll up |
| Three fingers | Scroll down |
| Four fingers | Zoom in |
| Thumb only | Zoom out |

## 📂 Project Structure

```text
Virtual-Mouse-Using-Hand-Gestures/
│
├── virtual_mouse.py
├── requirements.txt
└── README.md
```

## ⚙️ Installation and Setup

1. Clone the repository:

   git clone YOUR_GITHUB_REPOSITORY_URL

2. Open the project folder in VS Code.

3. Install the required libraries:

   pip install opencv-python mediapipe pyautogui

4. Run the Python file:

   python virtual_mouse.py

5. Allow webcam access when prompted.

## 🔐 Login Credentials

Username: admin

Password: 1234

Note: These are demonstration credentials defined in the source code, not secure authentication.

## 📸 Screenshot Storage

Screenshots captured through hand gestures are saved in:

Pictures/Screenshots

## 💡 Learning Outcomes

- Understanding computer vision concepts.
- Working with MediaPipe hand landmark detection.
- Implementing gesture recognition.
- Automating mouse operations using PyAutoGUI.
- Creating a graphical login interface using Tkinter.

## ⚠️ Disclaimer

This project is developed for educational purposes. It demonstrates touchless computer interaction using hand gestures.

## 👩‍💻 Author

Prachi Dhole
