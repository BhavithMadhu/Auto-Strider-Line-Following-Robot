# 🤖 AutoStrider — Line Following Robot

A smart Arduino-based line-following robot with both real-world prototype implementation and online simulation.

Built and tested as a collaborative academic project at Amrita Vishwa Vidyapeetham.

---

## 🌐 Simulation Link

🔗 Try the simulation here:

[AutoStrider — Tinkercad Simulation](PASTE_YOUR_LINK_HERE)

---

## 🧩 Overview

AutoStrider is an intelligent line-following robot capable of autonomously following a black track using IR sensors.

The robot is powered by an Arduino UNO and uses an L293D H-Bridge motor driver for directional control.

The project was implemented both in simulation (Tinkercad) and as a physical prototype to validate real-world performance.

---

## 👥 Contributors

Developed collaboratively as a group academic project.

---

## ⚙️ Features

- Dual IR sensor module for line detection
- Directional control using L293D motor driver
- PWM-based speed control for smooth movement
- Autonomous line tracking logic
- Simulation and real hardware implementation

---

## 🧠 Working Principle

Two IR sensors continuously scan the surface below.

- Black surfaces reflect less IR light
- Sensor outputs LOW when black line is detected

### Movement Logic

| Left Sensor | Right Sensor | Action |
|---|---|---|
| LOW | LOW | Move Forward |
| LOW | HIGH | Turn Right |
| HIGH | LOW | Turn Left |
| HIGH | HIGH | Stop |

---

## 🧰 Components Used

| Component | Quantity | Description |
|---|---|---|
| Arduino UNO | 1 | Main microcontroller |
| IR Sensor Module | 2 | Detects black line |
| L293D Motor Driver | 1 | Controls motor direction |
| DC Motors + Wheels | 2 | Motion mechanism |
| Robot Chassis | 1 | Base platform |
| Power Supply | 1 | Motor and logic power |
| Connecting Wires | — | Circuit connections |

---

## 🔌 Circuit Connections

| Arduino Pin | Connection | Description |
|---|---|---|
| D11 | IR Sensor (Right) | Line detection |
| D12 | IR Sensor (Left) | Line detection |
| D6 | Enable Right Motor | PWM speed control |
| D7, D8 | Right Motor Direction | Direction control |
| D5 | Enable Left Motor | PWM speed control |
| D9, D10 | Left Motor Direction | Direction control |

> ⚠️ Common ground must be shared between Arduino and motor driver power supply.

---

## 🧾 Code

Main Arduino sketch:

```text
code/Autostrider.ino
```

The program:
- reads IR sensor values
- determines robot direction
- controls motors using PWM signals

---

## 🚀 How to Run

1. Open `Autostrider.ino` in Arduino IDE
2. Connect Arduino UNO via USB
3. Select the correct board and COM port
4. Upload the code
5. Open Serial Monitor (9600 baud)
6. Place robot on black line track

The robot should now follow the line autonomously.

---

## 🔧 Calibration Tips

- Adjust motor speeds for balanced movement
- Keep sensors 0.5–1 cm above track
- Use matte black tape for better contrast

---

## 🎯 Future Enhancements

- PID control for smoother turning
- Bluetooth-based manual control
- Obstacle avoidance using ultrasonic sensors
- Battery monitoring system

---

## 📜 License

This project is licensed under the MIT License.
