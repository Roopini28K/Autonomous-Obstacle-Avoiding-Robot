# Autonomous-Obstacle-Avoiding-Robot
An autonomous mobile robot developed using Arduino Uno, HC-SR04 ultrasonic sensor, and L293D motor driver. The system detects obstacles using ultrasonic distance measurement and automatically controls motor movement to avoid collisions.

---

**Project Overview**
The Autonomous Obstacle-Avoiding Robot is an embedded systems project designed to detect and avoid obstacles without human intervention.
The system uses an HC-SR04 ultrasonic sensor to measure the distance between the robot and nearby objects. The Arduino Uno processes the distance measurements and controls the DC motors through an L293D motor driver.
Based on the detected distance, the robot decides whether to move forward, stop, or change direction to avoid collisions.

---

**Objectives**
To develop an autonomous obstacle-avoiding robot.
To detect nearby obstacles using an ultrasonic sensor.
To measure distance using ultrasonic waves.

---

**Key Skills**
Arduino Uno
HC-SR04 Ultrasonic Sensor
L293D Motor Driver
Embedded C / Arduino Programming
Sensor Interfacing
DC Motor Control
Robotics
Embedded Systems

---

**Hardware Requirements**
Arduino Uno
HC-SR04 Ultrasonic Sensor
L293D Motor Driver IC
DC Gear Motors
Robot Chassis
Wheels
Battery / DC Power Supply
Jumper Wires
Breadboard

---

**Software Requirements**
Arduino IDE
Embedded C / Arduino C++
USB Programming Cable

---

**System Architecture**
The system consists of four major functional blocks:
Sensing Unit: HC-SR04 detects nearby obstacles by transmitting and receiving ultrasonic waves.
Processing Unit: Arduino Uno calculates the distance and makes movement decisions.
Motor Driver Unit: L293D receives control signals from Arduino and drives the DC motors.
Movement Unit: DC motors control the forward, backward, and turning movements of the robot.

---

**Working Principle**
The HC-SR04 ultrasonic sensor transmits an ultrasonic pulse. The pulse reflects from a nearby object and returns as an echo. The sensor provides an ECHO signal whose duration represents the distance travelled by the sound wave. Arduino Uno measures the ECHO pulse duration and calculates the distance. The measured distance is compared with a predefined obstacle detection threshold. If no obstacle is detected within the threshold, the robot continues moving forward. If an obstacle is detected, Arduino stops the motors and changes the robot's direction using the L293D motor driver. The robot continues moving after selecting a clear path.

---

**Technical Copcepts**
HC-SR04 Ultrasonic Sensor - The HC-SR04 measures distance using ultrasonic sound waves. It consists of a transmitter and receiver.
    Distance is calculated using:
        Distance = (Echo Time × Speed of Sound) / 2
    The division by two accounts for the outgoing and returning sound waves.
Arduino Uno - Arduino Uno is based on the ATmega328P microcontroller. It processes sensor signals, calculates distance, and generates control signals for the motor driver.
L293D Motor Driver - The L293D is a dual H-bridge motor driver IC. It allows the Arduino to control the direction and operation of two DC motors.
Embedded System Programming - The program continuously reads sensor data, evaluates obstacle proximity, and executes appropriate motor control instructions.

---

**Features**
Autonomous obstacle detection.
Real-time distance measurement.
Automatic motor control.
Collision avoidance.
Two-motor drive system.
Compact and cost-effective design.

---

**Applications**
Autonomous mobile robots.
Educational robotics projects.
Industrial material transportation.
Automated navigation systems.
Robotics research and development.

---

**Advantages**
Reduces human intervention.
Detects obstacles in real time.
Provides automatic navigation.
Demonstrates practical sensor interfacing.
Supports embedded system learning.

---

**Conclusion**
The Autonomous Obstacle-Avoiding Robot demonstrates the integration of ultrasonic sensing, embedded programming, and motor control. By combining the HC-SR04 sensor, Arduino Uno, and L293D motor driver, the system measures obstacle distance and automatically adjusts robot movement to avoid collisions. This project provides practical knowledge of real-time sensor interfacing, embedded system programming, and autonomous robotics.

---

**Developed by**
Roopini K
Dept of ECE
K.S. Rangasamy College of Technology
Tiruchengode
