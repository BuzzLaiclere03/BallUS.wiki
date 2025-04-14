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


<html>
<body>
<!--StartFragment--><h2 data-start="104" data-end="138" class="">⚡ Electrical Setup Instructions</h2>
<h3 data-start="140" data-end="171" class="">🔧 Connect Dynamixel Motors</h3>
<ul data-start="172" data-end="306">
<li data-start="172" data-end="226" class="">
<p data-start="174" data-end="226" class=""><strong data-start="174" data-end="189">Daisy-chain</strong> the motors.</p>
</li>
<li data-start="227" data-end="306" class="">
<p data-start="229" data-end="306" class="">Plug the motor cable into any <strong data-start="259" data-end="278">DYNAMIXEL (DXL)</strong> port on the <strong data-start="291" data-end="305">OpenRB-150</strong>.</p>
</li>
</ul>
<hr data-start="308" data-end="311" class="">
<h3 data-start="313" data-end="332" class="">🔌 Power Supply</h3>
<ul data-start="333" data-end="610">
<li data-start="333" data-end="403" class="">
<p data-start="335" data-end="403" class=""><strong data-start="335" data-end="353">Set the jumper</strong> on the OpenRB-150 to the <strong data-start="379" data-end="391">VIN(DXL)</strong> position.</p>
</li>
<li data-start="404" data-end="610" class="">
<p data-start="406" data-end="610" class="">Connect a <strong data-start="416" data-end="446">12V regulated power supply</strong> to the <strong data-start="454" data-end="461">VIN</strong> and <strong data-start="466" data-end="473">GND</strong> pins of the OpenRB using the <strong data-start="503" data-end="531">green terminal connector</strong>.<br data-start="532" data-end="535">
</li>
</ul>
<hr data-start="612" data-end="615" class="">
<h3 data-start="617" data-end="639" class="">🖥️ USB Connection</h3>
<p data-start="640" data-end="710" class="">Connect a <strong data-start="650" data-end="665">USB-C cable</strong> from your computer to the <strong data-start="692" data-end="706">OpenRB-150</strong> to:</p>
<ul data-start="711" data-end="817">
<li data-start="711" data-end="726" class="">
<p data-start="713" data-end="726" class="">Upload code</p>
</li>
<li data-start="727" data-end="756" class="">
<p data-start="729" data-end="756" class="">Monitor the serial output</p>
</li>
<li data-start="757" data-end="817" class="">
<p data-start="759" data-end="817" class="">Power the board logic only (<strong data-start="787" data-end="816">not sufficient for motors</strong>)</p>
</li>
</ul>
<hr data-start="819" data-end="822" class="">
<h3 data-start="824" data-end="849" class="">🧭 IMU (e.g., GY-521)</h3>
<div class="pointer-events-none relative left-[50%]! flex w-[100cqw] translate-x-[-50%] justify-center *:pointer-events-auto"><div class="tableContainer horzScrollShadows">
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


<html>
<body>
<!--StartFragment--><h2 data-start="104" data-end="138" class="">⚡ Electrical Setup Instructions</h2>
<h3 data-start="140" data-end="171" class="">🔧 Connect Dynamixel Motors</h3>
<ul data-start="172" data-end="306">
<li data-start="172" data-end="226" class="">
<p data-start="174" data-end="226" class=""><strong data-start="174" data-end="189">Daisy-chain</strong> the motors.</p>
</li>
<li data-start="227" data-end="306" class="">
<p data-start="229" data-end="306" class="">Plug the motor cable into any <strong data-start="259" data-end="278">DYNAMIXEL (DXL)</strong> port on the <strong data-start="291" data-end="305">OpenRB-150</strong>.</p>
</li>
</ul>
<hr data-start="308" data-end="311" class="">
<h3 data-start="313" data-end="332" class="">🔌 Power Supply</h3>
<ul data-start="333" data-end="610">
<li data-start="333" data-end="403" class="">
<p data-start="335" data-end="403" class=""><strong data-start="335" data-end="353">Set the jumper</strong> on the OpenRB-150 to the <strong data-start="379" data-end="391">VIN(DXL)</strong> position.</p>
</li>
<li data-start="404" data-end="610" class="">
<p data-start="406" data-end="610" class="">Connect a <strong data-start="416" data-end="446">12V regulated power supply</strong> to the <strong data-start="454" data-end="461">VIN</strong> and <strong data-start="466" data-end="473">GND</strong> pins of the OpenRB using the <strong data-start="503" data-end="531">green terminal connector</strong>.<br data-start="532" data-end="535">
</li>
</ul>
<hr data-start="612" data-end="615" class="">
<h3 data-start="617" data-end="639" class="">🖥️ USB Connection</h3>
<p data-start="640" data-end="710" class="">Connect a <strong data-start="650" data-end="665">USB-C cable</strong> from your computer to the <strong data-start="692" data-end="706">OpenRB-150</strong> to:</p>
<ul data-start="711" data-end="817">
<li data-start="711" data-end="726" class="">
<p data-start="713" data-end="726" class="">Upload code</p>
</li>
<li data-start="727" data-end="756" class="">
<p data-start="729" data-end="756" class="">Monitor the serial output</p>
</li>
<li data-start="757" data-end="817" class="">
<p data-start="759" data-end="817" class="">Power the board logic only (<strong data-start="787" data-end="816">not sufficient for motors</strong>)</p>
</li>
</ul>
<hr data-start="819" data-end="822" class="">
<h3 data-start="824" data-end="849" class="">🧭 IMU (e.g., GY-521)</h3>
<div class="pointer-events-none relative left-[50%]! flex w-[100cqw] translate-x-[-50%] justify-center *:pointer-events-auto"><div class="tableContainer horzScrollShadows">

IMU (e.g., GY-521) VCC → 3.3V or 5V on OpenRB

GND → GND

SCL → SCL (Pin D12)

SDA → SDA (Pin D11)

</div></div><!--EndFragment-->
</body>
</html>

IMU (e.g., GY-521) VCC → 3.3V or 5V on OpenRB

GND → GND

SCL → SCL (Pin D12)

SDA → SDA (Pin D11)

</div></div><!--EndFragment-->
</body>
</html>
