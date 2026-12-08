<div align="center">

# Saudi Innovators 2030

This repository contains the documentation for the **Saudi Innovators 2030** team's robot for the **2026 World Robot Olympiad (WRO) Future Engineers** competition. The robot was designed and built by a team of three students.

</div>

---

## Table of Contents

- [The Team](#team)
  - [Team Photos](t-photos/Team_Pictures.md)
- [Strategy of the Robot](#strategy)
  - [Open Round](#open)
  - [Obstacle Round](#obstacle)
  - [Videos](video/video.md)
- [How the ESP32 Was Utilized](#hesp32)
- [Robot Components](#robotcomponents)
  - [Robot Pics](v-photos/Robot_Pictures.md)
  - [ESP32-WROOM-32D](#esp32)
    - [Circuit, Schematic & Pin Map](Circuit_Schematic_&_Pin_Map.md)
  - [HuskyLens V2](#huskylens)
  - [RN AI Robot Structure](#structure)
  - [Steering Servo](#smotors)
  - [DC Geared Motor, Encoder & L298/L298N Driver](#dc)
  - [Differential Mechanism](#diff)
  - [Ultrasonic Sensors (Front, Left, Right)](#ussensor)
  - [BNO055 IMU (Gyro Sensor)](#gyro)
  - [BMP280 Sensor](#bmp280)
  - [ST7789 TFT Display, Buzzer & Start Button](#ui)
  - [Battery / Power Supply](#battery)
  - [Voltage Regulator](#vregulator)
  - [Laser Cutting](#lasercutting)
    - [Laser Cut](models/Laser_Cut.md)
- [3D Design & CAD](#cad)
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
      <sub><b>Team Member</b></sub>
      <br /><br />
      <b>Age:</b> 18<br />
      <b>University:</b> King Abdulaziz University<br />
      <b>Fun Fact:</b> ...
    </td>
    <td align="center" width="33%" valign="top">
      <img src="https://images.weserv.nl/?url=github.com/benjames7imar/Practice/raw/dd0d96e82fb2a3a4f603fadafe8879ac02d2b65a/Yousef.jpeg&w=220&h=220&fit=cover&mask=circle" width="160" alt="Yousef Akram" />
      <br />
      <h3>Yousef Akram</h3>
      <sub><b>Team Member</b></sub>
      <br /><br />
      <b>Age:</b> 18<br />
      <b>University:</b> King Abdulaziz University<br />
      <b>Fun Fact:</b> Shares the same birthday as Ali
    </td>
  </tr>
</table>

> 📸 **[View Full Team Photos (Official & Funny)](t-photos/Team_Pictures.md)**

Our robot combines computer vision, sensor feedback, and intelligent control to navigate the field in both open and obstacle rounds.

| Run | Video Link |
| :--- | :--- |
| **Open Round** | [Watch on YouTube](https://youtu.be/sIp1ZEWcRbI?si=F1_LNhAGPGUjH0H0) |
| **Obstacle Round** | [Watch on YouTube](https://www.youtube.com/watch?v=BrrUHzlEZyI) |

---

## Strategy of the Robot <a id="strategy"></a>

### Open Round <a id="open"></a>

In the open round, the robot's task is to complete three full loops around the arena without colliding with walls. The HuskyLens V2 camera analyzes live frames (identifying BLUE and ORANGE markers) to keep the robot on track and detect intersections. The ESP32-WROOM-32D processes sensor data, utilizes the BNO055 IMU for yaw/heading control, and manages the front, left, and right ultrasonic sensors to maintain safe distances from walls and corners. A DC geared motor with encoder, L298/L298N driver, and steering servo provide precise movement, smooth turns, and consistent distance tracking at every corner.

### Obstacle Round <a id="obstacle"></a>

In the obstacle round, colored pillars (GREEN and RED) are placed along the path. The HuskyLens V2 processes the video, applies severity-based filtering, and identifies each pillar's color, position, and distance.

- **GREEN Pillar:** The ESP32 commands the steering servo and motor to turn left around the pillar.
- **RED Pillar:** The ESP32 commands the steering servo and motor to turn right around the pillar.

The ESP32 executes these instructions through the L298/L298N driver, DC geared motor, and steering servo, while the ultrasonic sensors confirm safe movement and clearance. This system allows the robot to complete its loops intelligently, reacting dynamically to obstacles.

---

## How the ESP32 Was Utilized in the Robot <a id="hesp32"></a>

The ESP32-WROOM-32D serves as the main controller and central brain of the robot, handling sensor fusion, decision-making, actuator control, Wi-Fi Dashboard, and OTA:

- **Central Control:** Reads sensors and camera data, calculates yaw angle, manages the main software loop, and runs Wi-Fi Dashboard and OTA
- **Vision:** Receives processed camera data (BLUE/ORANGE intersections and RED/GREEN pillars) from HuskyLens V2 via UART (RX=16, TX=17, 9600 baud)
- **Motion & Steering:** Drives the main DC motor via L298/L298N (ENA=25, IN1=18, IN2=19) and commands the steering servo on GPIO 27 (Center ≈ 87°, Left ≈ 104°, Right ≈ 68°)
- **Sensors & Navigation:** Reads BNO055 IMU (I²C: SDA=21, SCL=22, address 0x28) for yaw/90° turns/stall detection, BMP280 on the same I²C bus, encoder pins (A=34, B=35) for linear distance, and Front (GPIO 32), Left (GPIO 33), and Right (GPIO 23) ultrasonic sensors

---

## Robot Components <a id="robotcomponents"></a>

> 🤖 **[View Robot Pics (Front, Back, Top, Bottom, Right, Left)](v-photos/Robot_Pictures.md)**

### ESP32-WROOM-32D <a id="esp32"></a>

Main controller for the robot: reads sensors and camera, calculates yaw angle, controls the motor and servo, and runs the Wi-Fi Dashboard and OTA.

> 🔌 **[View Circuit Diagram, Schematic & Pin Map](Circuit_Schematic_&_Pin_Map.md)**

| Attribute | Details |
| :--- | :--- |
| **Model / Spec** | ESP32-WROOM-32D |
| **Quantity** | 1 |
| **Connection** | Main board |

### HuskyLens V2 <a id="huskylens"></a>

Smart camera for recognizing BLUE / ORANGE intersections and RED / GREEN pillars, using object dimensions to estimate distance and size.

| Attribute | Details |
| :--- | :--- |
| **Model / Spec** | HuskyLens V2 |
| **Quantity** | 1 |
| **Connection** | UART: RX=16, TX=17, 9600 baud |

### RN AI Robot Structure <a id="structure"></a>

- **Base Chassis & Rails:** Provides the lower perforated deck and main chassis rails that form the structural foundation of the robot
- **Wheels & Drivetrain:** Supplies the pre-built wheels and geared drive hubs used for mobility and movement
- **Mechanical Integration:** Offers a solid and reliable mounting platform for the motors, steering linkage, and base structure

| Attribute | Details |
| :--- | :--- |
| **Model / Spec** | Robot Chassis + Wheels + Steering Linkage |
| **Quantity** | 1 set |
| **Connection** | Mechanical |

### Steering Servo <a id="smotors"></a>

Steers the robot's wheels left and right like a car steering system (baseline angles ≈ Center: 87°, Left: 104°, Right: 68°).

| Attribute | Details |
| :--- | :--- |
| **Model / Spec** | Steering Servo |
| **Quantity** | 1 |
| **Connection** | GPIO 27 |

### DC Geared Motor, Encoder & L298/L298N Driver <a id="dc"></a>

Drives the robot forward and backward via the L298/L298N driver (direction and PWM speed), while the encoder measures linear distance accurately (not used as the primary turn-angle reference).

| Attribute | Details |
| :--- | :--- |
| **DC Geared Motor (Qty: 1)** | Driven via L298 / L298N |
| **Motor Encoder (Qty: 1)** | Encoder A=34, B=35 |
| **L298 / L298N Driver (Qty: 1)** | ENA=25, IN1=18, IN2=19 |

### Differential Mechanism <a id="diff"></a>

Ensures smooth turning by allowing rear wheels to rotate at different speeds. Improves cornering and stability.

| Attribute | Details |
| :--- | :--- |
| **Type** | Mechanical bevel-gear differential |
| **Position** | Rear drive axle |
| **Purpose** | Prevents wheel slip during tight corners and improves stability |

### Ultrasonic Sensors (Front, Left, Right) <a id="ussensor"></a>

Measures distances to the front (intersection conditions, wall approach, front protection) as well as the left and right sides to assist with path alignment and wall avoidance.

| Attribute | Details |
| :--- | :--- |
| **Ultrasonic Sensor – Front (Qty: 1)** | GPIO 32 |
| **Ultrasonic Sensor – Left (Qty: 1)** | GPIO 33 |
| **Ultrasonic Sensor – Right (Qty: 1)** | GPIO 23 |

### BNO055 IMU (Gyro Sensor) <a id="gyro"></a>

Measures robot heading and yaw for path stabilization, 90° turns, returning to corridor heading, and detecting stuck/stall states.

| Attribute | Details |
| :--- | :--- |
| **Model / Spec** | BNO055 IMU |
| **Quantity** | 1 |
| **Connection** | I²C: SDA=21, SCL=22, Address 0x28 |

### BMP280 Sensor <a id="bmp280"></a>

Measures atmospheric pressure and temperature on the shared I²C bus.

| Attribute | Details |
| :--- | :--- |
| **Model / Spec** | BMP280 |
| **Quantity** | 1 |
| **Connection** | I²C: SDA=21, SCL=22 |

### ST7789 TFT Display, Buzzer & Start Button <a id="ui"></a>

Provides on-robot status and run/mission telemetry on the display, start/end/alert tones via the buzzer, and manual mission start without needing a computer or dashboard.

| Attribute | Details |
| :--- | :--- |
| **ST7789 TFT 240×280 (Qty: 1)** | SCK=26, MOSI=4, CS=15, DC=5 |
| **Buzzer (Qty: 1)** | GPIO 14 |
| **Start Push Button (Qty: 1)** | GPIO 13 |

### Battery / Power Supply <a id="battery"></a>

Supplies appropriate power to the controller, motor, servo, and sensors so the robot can complete rounds reliably.

| Attribute | Details |
| :--- | :--- |
| **Model / Spec** | Battery / Power Supply |
| **Quantity** | 1 |
| **Connection** | According to the power system used |

### Voltage Regulator <a id="vregulator"></a>

Since the battery provides higher voltage than the sensors and controllers can handle, a voltage regulator is used to step it down to a stable 5V. This prevents electrical noise or power surges from damaging sensitive electronics such as the ESP32 and ultrasonic sensors.

| Attribute | Details |
| :--- | :--- |
| **Model / Spec** | DC-DC Step-Down Buck Converter / UBEC |
| **Output Voltage** | Regulated 5V |

### Laser Cutting <a id="lasercutting"></a>

A laser cutter was used to manufacture a single gear for the robot.

> ⚙️ **[View Laser Cut Details](models/Laser_Cut.md)**

| Attribute | Details |
| :--- | :--- |
| **Parts Cut** | Gear |

---

## 3D Design & CAD <a id="cad"></a>

All custom 3D models, sensor brackets, and CAD files are available in the **[3D Design & CAD](models/3D_Design_&_CAD.md)** directory.

---

## Source Code <a id="source-code"></a>

All source codes are available in the **[src](src/)** directory.
