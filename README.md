# Face Detection Using OpenCV

## 📌 Project Overview

This project demonstrates real-time face detection using Python and OpenCV. The webcam captures live video, and the Haar Cascade Classifier detects human faces and draws a rectangle around them.

---

## 🎯 Objective

To detect human faces in real-time using a webcam and OpenCV's pre-trained Haar Cascade model.

---

## 🛠 Technologies Used

* Python 3.x
* OpenCV (cv2)
* Haar Cascade Classifier
* Webcam

---

## 📂 Files Required

* `face_detection.py` (Main Program)
* `haarcascade_frontalface_default.xml` (Provided by OpenCV)

---

## 📥 Installation

### 1. Install Python

Download Python from:
https://www.python.org/downloads/

### 2. Install OpenCV

Open Command Prompt and run:

```bash
pip install opencv-python
```

---

## 🚀 How to Run

1. Save the code as `face_detection.py`
2. Open Terminal/Command Prompt
3. Navigate to the project folder
4. Run:

```bash
python face_detection.py
```

---

## 🔍 Working of the Program

### Step 1: Load Haar Cascade Model

```python
face_cascade = cv2.CascadeClassifier(
    cv2.data.haarcascades + 'haarcascade_frontalface_default.xml'
)
```

The classifier is loaded to detect frontal human faces.

### Step 2: Start Webcam

```python
cap = cv2.VideoCapture(1)
```

Opens the webcam for capturing video frames.

### Step 3: Convert Frame to Grayscale

```python
gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
```

Face detection works better on grayscale images.

### Step 4: Detect Faces

```python
faces = face_cascade.detectMultiScale(
    gray,
    scaleFactor=1.3,
    minNeighbors=5
)
```

Detects faces present in the video frame.

### Step 5: Draw Rectangle Around Faces

```python
cv2.rectangle(frame, (x, y), (x+w, y+h), (255, 0, 0), 2)
```

Draws a blue rectangle around each detected face.

### Step 6: Display Output

```python
cv2.imshow('Face Detection Demo', frame)
```

Shows the live video feed with detected faces.

### Step 7: Exit Program

Press **Q** on the keyboard to close the application.

---

## 📊 Expected Output

When the webcam detects a face:

* A blue rectangle appears around the face.
* Multiple faces can be detected simultaneously.
* Press **Q** to stop the program.

Console Output:

```text
Practical 2 Face Detection Executed Successfully
```

---

## ⚙ Parameters Used

| Parameter           | Description                                      |
| ------------------- | ------------------------------------------------ |
| scaleFactor         | Specifies image reduction scale                  |
| minNeighbors        | Controls detection accuracy                      |
| cv2.VideoCapture(1) | Opens external webcam (use 0 for default webcam) |

---

## 🔧 Troubleshooting

### Webcam Not Opening

Change:

```python
cap = cv2.VideoCapture(1)
```

to

```python
cap = cv2.VideoCapture(0)
```

### OpenCV Not Found

```bash
pip install opencv-python
```

### No Face Detection

* Ensure proper lighting.
* Keep face visible to camera.
* Verify Haar Cascade file is loaded correctly.

---

## 📚 Applications

* Attendance Systems
* Face Recognition Systems
* Security Monitoring
* Smart Surveillance
* Human-Computer Interaction

---

## 👨‍💻 Author

Developed using Python and OpenCV for Computer Vision practical implementation.

---

## 📜 License

This project is for educational and learning purposes.
