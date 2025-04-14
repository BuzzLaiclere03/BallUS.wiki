# 💻 Software Documentation

## 🎮 2.2.3 Operating Modes

- **Stabilization Mode** – keeps the camera steady
- **Manual Mode** – angle input via HMI
- **Object Tracking Mode** – automatically follows a selected object

---

### 🎯 2.2.3.1 Camera Stabilization

- Euler angles are read using the `MPU6050_light` library
- Complementary filter is used for noise reduction
- **Quaternions** are used instead of Euler angles to avoid gimbal lock

#### 📌 Key Functions

- `updateMotorPosition()`: calculates corrective angles
- `eulerToQuaternion()`: converts Euler angles into quaternions
- Quaternion structure includes:
  - Inverse calculation
  - Multiplication
  - Conversion to Euler angles
  - Normalization

---

### 🖥️ 2.2.3.2 Human-Machine Interface (HMI)

- Built with **PySide6** (Qt in Python) and runs on Raspberry Pi 5
- Two HDMI outputs:
  - **HDMI0**: control panel (GUI with buttons and menus)
  - **HDMI1**: camera video feed

#### 🎛️ Features

- Capture photos and videos
- Mode selection: Manual, Stabilization, Home, Object Tracking
- Manual input: angles from -180 to 180 with decimals
- Object tracking menu includes:
  - Object type selection
  - Confidence factor slider (linear potentiometer)

Data is sent at **10 Hz** via serial connection to the Arduino, which returns current motor orientation for display on the HMI.

---

### 🎯 2.2.3.3 Object Tracking

- Integrated directly in the HMI (Python)
- Uses **YOLOv8 (Ultralytics)** model converted to **NCNN** for optimization
- Camera captures video, which is flipped for correct orientation

#### 🔄 Workflow

1. Frame captured by camera  
2. YOLOv8 runs object detection (resolution: 320x320)  
3. Detected object(s) are outlined and averaged if multiple  
4. Angles needed to center the object are calculated using FOV and trigonometry  
5. Angles sent via serial to Arduino  
6. Arduino smooths angles using 2-coefficient IIR filter  
7. Pitch and Yaw motors adjust to follow the object  

## 📉 Vision & Communication Block Diagram

*(Insert a visual block diagram showing vision system, angle calculation, and communication with motors)*

## 🧪 Software Setup & Deployment Instructions

### 🔧 Library Installation (Arduino / PlatformIO)

Before uploading the firmware to the microcontrollers, make sure the following libraries are installed:

#### 📦 Required Libraries:
- `MPU6050_light` – for IMU data acquisition
- `Dynamixel2Arduino` – for controlling Dynamixel motors
- `SoftwareSerial` – if needed for alternative serial communication
- `ArduinoJson` – for structured serial communication (optional)
- `Wire` – for I2C communication (comes pre-installed)

Install them via the Arduino Library Manager or add them to your `platformio.ini` if you're using PlatformIO.

Example `platformio.ini` (for OpenRB):
```ini
[env:openrb]
platform = atmelmegaavr
board = OpenRB-150
framework = arduino
lib_deps = 
    adafruit/MPU6050_light
    ROBOTIS-Dynamixel/Dynamixel2Arduino


