# Yolo-Vehicle_Speed_Detection 🚗💨

**Vehicle Speed Detection** is an AI-powered system that detects vehicles in video footage and estimates their speeds. This project helps in monitoring traffic, identifying overspeeding vehicles, and generating reports for traffic management.  

---

## 🚀 Features

- Vehicle detection using **YOLOv8**
- Speed calculation using **pixel displacement → real-world calibration**
- Real-time or recorded video processing
- Automatic overspeed alert generation
- Logs of detected vehicles with **timestamp, speed, and vehicle type**

---

## 🛠️ Tech Stack

- **Python 3.x**
- **OpenCV**
- **YOLOv8 (Ultralytics)**
- **NumPy**
- **Matplotlib** (optional, for visualization)
- **Tkinter / Streamlit** (optional, for UI/dashboard)

---

## 📁 Project Structure
vehicle-speed-detection/
├── models/
│ └── yolov8_weights.pt # Pre-trained YOLOv8 model weights
├── videos/
│ └── input_video.mp4 # Input video files
├── outputs/
│ └── logs.csv # Detected vehicles and speeds
├── main.py # Main program
├── requirements.txt # Required Python libraries
└── README.md # Project documentation


Speed Calculation Logic
Detect vehicles → get bounding boxes.
Track center points of bounding boxes across frames.
Measure displacement in pixels → convert to meters using calibration.
Use time difference between frames → calculate speed:
