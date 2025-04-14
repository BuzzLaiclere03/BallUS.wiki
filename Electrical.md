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

## 🎯 IMU – MP6050

- Combines gyroscope and accelerometer
- Positioned horizontally at the top of the handle
- Uses `MPU6050_light` library for easy access to Euler angles

## 🔌 Power & Communication

- Shared power for all motors
- Serial communication between OpenRB and Raspberry Pi

## 📊 Communication Block Diagram
![S4](https://github.com/user-attachments/assets/321dc7bd-be89-4dfd-a2e4-b6fd9a07bee6)


## 🧩 Assembly Instructions

1. Connect Dynamixel Motors
Daisy-chain the motors

Connect the motor cable to the DYNAMIXEL port on the OpenRB-150.

2. Power Supply

Put the jumper in the VIN(DXL) position on the OpenRB

Connect a 12V regulated power supply to the VIN and GND pins of the OpenRB (green connector).


3. USB Connection
Plug a USB-C cable from your computer to the OpenRB-150 for:

Uploading code

Serial monitoring

Power (for logic only — not sufficient for motors)

4. IMU (e.g., GY-521)
VCC → 3.3V or 5V on OpenRB

GND → GND

SCL → SCL (Pin D12)

SDA → SDA (Pin D11)
