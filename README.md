# 📱 Bluetooth Controlled LED System (HC-05 & Arduino)

## 📌 Project Overview

This project is a Bluetooth-based LED control system built using an **HC-05 Bluetooth module** and an **Arduino**. The system allows wireless communication between a smartphone and the Arduino board.

By sending numeric commands (0–7) from a mobile device via Bluetooth, specific LEDs turn ON or OFF according to predefined logic.

The main purpose of this project is to demonstrate:

* Serial communication via Bluetooth
* Basic digital output control
* Conditional logic implementation
* Smartphone-to-microcontroller interaction

---

## ⚙️ How It Works

Four LEDs (Red, Yellow, Green, and Blue) are connected to the Arduino through a breadboard.

When a number between **0 and 7** is sent from the smartphone:

* Each LED responds to a specific pair of numbers.
* Even numbers turn the related LED **ON**
* Odd numbers turn the related LED **OFF**

### Control Logic:

| Number Sent -> LED Status |
| --------------------------|
| 0 → Red ON                |
| 1 → Red OFF               |
| 2 → Yellow ON             |
| 3 → Yellow OFF            |
| 4 → Green ON              |
| 5 → Green OFF             |
| 6 → Blue ON               |
| 7 → Blue OFF              |

This creates a simple but effective command-based wireless control mechanism.

---

## 🧰 Components Used

* Arduino Uno
* HC-05 Bluetooth module
* 4x LEDs 
* 4x 330Ω resistors
* 1x1KΩ resistors
* 1x2.2KΩ resistors
* Breadboard
* Jumper wires
* Smartphone with a Bluetooth terminal application