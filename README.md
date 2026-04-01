# Arduino Line-Following Robot

## 📌 Project Overview
This repository contains the full source code, schematics, and design documentation for a classic four-wheeled Line-Following Robot based on the Arduino Uno microcontroller.

This project is an excellent introduction to embedded systems, sensors, and basic motor control. The robot uses an array of infrared (IR) sensors to distinguish between a dark line (electrical tape) and a light-colored floor, automatically navigating a predefined path.

---

## 📸 Prototype Showcase
Here is the current operational prototype. It features a transparent acrylic chassis, an ultrasonic sensor for potential obstacle avoidance (though currently not utilized in the core line-following logic), a custom IR sensor array bumper, and a dedicated dual-power supply system.
![photo_2026-04-01_11-06-08](https://github.com/user-attachments/assets/11b3561d-967d-48ba-8105-bec54bd09ccc)
![photo_2026-04-01_11-06-02](https://github.com/user-attachments/assets/172b25d2-c1b7-4458-8968-5f7d5e2b60d9)

<p align="center">
  <img src="path/to/your/image.jpg" alt="Line Following Robot Prototype" width="600">
  <br>
  <em>Figure 1: High-angle view of the assembled robot on the test track. Note the dual-battery setup (9V for logic, Li-ion pack for motors).</em>
</p>

*Figure 1 Note: Visible components include the Arduino Uno R3, L298N motor driver, breadboard for power distribution, specific rainbow jumper cables, and the IR sensor array with blue potentiometers for sensitivity tuning.*

---

## ✨ Key Features
* Precise Line Tracking: Utilizes a multi-sensor IR array for accurate path following.
* Dual-Power System: Separates microcontroller logic power (9V) from motor power (Li-ion pack) to prevent voltage drops and system resets.
* Adjustable Sensitivity: Features on-board potentiometers for each IR sensor to calibrate for different floor/tape reflectance and ambient light conditions.
* Four-Wheel Drive (4WD): Provides high maneuverability and stability.

---

## 🛠️ Hardware Requirements
The prototype shown in Figure 1 is built with the following components:

| Component | Description | Quantity |
| :--- | :--- | :--- |
| Microcontroller | Arduino Uno R3 | 1 |
| Motor Driver | L298N Dual H-Bridge Module | 1 |
| Sensors | 5-Channel TCRT5000 IR Sensor Array Module | 1 |
| Ultrasonic Sensor | HC-SR04 (Mounted for future use) | 1 |
| Logic Battery | 9V Alkaline Battery with snap connector | 1 |
| Motor Batteries | 2x 18650 Li-ion 3.7V (7.4V total) with holder | 1 |
| Motors | 6V-12V DC Geared Motors | 4 |
| Chassis | Clear 2-Layer Acrylic Chassis Kit | 1 |
| Misc | Mini Breadboard, M/M & M/F Jumper Wires, wheels | Varies |

---

## 💻 Software & Installation

### Prerequisites
* Arduino IDE installed on your computer.
* Libraries: None required for basic line following (core Arduino functions are sufficient).

### Steps
1.  Clone the Repository:
   
    git clone [https://github.com/shekhar-fixes/Arduino-Line-Following-Robo.git](https://github.com/shekhar-fixes/Arduino-Line-Following-Robo.git)
    
2.  Open the Code: Launch Arduino IDE and open the Line_Follower.ino file from the /firmware directory.
3.  Configure Pinout (If different): Check the top of the sketch to verify the pin assignments match your wiring.
   
    // Example pin config
    const int motor1Dir1 = 2; // IN1
    const int motor1Dir2 = 3; // IN2
    // ...etc...
    
4.  Upload: Connect your Arduino Uno via USB and upload the sketch.

---

## 🔌 Wiring Diagram (Schematic)
A detailed wiring diagram is provided below. Ensure common ground between the two power sources.

<p align="center">
  <img src="path/to/your/schematic.png" alt="Project Wiring Schematic" width="600">
  <br>
  <em>Figure 2: System Wiring Schematic. (Note: Grounds of the 9V and 7.4V packs must be connected to the Arduino GND).</em>
</p>

---

## 🚀 Usage & Calibration
Once the code is uploaded and the robot is placed on a track:

1.  Power On: Connect both the 9V and Li-ion battery packs. The internal power indicator LEDs on the L298N and Arduino should illuminate, and the red power indicator on the breadboard will glow.
2.  Calibrate Sensors: This is crucial. Adjust the blue potentiometers on the front IR sensor module using a small screwdriver while the robot is over the dark tape. The LEDs above each sensor should switch states when they cross from light floor to dark tape.
3.  Place on Track: Set the robot down with the black line running centered under the IR array. It should begin moving automatically.

---

## 📈 Future Improvements
* Integrate the mounted ultrasonic sensor for collision avoidance.
* Implement a speed control (PWM) algorithm to allow smoother cornering.
* Add a power switch for easier operation.
* Replace the breadboard distribution with a custom PCB for a cleaner build.

---

## 📄 License
This project is licensed under the MIT License - see the LICENSE file for details.

## 🤝 Contributing
Contributions are welcome! Please feel free to submit a Pull Request.

## 📧 Contact
For questions or suggestions, please open an issue or contact [Shekhar Mondal] at [shekhar241001001297@technoindiaeducation.com].
