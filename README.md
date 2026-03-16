# 🌱 AnnoyingPlant

AnnoyingPlant is a small robotic project built with Raspberry Pi that acts like an "annoying plant".
When the soil becomes dry, the robot starts searching for its owner and follows them until it gets attention.

The goal of the project is to explore human–robot interaction by creating a playful system that actively notifies the user when the plant needs water.

---

## 🚀 Features

- Soil moisture detection
- Autonomous movement with DC motors
- Obstacle avoidance using ultrasonic sensor
- Face recognition with Raspberry Pi Camera
- Robot follows the authorized user
- Interactive behavior instead of passive notifications

---

## 🧠 How it Works

1. The **soil moisture sensor** checks if the plant needs water.
2. If the soil is dry, the robot activates.
3. The **ultrasonic sensor** helps avoid obstacles while moving.
4. The **camera and OpenCV** detect and recognize the user.
5. The robot moves towards the owner to request watering.

---

## 🔧 Hardware Used

- Raspberry Pi 4 Model B
- Raspberry Pi Camera Module V3
- Soil Moisture Sensor (FC-28)
- Ultrasonic Sensor (HC-SR04)
- L298N Motor Driver
- 2x DC Motors
- Breadboard
- Resistors (1kΩ, 2kΩ)
- Jumper wires
- Battery pack

---

## 🖥️ Software & Libraries

- Python
- RPi.GPIO
- OpenCV
- Raspberry Pi OS
- libcamera / rpicam-still


---

## 🧪 Challenges

Some hardware and software issues appeared during development:

- A malfunctioning motor driver pin prevented backward movement
- Compatibility issues between Raspberry Pi OS and the camera
- Workaround using `rpicam-still` via Python subprocess

These challenges helped us develop practical debugging and engineering skills.

---

## 🔮 Future Improvements

Possible improvements for the project include:

- Servo motor for ultrasonic scanning
- Object detection (e.g. detect watering can)
- Rechargeable battery pack
- LED or sound notifications




