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

![Communication (1)](https://github.com/user-attachments/assets/e90149f2-5fe9-4470-9f54-42598ad69daa)


## 🧑‍💻 Arduino Code Deployment (OpenRB / Microcontroller)
🚀 PlatformIO Installation Guide
1. Install Visual Studio Code (VSCode)
Download VSCode: Go to the [Visual Studio Code website](https://code.visualstudio.com/) and download the version that matches your operating system (Windows, macOS, or Linux).

Install VSCode: Follow the installation instructions based on your OS.

2. Install PlatformIO IDE Extension
Open VSCode.

Go to the Extensions view (click the Extensions icon on the left sidebar or press Ctrl+Shift+X).

Search for PlatformIO: In the Extensions search bar, type PlatformIO.

Install PlatformIO: Click on the PlatformIO IDE extension and click Install.

Once installed, restart VSCode.

### 📤 Uploading Firmware to OpenRB (Arduino)

1. Open the Arduino IDE or PlatformIO.
2. Select the correct board configuration for the OpenRB (e.g., OpenRB-150 or similar).
3. Connect the OpenRB to your computer via USB.
4. Upload the main gimbal firmware, which includes:
   - IMU data acquisition (using MPU6050)
   - Motor control for Dynamixel motors
   - Motor feedback and stabilization logic

## 🖥️ Raspberry Pi Setup (HMI & Camera Object Tracking)

### 📤 Setting up the HMI Interface on Raspberry Pi

1. **Prepare the Raspberry Pi:**
   - Flash Raspberry Pi OS to an SD card (use Raspberry Pi Imager or Balena Etcher).
   - Connect the Raspberry Pi to a monitor, keyboard, mouse, and a power supply.
   - Make sure you have a stable internet connection (via WiFi or Ethernet).

2. **Install Required Software:**
   Open a terminal on your Raspberry Pi and install Python 3 along with the necessary libraries:
   ```bash
   sudo apt update
   sudo apt install python3 python3-pip python3-opencv
   sudo apt install libopencv-dev



