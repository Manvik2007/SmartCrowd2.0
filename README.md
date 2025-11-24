# Smartcrowd
crowd management system
# 🚦 SmartCrowd - Intelligent Crowd Management System

SmartCrowd is a video-based **crowd monitoring and alert system** that uses **YOLOv8 (Ultralytics)** for people detection.  
It can process **recorded videos** or **live streams (webcam/RTSP)** to estimate **crowd density** and trigger **alerts** when thresholds are crossed.  

---

## ✨ Features
- 🎥 **Video Input**: Upload recorded videos or use live webcam/RTSP streams.
- 🧠 **YOLOv8 Detection**: Detects people in real-time.
- 🔢 **Crowd Counting & Density**: Estimates crowd size and density per frame.
- 🚨 **Alerts**: Normal / Warning / Critical alerts with action suggestions.
- 📊 **Logging**: Saves alerts into `data/logs/alerts.csv` for later analysis.
- 🛡️ **Scene Info**: Customize inputs (entries, exits, barricades, guards) for realistic alert suggestions.
- 🌐 **Streamlit UI**: Simple web interface to interact with the system.

---

## 📂 Project Structure
smartcrowd/
│── app.py # Main Streamlit app
│
├── ui/ # Frontend (layout, sidebar, display)
│ ├── init.py
│ ├── sidebar.py
│
├── smartcrowd_core/ # Backend logic
│ ├── init.py
│ ├── video_stream.py # Video input
│ ├── detection.py # YOLOv8 detection
│ ├── counting.py # Crowd counting & density
│ ├── alerts.py # Alerts engine
│ └── utils.py # Drawing & logging
│
├── models/ # Pretrained YOLO weights (e.g., yolov8n.pt)
│
├── data/
│ └── logs/ # CSV logs saved here
│
└── requirements.txt

yaml
Copy code

---

## ⚙️ Installation

1. **Clone the repo**:
   ```bash
   git clone https://github.com/your-username/smartcrowd.git
   cd smartcrowd
Create a virtual environment (recommended):

bash
Copy code
python -m venv venv
source venv/bin/activate   # Mac/Linux
venv\Scripts\activate      # Windows
Install dependencies:

bash
Copy code
pip install -r requirements.txt
Download YOLOv8 model weights (e.g., yolov8n.pt) into the models/ folder:

bash
Copy code
# Small YOLOv8n model (recommended for faster inference)
curl -L https://github.com/ultralytics/assets/releases/download/v0.0.0/yolov8n.pt -o models/yolov8n.pt
🚀 Usage
Run the Streamlit app:

bash
Copy code
streamlit run app.py
Then open the app in your browser (usually at http://localhost:8501).

Steps inside the app:
Select video source (Upload file OR Webcam/RTSP).

(If Upload) Upload your video file.
(If Webcam/RTSP) Enter 0 for webcam or paste RTSP link.

Configure Scene Info (entries, exits, barricades, guards).

Set Warning/Critical thresholds.

Watch live detections, metrics, and alerts.

📊 Logs
All alerts are saved automatically in:

bash
Copy code
data/logs/alerts.csv
Example log entry:

csv
Copy code
timestamp,count,density,status,suggestion
2025-09-07 15:31:05,23,0.00012,WARNING,Consider diverting to another entry.
You can analyze these logs later with Excel, Google Sheets, or Pandas.

📦 Requirements
Python 3.8 – 3.11

Streamlit

Ultralytics YOLOv8

OpenCV

Numpy

All dependencies are listed in requirements.txt.

📌 Future Improvements
📈 Crowd trend analysis (graph over time).

🗺️ Region of Interest (ROI) selection for custom areas.

📡 Real-time multi-camera dashboard.

🔔 Push notifications (SMS/Email/Telegram) for critical alerts.

🛡️ Disclaimer
This project is for educational and research purposes only.
It is not guaranteed for deployment in high-risk, real-world crowd management without proper testing and validation.

👨‍💻 Author
Developed with ❤️ for intelligent crowd monitoring.
