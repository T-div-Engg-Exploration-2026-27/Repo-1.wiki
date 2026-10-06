# _PERTINENT INFORMATION GATHERING_

## TOPIC: AUTOMATED GRASS CUTTING 

##  Introduction

Maintaining a lawn or garden requires regular grass cutting, which can be time-consuming and physically demanding when done manually. To overcome this problem, an Automatic Grass Cutting Machine can be developed to perform grass-cutting operations with less human involvement.

The proposed system combines a motor-driven cutting mechanism, controlled movement, power supply, and safety features to create a simple automated solution. The machine is designed to move over the grass-covered area while cutting the grass to a suitable height. Different mechanisms can be studied and selected for each function to obtain an efficient and practical design.

The main aim of this project is to reduce manual effort and make grass maintenance easier, faster, and more convenient. The concept can further be developed by incorporating features such as obstacle detection, automatic direction control, adjustable cutting height, and remote operation.
  # # EXISTING SOLUNTION FOR AUTOMATED GRASS CUTTING

What are the existing solutions for the problem?
The solutions available are:
 1. Manual Tools (Push Reel Mowers & Shears)
​How it works: Driven purely by human muscle. Pushing the mower spins cylindrical blades against a fixed knife edge like scissors.
​Best for: Small, flat lawns.

2.Gas-Powered Mowers (Push & Riding)
​How it works: Uses a 2-stroke or 4-stroke gasoline engine to rotate a heavy steel cutting blade at high speed.
​Best for: Large yards, thick vegetation, and multi-acre properties.

3.Remote-Controlled (RC) Mowers
​How it works: A motorized cutting deck on tracks or wheels controlled from a distance using a handheld joystick controller.
​Best for: Steep slopes, ditches, and hazardous terrain.

4.Autonomous Robotic Mowers
​How it works: Battery-powered micro-robots that navigate the lawn using boundary wires, GPS, or onboard AI cameras to trim grass automatically.
​Best for: Hands-free, scheduled lawn upkeep.                                                                                                                              
# INFORMATION COLLECTED BY VARIOUS SOURCE

## INFORMATION COLLECTED BY VARIOUS SOURCES

### Automated Grass Cutting

| Components / Parts Used | Mechanism / Working Principle Identified | Link |
|---|---|---|
| Arduino UNO / Microcontroller | Acts as the main control unit. It receives signals from sensors, processes the programmed instructions and controls the motors. | https://projecthub.arduino.cc/salmec/mowerino-0df1a2 |
| DC Gear Motor | Converts electrical energy into mechanical rotational motion and drives the wheels of the grass cutter. | https://projecthub.arduino.cc/salmec/mowerino-0df1a2 |
| Motor Driver (L298N) | Acts as an interface between the Arduino and motors. It controls the direction and speed of the motors. | https://www.hackster.io/salmec/mowerino-81b09e |
| Cutting Motor | Produces high-speed rotational motion required to rotate the grass-cutting blade. | https://manuals.plus/m/ce25aecba3118e7bd10d70b2b9013b7c0c21c422a9df704823cb01821c2d6c0a |
| Grass-Cutting Blade | Uses high-speed rotational motion to cut the grass. | https://www.hackster.io/salmec/mowerino-81b09e |
| Ultrasonic Sensor (HC-SR04) | Detects obstacles by transmitting ultrasonic waves and measuring the returning echo. | https://atl.aim.gov.in/ATL-Equipment-Manual/ultrasonic-sensor-module-hc-sr-04/ |
| Servo Motor | Provides controlled angular movement and can be used for sensor positioning or scanning. | https://manuals.plus/m/ce25aecba3118e7bd10d70b2b9013b7c0c21c422a9df704823cb01821c2d6c0a |
| Rechargeable Battery | Stores electrical energy and supplies power to the controller, sensors and motors. | https://www.sciencedirect.com/science/article/abs/pii/S2214785320332806 |
| PWM Speed Controller | Controls motor speed by varying the PWM duty cycle supplied to the motor. | https://industrialmonitordirect.com/blogs/knowledgebase/arduino-dc-motor-speed-control-with-pwm-programming |
| Chassis / Frame | Provides structural support for mounting the motors, battery, controller, sensors and cutting mechanism. | https://manuals.plus/m/5569c9f9cc6c3a26c875a8ca91484a75a7d242dccf9d40fcd254204550720fa1 |
| Wheels | Provide movement and allow the machine to move forward, backward and turn. | https://projecthub.arduino.cc/salmec/mowerino-0df1a2 |
| Emergency Stop Switch | Immediately stops the machine during an unsafe condition. | https://projecthub.arduino.cc/salmec/mowerino-0df1a2 |
| Relay Module | Switches high-power loads such as the cutting motor using a low-power control signal. | https://projecthub.arduino.cc/salmec/mowerino-0df1a2 |
| Voltage Sensor | Measures battery voltage and helps monitor the available power level. | https://projecthub.arduino.cc/salmec/mowerino-0df1a2 |
| Tilt / Angle Sensor | Detects excessive tilting and can be used to stop the cutting mechanism for safety. | https://www.hackster.io/salmec/mowerino-81b09e |
| Buzzer / LED Indicator | Provides audible and visual indications for operation, warnings and errors. | https://projecthub.arduino.cc/salmec/mowerino-0df1a2 |
| Bluetooth Module (HC-05) | Provides wireless communication between a mobile phone and the controller for remote operation. | https://www.sciencedirect.com/science/article/abs/pii/S2214785320332806 |
| IR / Boundary Sensor | Detects the boundary of the lawn and provides signals to the controller for navigation. | https://github.com/hamdenBrini/Autonomous-Robotic-Lawn-Mower |

### Components and Sub-Components Required

#### Mechanical Components
- Chassis / Frame
- Wheels
- Wheel Shafts
- Couplings
- Grass-Cutting Blade
- Blade Holder / Flange
- Motor Mounting Brackets
- Screws
- Nuts and Bolts
- Protective Blade Guard
- Height-Adjustment Mechanism

#### Electrical and Electronic Components
- Arduino UNO
- L298N Motor Driver
- DC Gear Motors
- Cutting Motor
- HC-SR04 Ultrasonic Sensor
- Servo Motor
- Rechargeable Battery
- Battery Holder
- Relay Module
- Main Power Switch
- Emergency Stop Switch
- Connecting Wires
- Connectors
- Voltage Regulator / Buck Converter
- LED Indicators
- Buzzer

#### Optional Automation Components
- HC-05 Bluetooth Module
- IR Sensors
- Tilt Sensor
- Wheel Encoder
- Boundary Sensor
- LCD Display
- Battery Voltage Sensor
     # What Direct Solutions Are Available for the Need Statements Given?

## 1. Husqvarna Automower® 430X NERA

**Description:** A heavy-duty commercial robotic mower designed for complex, multi-zone lawns, with radar-based smart object detection, electric height adjustment, and virtual boundary options.

## 2. Worx Landroid WR150 (L1500)

**Description:** A smart, cost-effective robotic mower designed for efficient autonomous grass cutting. It uses obstacle sensors and GPS-based features and can handle narrow passages.

## 3. Segway Navimow H-Series

**Description:** A wire-free autonomous lawn mower that uses a locating system to create virtual boundaries through a smartphone app and supports intelligent navigation.
 
       # References (IEEE Format)

[1] Husqvarna AB, “Husqvarna Automower® 430X NERA Technical Specifications,” Husqvarna Group, Stockholm, Sweden, Product Datasheet HVAM430X, 2023. [Online]. Available: https://www.husqvarna.com

[2] Mammotion Tech, “LUBA 2 AWD Series Robot Lawn Mower Specifications,” Mammotion Technology Co., Ltd., Shenzhen, China, Tech. Rep. M-LUBA2-2024, 2024. [Online]. Available: https://support.mammotion.com

[3] Segway Inc., “Segway Navimow H-Series User Manual and Product Specifications,” Segway-Ninebot Inc., Bedford, NH, USA, Manual V2.1, 2023. [Online]. Available: https://navimow.segway.com

[4] Positec Tool Corporation, “WORX WR150 Landroid L 20V Robotic Lawn Mower Manual,” WORX Tools, Charlotte, NC, USA, Doc. WR150-2021, 2021. [Online]. Available: https://www.worx.com    

  ## COMPONENT AND COST ESTIMATION

| Sl. No. | Component | Quantity | Approx. Cost (₹) |
|---|---|---|---:|
| 1 | Arduino Uno | 1 | ₹450 |
| 2 | DC Gear Motor | 2 | ₹500 |
| 3 | L298N Motor Driver | 1 | ₹150 |
| 4 | Grass Cutting DC Motor | 1 | ₹300 |
| 5 | Cutting Blade | 1 | ₹150 |
| 6 | Ultrasonic Sensor | 2 | ₹200 |
| 7 | Rechargeable Battery | 1 | ₹600 |
| 8 | Battery Holder | 1 | ₹100 |
| 9 | Robot Wheels | 4 | ₹300 |
| 10 | Chassis / Base Plate | 1 | ₹400 |
| 11 | Motor Mounts | 2 | ₹100 |
| 12 | On/Off Switch | 2 | ₹50 |
| 13 | Jumper Wires | 1 set | ₹100 |
| 14 | Connecting Wires | 1 set | ₹80 |
| 15 | Arduino USB Cable | 1 | ₹100 |
| 16 | LED Indicators | 3 | ₹30 |
| 17 | Buzzer | 1 | ₹20 |
| 18 | Nuts, Bolts & Screws | 1 set | ₹100 |
| 19 | Protective Blade Guard | 1 | ₹150 |
| 20 | Battery Charging Module | 1 | ₹100 |
| 21 | Fuse / Safety Fuse | 1 | ₹30 |
| 22 | Breadboard / PCB | 1 | ₹100 |
| 23 | Cable Ties | 1 pack | ₹50 |
| 24 | Miscellaneous Materials | — | ₹200 |                                                                                                                                                                                