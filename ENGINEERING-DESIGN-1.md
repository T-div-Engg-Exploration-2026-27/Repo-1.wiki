
##  **_NEED STATEMENTS_**
***
## **3.1 . QUESTION AND ANSWER**



| No. | Questions | Answers | Objective | Function | Constraint |
|---:|---|---|:---:|:---:|:---:|
| 1 | Should the machine be portable? | Yes, it should be portable and easy to carry. | Yes | — | — |
| 2 | Should the machine be user-friendly? | Yes, it should be simple and convenient to use. | — | Yes | — |
| 3 | What is the maximum budget for the machine? | The budget should be around 8000. | — | — | Yes |
| 4 | What should be the approximate size of the machine? | The dimensions should be compact and suitable for garden and home use. | Yes | — | — |
| 5 | Should the machine be easy to operate? | Yes, it should require minimal user effort and have simple controls. | — | — | Yes |
| 6 | Should the machine be lightweight? | Yes, it should be lightweight and easy to handle. | Yes | — | — |
| 7 | What is the main purpose of the machine? | To cut grass automatically around plants and small garden beds. | — | Yes | — |
| 8 | How should the machine indicate the completion of grass cutting? | It should give an alert when grass cutting is completed. | — | Yes | — |
| 9 | Should the cutting height be adjustable? | Yes, it should be adjustable and suitable for different grass lengths. | — | — | Yes |
| 10 | What is the main purpose of the machine? | To cut grass automatically around plants and small garden beds. | — | Yes | — |
| 11 | What is the warranty of the machine? | Warranty of 1 year. | — | — | Yes |
| 12 | How is the machine controlled? | Automatically by a controller. | — | Yes | — |
| 13 | Does the machine move? | Yes, it moves. | Yes | — | — |
| 14 | Does the machine require wheels? | Yes, it requires wheels. | — | — | Yes |
| 15 | How should the grass be cut? | It should be cut uniformly. | — | Yes | — |
| 16 | How much grass should it cut at a time? | It depends on the blade. | — | Yes | — |
| 17 | Is a sensor used to detect obstacles? | Yes, it requires a sensor. | Yes | — | — |
| 18 | Is the machine safe to use? | Yes, it is safe to use. | — | Yes | — |


***

# ** 3.2 BASIC SURVEY AND REQUIREMENTS:**
An automatic grass cutter is an autonomous robotic system assigned to maintain lawns without human intervention by integrating  electric drive      motors, rotary cutting blades, and smart sensors . It navigates using boundary wires, obstacle detection sensors like ultrasonic and tilt modules to ensure safety and precise path planning. Key functional requirements include a high-capacity lithium battery or solar power system, high torque BLDC motors and automated return-to-dock capabilities for continuous maintenance and natural mulching.

***

## **3.3 . IDENTIFYING CLIENTS OBJECTIVES:**
* To cut grass automatically around plants and small garden beds.
* To reduce human efforts required for cutting grass.
* To design a portable and lightweight machine.
* To make the machine user-friendly and simple to control.
* To make grass cutting safer and more convenient.

***

## **PROBLEM DEFINITION VERSION 1.1:**
The main objectives are to make the grass cutter portable, compact, safe, energy efficient, reliable, and easy to handle. It should automatically            move and cut grass around plants and small garden areas, detect obstacles , maintain a suitable cutting height, and reduce the effort required from the user. It should provide uniform grass cutting, minimize damage to nearby plants, operate with low noise and vibration, improve cutting efficiency, and reduce the time required for grass maintenance. The system should also be simple to maintain and suitable for small gardens and plant nursery environments.   

## **3.4 . IDENTIFY CONSTRAINTS:**
* The budget should be around 8000.
* The machine should have 1 year warranty.
* The machine should be compact in size.
* It should require wheels to move.
* The machine should not be too noisy during operation.


***

## **PROBLEM DEFINITION VERSION 1.2**
The main objectives are to make the grass cutter portable, compact, safe, energy efficient, reliable, and easy to handle. It should automatically            move and cut grass around plants and small garden areas, detect obstacles , maintain a suitable cutting height, and reduce the effort required from the user. It should provide uniform grass cutting, minimize damage to nearby plants, operate with low noise and vibration, improve cutting efficiency, and reduce the time required for grass maintenance. The system should also be simple to maintain and suitable for small gardens and plant nursery environments.
The main constraints include a limited budget of around ₹8,000, compact machine size, limited battery capacity, limited cutting width, requirement of suitable wheels, adjustable cutting-height limitations, safety requirements, weight limitations, and the need for sufficient space to accommodate the grass-cutting mechanism and other components. Additional constraints include limited ESP32 processing/control capability, restricted operating time, uneven ground conditions, obstacle-detection range, availability of components. The machine should also remain stable while operating and should not cause damage to nearby plants. 


## **3.3 . ESTABLISH FUNCTIONS:**
* The machine moves around with wheels.
* Detects obstacles using sensors.
* Cuts grass uniformly.
* Adjusts the grass cutting height.
* Uses a controller for automatic operation.


***

# _PROBLEM DEFINITION 1.3_
The main objectives are to make the grass cutter portable, compact, safe, energy efficient, reliable, and easy to handle. It should automatically            move and cut grass around plants and small garden areas, detect obstacles , maintain a suitable cutting height, and reduce the effort required from the user. It should provide uniform grass cutting, minimize damage to nearby plants, operate with low noise and vibration, improve cutting efficiency, and reduce the time required for grass maintenance. The system should also be simple to maintain and suitable for small gardens and plant nursery environments.
The main constraints include a limited budget of around ₹8,000, compact machine size, limited battery capacity, , requirement of suitable wheels, adjustable cutting-height limitations, safety requirements, weight limitations, and the need for sufficient space to accommodate the grass-cutting mechanism and other components. Additional constraints include limited ESP32 processing/control capability, restricted operating time, uneven ground conditions, obstacle-detection range. The machine should also remain stable while operating and should not cause damage to nearby plants.
The main functions are to move automatically, cut grass uniformly, detect obstacles, control the cutting mechanism, maintain the required cutting height, operate through a controller, indicate completion of cutting, and work continuously using a rechargeable power source. It should also provide convenient and simple operation for the user. The system should control the speed and direction of movement, rotate the cutting blades through a motor and gear mechanism, stop or change direction when an obstacle is detected, and provide stable movement on the ground. It should also collect or direct the cut grass appropriately and allow easy access for cleaning and maintenance. 
