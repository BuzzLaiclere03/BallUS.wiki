# ⚡ Electrical Documentation

## ⚙️ 2.2.2 Motor System

- 3 Dynamixel motors:
  - **Yaw**: XM430 (most powerful, supports full structure)
  - **Pitch**: XM430
  - **Roll**: XL430 (smaller, only supports camera)

### 🔢 Motor Selection Rationale

- Dynamixel: integrated encoder and controller
- High precision and torque-to-weight ratio
- Torque calculations confirmed yaw motor is adequately sized

## 🎯 IMU – GY-521

- Combines gyroscope and accelerometer
- Positioned horizontally at the top of the handle
- Uses `MPU6050_light` library for easy access to Euler angles

## 🔌 Power & Communication

- Shared power for all motors
- Serial communication between OpenRB and Raspberry Pi

## 📊 Communication Block Diagram

![image](https://github.com/user-attachments/assets/864b149b-3b55-4eb7-860a-3228a0b4ba5b)

## 🧩 Assembly Instructions

1. 

## 📄 Resources

- [Electrical Schematics (PDF)](#)
- [Dynamixel Datasheets](#)
