# 4-Legged Robot Controlled via BLE (ESP32)

A **Bluetooth Low Energy (BLE) based 4-legged robotic system** designed to demonstrate real-time motor control, embedded mobility, and wireless command execution using an ESP32 microcontroller.

---

## 📌 Project Overview

This project focuses on building a **BLE-controlled 4-legged robot** that can perform basic movements such as **forward, backward, left, right, and stop**, using commands sent from a mobile application. The ESP32 processes BLE commands and drives multiple DC motors through an L293D motor driver.

The project demonstrates core concepts of **embedded systems, robotics, and wireless communication**.

---

## 🎯 Objectives

* Control a robot wirelessly using **Bluetooth Low Energy (BLE)**
* Explore **real-time motor control**
* Demonstrate **embedded mobility and robotics fundamentals**
* Gain hands-on experience with **ESP32 and motor drivers**

---

## ⚙️ System Architecture

* **Mobile App (Arduino Car App)** → Sends BLE commands
* **ESP32** → Receives and decodes commands
* **L293D Motor Driver** → Drives DC motors
* **DC Motors** → Enable robot movement

---

## 🧩 Components Used

| Component          | Quantity    | Purpose                           |
| ------------------ | ----------- | --------------------------------- |
| ESP32 Dev Board    | 1           | BLE communication & motor control |
| L293D Motor Driver | 1           | Drives DC motors                  |
| DC Motors          | 4           | Movement of robot legs            |
| Chassis / Wheels   | 1 set       | Structural support                |
| Battery (12V)      | 1           | Power supply                      |
| Jumper Wires       | As required | Connections                       |

---

## 🔌 Pin Configuration (ESP32 → L293D)

* Motor Pair 1: GPIO **32, 33**
* Motor Pair 2: GPIO **26, 25**
* Motor Pair 3: GPIO **2, 27**
* Motor Pair 4: GPIO **12, 13**

Motor driver outputs are connected to individual DC motors.
Proper voltage regulation ensures safe operation of ESP32 and motors.

---

## 🧠 Working Principle

1. User sends movement commands via BLE mobile app
2. ESP32 receives and decodes the command
3. Corresponding GPIO pins are activated
4. L293D drives the motors accordingly
5. Robot performs the desired movement

### Supported Commands

* **F** → Forward
* **B** → Backward
* **L** → Left
* **R** → Right
* **S** → Stop

---

## 🧪 Challenges Faced

* **Bluetooth stability issues** → Resolved by optimizing connection handling
* **Code debugging** → Solved through testing and faculty guidance
* **Power management** → Improved using regulated Li-ion battery

---

## 📚 Learning Outcomes

* Understanding **robotic movement and control**
* Hands-on experience with **ESP32 programming**
* Implementation of **wireless BLE communication**
* Improved **problem-solving and debugging skills**

---

## 🚀 Future Scope

* Obstacle avoidance using **ultrasonic / IR sensors**
* Line-following capability
* Environmental sensing (temperature, gas, humidity)
* Wi-Fi based remote control
* Enhanced mobile app interface
* Solar-powered charging system

---

## 👩‍💻👨‍💻 Team Members

* **Deep Narayan Yadav**
* **Aditi Karn**
* **Kirti Singh**
* **Mansi**

**Institution:** ABES Engineering College

---

## 📷 Demo & Glimpses

> Demo images and videos can be found in the repository files.

---

## ⭐ Acknowledgment

This project was developed as part of academic learning to strengthen practical knowledge in **robotics and embedded systems**.

---

