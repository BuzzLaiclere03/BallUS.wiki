# 🛠️ Mechanical Documentation

## Overview

The Gimbus2000 is composed of a 3-axis articulated structure allowing rotation around the roll, pitch, and yaw axes. This setup isolates undesired movements, ensuring the camera remains stable and correctly oriented despite the movements of the base.

---

## 📐 Structure and Modules

### 🔹 Base
The base provides a stable foundation for the entire system. It keeps the gimbal upright and supports the Raspberry Pi near the handle, minimizing wiring length and improving handling.
![image](https://github.com/user-attachments/assets/21e03300-9147-4163-bd12-ce32d33bc566)


- [Base STL file](https://github.com/BuzzLaiclere03/BallUS/blob/01b9473e38271e267f7c1342c49b6256f5434466/Gimbus%202000/Mecatronique/V4/Base.stl)

### 🔹 Handle
The handle connects the base to the moving structure. It houses the IMU and OpenRB controller. Its vertical orientation promotes balanced mass distribution and central integration.
![image](https://github.com/user-attachments/assets/d5b27191-f4fb-4a6a-9ef4-11d977187713)


- [Handle STL file](https://github.com/BuzzLaiclere03/BallUS/blob/01b9473e38271e267f7c1342c49b6256f5434466/Gimbus%202000/Mecatronique/V4/Handle.stl)

### 🔹 Arms
The arms are responsible for movement on each axis. They are mounted in series to allow full 3D compensation. Their design provides ample clearance for free rotation.
![image](https://github.com/user-attachments/assets/de1c9b6b-4e9f-44e3-a589-517c630c7d11)
![image](https://github.com/user-attachments/assets/bed39baa-44e4-4fc7-9331-9255ef9405aa)
![image](https://github.com/user-attachments/assets/841797ed-4a18-4d32-a004-2dc8f304d5ef)





- [Arm1 STL file](https://github.com/BuzzLaiclere03/BallUS/tree/ddb4dff3ed276ee2c41afeb3b61094a39731329f/Gimbus%202000/Mecatronique/V4/V4%20-%20Arm1_V2.stl)
- [Arm2 STL file](https://github.com/BuzzLaiclere03/BallUS/tree/ddb4dff3ed276ee2c41afeb3b61094a39731329f/Gimbus%202000/Mecatronique/V4/V4%20-%20Arm2_V2.stl)
- [CAM HOLDER stl file](https://github.com/BuzzLaiclere03/BallUS/blob/main/Gimbus%202000/Mecatronique/V4/CAM%20holder.stl)

### 🔹 Touchscreen Holder 
This holder is designed to securely mount the 7" screen, providing stable support for the display in your project setup.
The touchscreen is the 7" Waveshare HDMI Capacitive Touchscreen LCD (C) – 1024×600 resolution, IPS display, low power consumption, with HDMI interface (SKU: 11199).


![image](https://github.com/user-attachments/assets/fd573cf1-0a4d-4e10-afaf-f5f3c15f7d1b)
- [Screen Holder STL files](https://github.com/BuzzLaiclere03/BallUS/tree/fc034d3da3b0548a86be4adbb80f8915077dc3d7/Gimbus%202000/Mecatronique/Ecran/V2)

### 🔹Complete mechanical model of the gimbal
![image](https://github.com/user-attachments/assets/9bf60bfc-ff8d-4f8c-a917-0553b0858208)

---

## 🖨️ 3D Printing Parameters

All parts are designed for PLA using FDM printing. Recommended parameters:
- **Walls**: 3  
- **Top Layers**: 5  
- **Bottom Layers**: 3  
- **Infill**: 8% cubic

> ❗ Note: The handle, base, and camera mount do **not** require supports. The arms **do** need supports near their base.
---

## 🧩 Assembly Instructions

1. Mount the OpenRB controller and IMU inside the handle using M3 screws.
2. Install the first XM430 motor in the handle.
3. Attach Arm1 to this motor using M2 screws.
4. Add the second XM430 motor to the end of Arm1 using M2.5 screws.
5. Attach Arm2 similarly and mount the final XL430 motor using M2.5 screws.
6. Fix the camera and its support using M2 screws.
7. For the electrical connections and further assembly, refer to the [⚡Electrical Section](Electrical).

---

🔗 STL files are available in the [Gimbus 2000/Mecatronique/V4](https://github.com/BuzzLaiclere03/BallUS/tree/ddb4dff3ed276ee2c41afeb3b61094a39731329f/Gimbus%202000/Mecatronique) directory on GitHub.