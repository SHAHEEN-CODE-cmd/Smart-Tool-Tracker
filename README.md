# 🔧 Smart Tool Tracker

> An ML-powered tool management and tracking system for laboratories and workshops using QR-based employee identification and computer vision.

Smart Tool Tracker is a web-based system designed to make laboratory tool management easier, faster, and more organized.

The system combines **QR-based employee identification**, **computer vision**, **machine learning-based tool detection**, and **database management** to help track which tools are available, who has borrowed them, and when they are expected to be returned.

---

## 🚀 Overview

Managing tools manually in a laboratory can become difficult when multiple employees or students are using the same equipment.

Smart Tool Tracker provides a digital workflow where:

1. An employee identifies themselves using their **Employee ID / QR code**.
2. The system verifies the employee from the database.
3. A camera is used to detect the tool using a trained **YOLO model**.
4. The selected tool is checked for availability.
5. The employee can record the tool checkout.
6. The system stores the transaction in the database.
7. The admin can monitor tool availability and borrowing activity through the dashboard.

The goal is to provide a simple and practical approach to **laboratory inventory and tool tracking** while applying machine learning to a real-world problem.

---

## ✨ Key Features

### 👤 Employee Identification

* Employee registration and database verification
* QR code generation for employees
* QR-based employee identification
* Employee-specific tool borrowing records

### 📦 Tool Management

* Register and manage laboratory tools
* Track tool availability
* Record tool checkout and return
* Maintain tool assignment information
* Store tool-related information in MySQL

### 📷 Computer Vision

* Camera-based tool detection
* YOLO-based object detection
* Detection of laboratory tools from camera frames
* Confidence-based detection
* Image preprocessing using OpenCV

### 🤖 Machine Learning

* Custom dataset for laboratory tools
* YOLOv8 model training
* Data augmentation during training
* Model conversion to ONNX for lightweight inference
* Computer-vision-based tool identification

### 🖥️ Web Dashboard

* Employee interface
* Tool tracking interface
* Admin dashboard
* Tool availability monitoring
* Borrowing and return records

### 🗄️ Database

* Employee records
* Tool records
* Tool availability
* Borrowing transactions
* Return information

---

## 🧠 Machine Learning Pipeline

The computer vision component follows a simple ML pipeline:

```text
Camera / Image
      ↓
Image Preprocessing
      ↓
YOLO Object Detection
      ↓
Confidence Filtering
      ↓
Tool Identification
      ↓
Database / Tracking System
```

The model was trained on a custom dataset containing laboratory tool images.

For deployment, the trained model can be converted to **ONNX**, allowing inference without requiring the complete training environment.

---

## 🛠️ Technology Stack

### Backend

* Python
* Flask
* MySQL
* Flask-CORS

### Machine Learning / Computer Vision

* YOLOv8
* ONNX
* OpenCV
* Pillow
* Python

### Frontend

* HTML
* CSS
* JavaScript
* Bootstrap

### Identification & Utilities

* QR Code
* Email utilities
* Environment variables

### Deployment / Hardware Exploration

* Raspberry Pi
* Raspberry Pi Camera
* ONNX Runtime

---

## 📁 Project Structure

```text
Smart-Tool-Tracker/
│
├── backend/
│   └── ...
│
├── models/
│   └── ...
│
├── static/
│   └── ...
│
├── templates/
│   └── ...
│
├── app.py
├── database.py
├── email_utils.py
├── generate_qr.py
├── requirements.txt
├── README.md
└── .gitignore
```

---

## 🔄 System Workflow

```text
                ┌───────────────────┐
                │      Employee     │
                └─────────┬─────────┘
                          │
                          ▼
                ┌───────────────────┐
                │   Scan QR / ID    │
                └─────────┬─────────┘
                          │
                          ▼
                ┌───────────────────┐
                │ Employee Database │
                └─────────┬─────────┘
                          │
                          ▼
                ┌───────────────────┐
                │      Camera       │
                └─────────┬─────────┘
                          │
                          ▼
                ┌───────────────────┐
                │ YOLO Tool Detection│
                └─────────┬─────────┘
                          │
                          ▼
                ┌───────────────────┐
                │ Tool Availability │
                └─────────┬─────────┘
                          │
                          ▼
                ┌───────────────────┐
                │ Checkout / Return │
                └─────────┬─────────┘
                          │
                          ▼
                ┌───────────────────┐
                │   MySQL Database  │
                └─────────┬─────────┘
                          │
                          ▼
                ┌───────────────────┐
                │   Admin Dashboard │
                └───────────────────┘
```

---

## 🧪 Machine Learning Model

The tool detection module uses **YOLOv8** trained on a custom dataset.

The training process included image augmentation techniques to improve model robustness under different image conditions.

### Example Training Configuration

```text
Model: YOLOv8
Image Size: 640 × 640
Epochs: 100
Batch Size: 16
Rotation: 20°
Translation: 0.15
Scale: 0.5
Shear: 5°
Horizontal Flip: Enabled
Mosaic: Enabled
MixUp: Enabled
Copy-Paste: Enabled
```

The trained model can be exported to **ONNX** for deployment on resource-constrained systems.

---

## 🖥️ Running the Project Locally

### 1. Clone the repository

```bash
git clone https://github.com/SHAHEEN-CODE-cmd/Smart-Tool-Tracker.git
```

```bash
cd Smart-Tool-Tracker
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

On Linux/macOS:

```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file and add the required database and application configuration.

Example:

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=smart_tool_tracker
```

Do not commit passwords, API keys, or other secrets to GitHub.

### 5. Configure MySQL

Create the required database and tables according to the database configuration used by the application.

### 6. Start the application

```bash
python app.py
```

Then open the local application in your browser.

---

## 📱 QR Code System

The system uses QR codes to simplify employee identification.

An employee can be assigned a unique QR code containing their employee identifier.

Example:

```text
Employee Registration
        ↓
Generate Employee ID
        ↓
Generate QR Code
        ↓
Employee Scans QR
        ↓
Verify Employee
        ↓
Continue to Tool Tracking
```

A similar QR-based approach can also be used for registering and identifying tools.

---

## 🔍 Tool Detection

The tool detection component uses a trained YOLO model to identify tools from camera input.

For deployment, the model can be converted from:

```text
best.pt
```

to:

```text
best.onnx
```

This makes it possible to perform inference using ONNX Runtime without depending on the full YOLO training environment.

---

## 🍓 Raspberry Pi Deployment

The project was also explored for deployment on a **Raspberry Pi**.

The Raspberry Pi can act as a lightweight edge device for camera-based tool detection.

```text
Camera
   ↓
Raspberry Pi
   ↓
ONNX Model
   ↓
Tool Detection
   ↓
Backend
   ↓
Database
```

The Raspberry Pi setup focuses on **inference and system integration**, rather than training the machine learning model directly on the device.

---

## 🎯 Project Objectives

* Reduce manual effort in laboratory tool management
* Track tool availability digitally
* Identify employees using QR-based identification
* Apply machine learning to a practical laboratory problem
* Explore computer vision for real-time object detection
* Provide a centralized dashboard for monitoring tools
* Explore lightweight ML deployment using ONNX and Raspberry Pi

---

## 🔮 Future Improvements

Some possible improvements include:

* Real-time multi-tool detection
* Improved camera-based tracking
* Automatic tool return reminders
* Tool usage history and analytics
* Role-based authentication
* Improved admin dashboard
* Mobile application support
* Automated overdue notifications
* More robust model training with a larger dataset
* Edge deployment optimization for Raspberry Pi
* Integration with RFID or other identification technologies

---

## 📸 Screenshots

Screenshots of the application can be added here:

### Employee Identification

```text
Add screenshot here
```

### Tool Detection

```text
Add screenshot here
```

### Admin Dashboard

```text
Add screenshot here
```

### QR Code Registration

```text
Add screenshot here
```

---

## 📚 What I Learned

Through this project, I worked with:

* Machine learning model training
* Object detection using YOLOv8
* Computer vision with OpenCV
* ONNX model conversion and inference
* QR code generation and scanning
* Flask-based backend development
* MySQL database integration
* Web application development
* Camera-based ML systems
* Raspberry Pi environment and edge inference exploration
* Integrating an ML model into a real-world software system

---

## 👩‍💻 Developer

**Shaheen Khan**

B.Tech Computer Science Engineering Student
Machine Learning & Full-Stack Development

GitHub: [SHAHEEN-CODE-cmd](https://github.com/SHAHEEN-CODE-cmd)

---

## 📄 License

This project is developed for educational and project-development purposes.
 
