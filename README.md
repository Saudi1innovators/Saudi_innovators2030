<div align="center">

# Saudi Innovators 2030

This repository contains the documentation for the **Saudi Innovators 2030** team's robot for the **2026 World Robot Olympiad (WRO) Future Engineers** competition. The robot was designed and built by a team of three students.

</div>

---

## Table of Contents

- [The Team](#team)
- [Strategy of the Robot](#strategy)
  - [Open Round](#open)
  - [Obstacle Round](#obstacle)
- [How the Arduino Mega 2560 Was Utilized](#harduino)
- [Robot Components](#robotcomponents)
  - [Arduino Mega 2560](#arduinomega)
  - [ESP32](#esp32)
  - [HuskyLens 2](#huskylens)
  - [RN AI Robot Structure](#structure)
  - [Servo Motors](#smotors)
  - [DC Motor & Motor Driver](#dc)
  - [Differential Mechanism](#diff)
  - [DF Ultrasonic Sensors](#ussensor)
  - [DFRobot IMU (Gyro Sensor)](#gyro)
  - [LiPo Battery](#battery)
  - [Voltage Regulator](#vregulator)
  - [Laser Cutting](#lasercutting)
- [Source Code](#source-code)

---

## The Team <a id="team"></a>

<table>
  <tr>
    <td align="center" width="33%" valign="top">
      <img src="https://images.weserv.nl/?url=github.com/benjames7imar/Practice/raw/3c9782deecb8bf21a58e5a583c5fcd021925d552/Fahad.jpeg&w=220&h=220&fit=cover&mask=circle" width="160" alt="Fahad Al-Zughaibi" />
      <br />
      <h3>Fahad Al-Zughaibi</h3>
      <sub><b>Team Leader</b></sub>
      <br /><br />
      <b>Age:</b> 20<br />
      <b>University:</b> King Abdulaziz University<br />
      <b>Fun Fact:</b> ...
    </td>
    <td align="center" width="33%" valign="top">
      <img src="https://images.weserv.nl/?url=github.com/benjames7imar/Practice/raw/bef8898f0bb3494be66ec2c8e1f19820696e2cb2/Ali.jpeg&w=220&h=220&fit=cover&mask=circle" width="160" alt="Ali BinMahfooz" />
      <br />
      <h3>Ali BinMahfooz</h3>
      <sub><b>Engineering Portfolio</b></sub>
      <br /><br />
      <b>Age:</b> 18<br />
      <b>University:</b> King Abdulaziz University<br />
      <b>Fun Fact:</b> ...
    </td>
    <td align="center" width="33%" valign="top">
      <img src="https://images.weserv.nl/?url=github.com/benjames7imar/Practice/raw/dd0d96e82fb2a3a4f603fadafe8879ac02d2b65a/Yousef.jpeg&w=220&h=220&fit=cover&mask=circle" width="160" alt="Yousef Akram" />
      <br />
      <h3>Yousef Akram</h3>
      <sub><b>Github Manager</b></sub>
      <br /><br />
      <b>Age:</b> 18<br />
      <b>University:</b> King Abdulaziz University<br />
      <b>Fun Fact:</b> Shares the same birthday as Ali
    </td>
  </tr>
</table>

Our robot combines computer vision, sensor feedback, and intelligent control to navigate the field in both open and obstacle rounds.

| Run | Video Link |
| :--- | :--- |
| **Open Round** | [Watch on YouTube](https://youtu.be/sIp1ZEWcRbI?si=F1_LNhAGPGUjH0H0) |
| **Obstacle Round** | [Watch on YouTube](https://www.youtube.com/watch?v=BrrUHzlEZyI) |

---

## Strategy of the Robot <a id="strategy"></a>

### Open Round <a id="open"></a>

In the open round, the robot's task is to complete three full loops around the arena without colliding with walls. The HuskyLens 2 camera analyzes live frames (identifying blue and orange markers) to keep the robot on track and detect intersections. The Arduino Mega 2560 processes sensor data, utilizes the MPU6050 IMU for yaw/heading control, and manages URM09 ultrasonic sensors to maintain safe distances from walls and corners. A DC motor with encoder, BTS7960 driver, and steering servo provide precise movement, smooth turns, and consistent distance tracking at every corner.

### Obstacle Round <a id="obstacle"></a>

In the obstacle round, colored pillars (green and red) are placed along the path. The HuskyLens 2 processes the video, applies severity-based filtering, and identifies each pillar's color, position, and distance.

- **Green Pillar:** The Arduino Mega 2560 commands the steering servo and motor to turn left around the pillar.
- **Red Pillar:** The Arduino Mega 2560 commands the steering servo and motor to turn right around the pillar.

The Arduino Mega 2560 executes these instructions through the BTS7960 driver, DC motor, and steering servo, while the URM09 ultrasonic sensors (including rear sensors) confirm safe movement and clearance. This system allows the robot to complete its loops intelligently, reacting dynamically to obstacles.

---

## How the Arduino Mega 2560 Was Utilized in the Robot <a id="harduino"></a>

The ESP32 acts as the low-level controller, receiving commands from the Raspberry Pi and controlling the actuators.

- **Central Control:** Manages the main software loop to operate the robot and execute decision-making.
- **Vision:** Receives camera data (intersections and pillars) via UART.
- **Motion & Steering:** Controls the drive motor and servo via the BTS7960 driver.
- **Sensors & Navigation:** Reads the MPU6050 gyroscope to stabilize heading and URM09 sensors to avoid obstacles and center the robot in corridors.

---

## Robot Components <a id="robotcomponents"></a>

### Arduino Mega 2560 <a id="arduinomega"></a>

The Arduino Mega 2560 serves as the main controller. It receives data from the HUSKYLENS 2 and controls:

- DC motors for movement.
- Servo motors for steering.
- A buzzer for sound alerts. It also reads the MPU6050 gyro sensor to track heading and maintain accurate orientation.

| Attribute | Details |
| :--- | :--- |
| **Model / Spec** | Arduino Mega 2560 (ATmega2560) |
| **Interface** | UART, I2C, PWM |
| **Power** | 5V regulated |

### ESP32 <a id="esp32"></a>

Acts as the low-level microcontroller interfacing between high-level vision/processing and the robot's sensors and actuators.

| Attribute | Details |
| :--- | :--- |
| **Model / Spec** | ESP32 Development Board (Dual-core 32-bit, Wi-Fi/BLE) |
| **Interface** | UART, I2C, PWM |
| **Operating Voltage** | 3.3V logic (5V regulated input) |

### HUSKYLENS 2 <a id="huskylens"></a>

The HuskyLens 2 is an AI-powered machine vision sensor designed to act as both the "eyes and brain" for robotics and embedded systems.

- **Edge AI Processing:** It independently analyzes images to recognize colors, objects, lines, and faces, taking the computational load off the main microcontroller.
- **Click-to-Learn Training:** Using its built-in screen and buttons, it can learn to identify new objects or colors instantly without requiring external computers or complex programming.
- **Ready-to-Use Data:** It transmits processed results (X, Y coordinates, width, height, and IDs) directly to controllers like Arduino via UART or I2C, making it highly efficient for autonomous tasks for real-time image processing in robotics.

| Attribute | Details |
| :--- | :--- |
| **Model / Spec** | DFRobot HuskyLens 2 AI Vision Sensor |
| **Interface** | UART, I2C |
| **Operating Voltage** | 3.3V – 5.0V |
| **Detected Targets** | Blue/orange lane markers, green/red obstacle pillars |

### RN AI Robot Structure <a id="structure"></a>

- **Base Chassis & Rails:** Provides the lower perforated deck and main chassis rails that form the structural foundation of the robot.
- **Wheels & Drivetrain:** Supplies the pre-built wheels and geared drive hubs used for mobility and movement.
- **Mechanical Integration:** Offers a solid and reliable mounting platform for the motors and base structure, which was extended using custom laser-cut acrylic boards for our electronics deck, camera mast, and sensors.

| Attribute | Details |
| :--- | :--- |
| **Base Kit** | RN AI Robot Structure |
| **Custom Additions** | Laser-cut acrylic electronics deck, camera mast, sensor mounts |

### Servo Motors <a id="smotors"></a>

Used for steering and camera adjustments. Provide precise angular positioning.

| Attribute | Details |
| :--- | :--- |
| **Role** | Front wheel steering & camera angle adjustment |
| **Control Signal** | PWM |

### DC Motor & Motor Driver <a id="dc"></a>

Drive the robot's wheels, enabling forward and backward movement with closed-loop speed/distance feedback.

| Attribute | Details |
| :--- | :--- |
| **Motor Spec** | DC Geared Motor with Quadrature Encoder |
| **Motor Driver** | BTS7960 High-Current H-Bridge Motor Driver (up to 43A) |
| **Control** | PWM + Direction / Enable |

### Differential Mechanism <a id="diff"></a>

Ensures smooth turning by allowing rear wheels to rotate at different speeds. Improves cornering and stability.

| Attribute | Details |
| :--- | :--- |
| **Type** | Mechanical bevel-gear differential |
| **Position** | Rear drive axle |
| **Purpose** | Prevents wheel slip during tight corners and improves stability |

### DF Ultrasonic Sensors <a id="ussensor"></a>

Placed around the robot to provide *360° obstacle detection*. More accurate and stable than traditional ultrasonic modules.

| Attribute | Details |
| :--- | :--- |
| **Model / Spec** | 3x DFRobot URM09 Ultrasonic Sensors |
| **Interface** | I2C, Analog |
| **Operating Voltage** | 3.3V – 5.5V |

### DFRobot IMU (Gyro Sensor) <a id="gyro"></a>

Measures angular velocity and orientation, sending heading feedback to stabilize turns and straight-line driving.

| Attribute | Details |
| :--- | :--- |
| **Model / Spec** | DFRobot IMU Sensor (MPU6050 / 6-DOF Gyro + Accelerometer) |
| **Tracked Axis** | Yaw / Heading angle & angular velocity |
| **Interface** | I2C |
| **Operating Voltage** | 3.3V – 5V |

### LiPo Battery <a id="battery"></a>

A rechargeable battery serves as the primary power source for the entire system. It is carefully selected to provide enough current to support the controllers and multiple motors simultaneously. The capacity ensures that the robot can complete several rounds in competition without recharging.

| Attribute | Details |
| :--- | :--- |
| **Chemistry / Type** | Rechargeable Lithium Polymer (LiPo) Battery Pack |

### Voltage Regulator <a id="vregulator"></a>

Since the battery provides higher voltage than the sensors and controllers can handle, a voltage regulator is used to step it down to a stable 5V. This prevents electrical noise or power surges from damaging sensitive electronics such as the ESP32 and DF ultrasonic sensors.

| Attribute | Details |
| :--- | :--- |
| **Model / Spec** | DC-DC Step-Down Buck Converter / UBEC |
| **Output Voltage** | Regulated 5V |

### Laser Cutting <a id="lasercutting"></a>

A laser cutter was used to manufacture acrylic plates that serve as mounting bases for electronics. Acrylic was chosen for its rigidity and precision, ensuring that all sensors and boards remain firmly in place during high-speed movement.

| Attribute | Details |
| :--- | :--- |
| **Material** | Cast Acrylic Sheet |
| **Parts Cut** | Electronics mounting deck, HuskyLens 2 camera mast, ultrasonic mounts |

---

## Source Code

All source codes are available in the `src` directory.
