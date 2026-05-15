<div align="center">

# 👓 Smart Goggles for the Blind

![IoT](https://img.shields.io/badge/IoT-Smart%20Goggles-orange?style=for-the-badge)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![Embedded](https://img.shields.io/badge/Embedded-Systems-red?style=for-the-badge)
![Ultrasonic](https://img.shields.io/badge/Ultrasonic-Sensor-blueviolet?style=for-the-badge)
![Assistive](https://img.shields.io/badge/Assistive-Technology-green?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

**A wearable IoT device that helps visually impaired people navigate safely by detecting obstacles and alerting through vibration and sound.**

</div>

---

## 📖 About

**Smart Goggles for the Blind** is an IoT-based assistive wearable device built to improve the mobility and safety of visually impaired individuals. The goggles use ultrasonic sensors to detect obstacles in the user's path and immediately alert them through a buzzer and vibration motor — enabling obstacle-free navigation without any visual input.

This project was developed as part of an embedded systems course and aims to bridge the gap between technology and accessibility for differently-abled people.

---

## ⚙️ How It Works

```
[Ultrasonic Sensor] ──detects obstacle──► [Arduino]
                                              │
                          ┌───────────────────┤
                          │                   │
                    [Buzzer 🔔]        [Vibration Motor 📳]
                    (Audio Alert)      (Haptic Alert)
```

1. The **ultrasonic sensor** continuously emits sound waves and measures the reflected distance
2. When an object is detected within the **danger threshold distance**, the Arduino triggers an alert
3. The **buzzer** produces an audible beep and the **vibration motor** creates a tactile warning
4. Alert intensity increases as the obstacle gets closer

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔊 **Audio Alert** | Buzzer beeps when obstacle is nearby |
| 📳 **Haptic Feedback** | Vibration motor gives tactile warning |
| 📡 **Real-time Detection** | Ultrasonic sensor detects obstacles continuously |
| ⚡ **Low Power** | Optimized for battery-powered wearable use |
| 🕶️ **Wearable Design** | Mounted on goggle frame for hands-free use |
| 🔧 **Adjustable Threshold** | Detection distance can be configured in code |

---

## 🧰 Hardware Components

| Component | Purpose |
|---|---|
| **Arduino Uno / Nano** | Microcontroller brain |
| **HC-SR04 Ultrasonic Sensor** | Obstacle distance measurement |
| **Buzzer** | Audio alert output |
| **Vibration Motor** | Haptic/tactile feedback |
| **9V Battery + Holder** | Portable power supply |
| **Goggle Frame** | Wearable mounting structure |
| **Jumper Wires & Breadboard** | Circuit connections |

---

## 📐 Circuit Overview

| Arduino Pin | Connected To |
|---|---|
| `5V` | VCC of Ultrasonic Sensor |
| `GND` | GND of all components |
| `D9` | TRIG pin of HC-SR04 |
| `D10` | ECHO pin of HC-SR04 |
| `D11` | Buzzer (+) |
| `D12` | Vibration Motor (+) |

---

## 🗂️ Repository Contents

```
Smart-Goggles-for-Blind/
│
├── Smart Glass for Blind People-Project Report.pdf   # Full project report
├── Smart Glass for Blind.mp4                         # Hardware demo video
└── LICENSE
```

📄 **[View Full Project Report](Smart%20Glass%20for%20Blind%20People-Project%20Report.pdf)**  
🎥 **[Watch Demo Video](Smart%20Glass%20for%20Blind.mp4)**

---

## 🛠️ Software Setup

### Requirements
- Arduino IDE (v1.8+)
- No external libraries needed (uses built-in functions)

### Upload Steps
1. Open **Arduino IDE**
2. Connect Arduino via USB
3. Select correct **Board** and **Port** under `Tools`
4. Paste the code and click **Upload** ▶️

### Core Logic (Pseudocode)
```cpp
void loop() {
  distance = measureUltrasonic();
  
  if (distance < DANGER_THRESHOLD) {
    activateBuzzer();
    activateVibration();
  } else {
    deactivateAlerts();
  }
}
```

---

## 🔮 Future Improvements

- [ ] GPS module integration for location tracking
- [ ] Bluetooth connectivity to send alerts to caregiver's phone
- [ ] Multiple sensors (front, left, right) for 360° awareness
- [ ] Voice feedback instead of just buzzer
- [ ] AI-powered camera for object recognition
- [ ] Rechargeable battery with USB charging

---

## 📄 License

Licensed under the **MIT License** — see [LICENSE](LICENSE) for details.

---

## 👨‍💻 Author

**MD Naimur Rashid**  
Department of Internet of Things and Robotics Engineering  
University of Frontier Technology, Bangladesh (UFTB)

[![GitHub](https://img.shields.io/badge/GitHub-naimurhamim-181717?style=for-the-badge&logo=github)](https://github.com/naimurhamim)

---

<div align="center">
  <i>⭐ Star this repo if you find it helpful for assistive technology!</i>
</div>
