# 🚗 Real-Time Driver Drowsiness Detection System

## 📌 Project Overview

The **Real-Time Driver Drowsiness Detection System** is a Python-based computer vision project designed to improve road safety by detecting signs of driver sleepiness in real time.

The system uses a camera to monitor the driver's face and both eyes. It calculates the Eye Aspect Ratio (EAR) to identify whether the eyes are open or closed. If the driver's eyes remain closed for a specific duration, the system detects drowsiness and activates an alarm to alert the driver.

The project also includes a car dashboard-style interface and automatic night mode brightness adjustment.

## 🎯 Objectives

- Detect driver drowsiness in real time.
- Monitor both eyes continuously.
- Identify prolonged eye closure.
- Trigger an alarm when drowsiness is detected.
- Improve driver awareness and road safety.
- Provide a dashboard-style monitoring interface.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python 3.10 | Core programming language |
| OpenCV | Camera access and image processing |
| MediaPipe | Face and facial landmark detection |
| NumPy | Mathematical calculations |
| Threading | Background alarm execution |
| Winsound | Audio alert system |

## ⚙️ Key Features

- **Real-Time Face Detection:** Detects the driver's face using MediaPipe.
- **Both Eye Detection:** Monitors left and right eyes simultaneously.
- **Eye Aspect Ratio (EAR):** Calculates eye openness to identify closed eyes.
- **Drowsiness Detection:** Detects prolonged eye closure.
- **Alarm Alert:** Activates an audible warning when drowsiness is detected.
- **Car Dashboard UI:** Displays driver monitoring information.
- **Night Mode:** Automatically detects low-light conditions and adjusts image brightness.
- **Full-Screen Camera:** Provides a full-screen monitoring interface.

## 🧠 How It Works

1. The camera captures the driver's face in real time.
2. MediaPipe detects facial landmarks.
3. The system identifies six landmark points around each eye.
4. Eye Aspect Ratio (EAR) is calculated separately for both eyes.
5. The average EAR is calculated.
6. If the EAR falls below the predefined threshold for more than two seconds, the system identifies possible drowsiness.
7. An alarm is activated to alert the driver.
8. When the eyes reopen, the alarm stops.

## 📐 Eye Aspect Ratio (EAR)

The Eye Aspect Ratio is calculated using the following formula:

EAR = (A + B) / (2 × C)

Where:
- A = Vertical distance between two eye landmark points.
- B = Vertical distance between another pair of eye landmark points.
- C = Horizontal distance between the eye corners.

**Interpretation:**
- Higher EAR value – Eyes are open.
- Lower EAR value – Eyes are closing or closed.

## 💻 Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/kowsik0903/drowsiness
```

### Step 2: Open the Project Folder

```bash
cd DrowsinessDetection
```

### Step 3: Create a Virtual Environment

```bash
py -3.10 -m venv drowsy_env
```

### Step 4: Activate the Environment

```bash
drowsy_env\Scripts\activate
```

### Step 5: Install Required Libraries

```bash
python -m pip install opencv-python mediapipe numpy
```

### Step 6: Run the Project

```bash
python drowsiness.py
```

## 🎮 Controls

- Press **Q** to exit the application.
- Keep your face visible to the camera.
- Ensure proper lighting for accurate detection.

## 🚗 Real-World Applications

- Driver safety monitoring systems.
- Long-distance transportation.
- Truck and bus driver monitoring.
- Fleet management systems.
- Industrial machine operator monitoring.

## ⚠️ Limitations

- Detection accuracy depends on camera quality and lighting.
- Sunglasses may affect eye landmark detection.
- Face visibility is required.
- This prototype is not a certified automotive safety system.

## 🚀 Future Enhancements

- Yawning detection.
- Head movement and head nod detection.
- GPS-based location tracking.
- Emergency SMS notifications.
- Cloud-based driver monitoring.
- Raspberry Pi hardware integration.
- Infrared camera support for improved night-time monitoring.
- Advanced machine learning-based fatigue prediction.

## 🎯 Conclusion

The Real-Time Driver Drowsiness Detection System demonstrates how computer vision can be used to identify signs of driver fatigue and provide timely alerts.

This project provides a foundation for developing intelligent driver monitoring systems that can contribute to safer driving environments.

## 👨‍💻 Author

**Kowsik**

GitHub: https://github.com/kowsik0903

---

⭐ If you find this project interesting, consider giving the repository a star!

**Disclaimer:** This project is developed for educational purposes and should not be used as a replacement for certified vehicle safety systems.
