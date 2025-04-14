# 💻 Software Documentation

## 🎮 2.2.3 Operating Modes

- **Stabilization Mode** – keeps the camera steady
- **Manual Mode** – angle input via HMI
- **Object Tracking Mode** – automatically follows a selected object
- **Home Mode** - return to home position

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
- **USB input**, touch screen
- **Camera input**, Camera Module 3
To check if the camera is well played, in the terminal (require the library libcamera) :
  ```bash
  rpicam-hello


#### 🎛️ Features

- Capture photos and videos
- Mode selection: Manual, Stabilization, Home, Object Tracking
- Manual input: angles from -180 to 180 with decimals
- Object tracking menu includes:
  - Object type selection
  - Confidence factor slider (linear potentiometer)

Data is sent at **10 Hz** via serial connection to the Arduino, sent selected mode and seized angle, for the HMI 
Data is received via serial connection to the Arduino, receive current motor orientation for display on the HMI.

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


# 🧑‍💻 Arduino Code Deployment (OpenRB / Microcontroller)

## 🚀 PlatformIO Installation Guide

### 1. Install Visual Studio Code (VSCode)

- **Download VSCode**: Go to the [Visual Studio Code website](https://code.visualstudio.com/) and download the version that matches your operating system (Windows, macOS, or Linux).
- **Install VSCode**: Follow the installation instructions based on your OS.

### 2. Install PlatformIO IDE Extension

- **Open VSCode**.
- **Go to the Extensions view**: Click the Extensions icon on the left sidebar or press `Ctrl+Shift+X`.
- **Search for PlatformIO**: In the Extensions search bar, type `PlatformIO`.
- **Install PlatformIO**: Click on the `PlatformIO IDE` extension and click **Install**. Once installed, restart VSCode.

### 3. Clone the GitHub Repository

To download the project from GitHub, clone it to your local machine.

- **Open your terminal**: (Command Prompt on Windows, Terminal on macOS/Linux).
- **Run the following command** to clone the repository:

  ```bash
  git clone https://github.com/BuzzLaiclere03/BallUS.git

### 4. Open the Project in VSCode with PlatformIO

Once the repository is cloned, follow these steps to open the project in VSCode:

1. Launch VSCode.
2. **Open the Cloned Project**:
   * Click on `File > Open Folder`.
   * Navigate to the folder where the GitHub project was cloned and select it.
   * VSCode will detect the `platformio.ini` file and automatically set up the project with PlatformIO settings.

### 5. Install Necessary Libraries

To ensure the code runs smoothly, you may need to install libraries used by the project.

1. **Install Libraries via PlatformIO**:
   * Go to the PlatformIO Home tab (on the left sidebar in VSCode).
   * Click **Libraries** in the PlatformIO interface.
   * Search for any required libraries (e.g., `Dynamixel2Arduino.h`, `math.h`, `Wire.h`, `MPU6050_light.h`, and `cmath`).
   * Click **Install** for each library.
   * PlatformIO will handle the installation of libraries for you.

### 6. Build the Project

Once everything is set up:

* **Build the Code**: Click the **Build** icon in the bottom bar of VSCode to compile the project.

### 7. Upload to Your Microcontroller

After successfully building the project, it's time to upload the code to your microcontroller (e.g., OpenRB):

1. **Connect Your Microcontroller** to your computer via USB.
2. **Upload the Code**: Click the **Upload** button in PlatformIO to upload the code to the connected board. PlatformIO will automatically select the correct port and upload the firmware to your device.
3. **Check for Errors**: If there are any errors, they will be displayed in the Terminal window at the bottom. Address any missing dependencies or issues as needed.

### 8. Open the Serial Monitor

To view debugging messages or interact with the microcontroller via the serial port:

* **Open the Serial Monitor**: Click the **Monitor** button in the bottom bar of PlatformIO to open the Serial Monitor.

## 🖥️ Raspberry Pi Setup (HMI & Camera Object Tracking)

### 📤 Setting up the HMI Interface on Raspberry Pi

1. **Prepare the Raspberry Pi:**
   - Flash Raspberry Pi OS to an SD card (use Raspberry Pi Imager or Balena Etcher).
   - Connect the Raspberry Pi to a monitor, keyboard, mouse, and a power supply.
   - Make sure you have a stable internet connection (via WiFi or Ethernet).

2. **Install Required Software:**
   Open a terminal on your Raspberry Pi and install Python 3 along with the necessary libraries, and QtCreator:
   ```bash
   sudo apt update
   sudo apt install python3 python3-pip python3-opencv
   sudo apt install qtCreator
   sudo apt install libopencv-dev
   sudo apt install PySide6
   sudo apt install libcamera
   sudo apt install serial
   sudo apt install matplotlib
   sudo apt install threading
   sudo apt install ultralytics
   sudo apt install numpy
3. **Open QtCreator**
   In a terminal
   ```bash
   qtcreator
4. **Open project**
   Select "open project" in the menu and open the BallUS/HMI-GIMBALL/window.pyproject
5. **Configure Build Settings**
   Select the rith build driectory, virtual environment and working directory
6. **Gimball setup**
   Plug the gimball's arduino in the bottom USB 3.0(blue) 
7. **Execute HMI**
   Press play



