# Smart Building Monitoring, Security and Alert System

**Design and development of a low-cost, IoT-based ESP32 system that monitors a small building and alerts the guard**

![Status](https://img.shields.io/badge/status-proposal-6f906f)
![Course](https://img.shields.io/badge/course-HCI%20%C2%B7%20AIUB-4f6f52)
![Hardware](https://img.shields.io/badge/hardware-4%20%C3%97%20ESP32-E7352C?logo=espressif&logoColor=white)
![Budget](https://img.shields.io/badge/budget-under%20BDT%2010%2C000-8a7a52)

> [!NOTE]
> This repository holds the **project proposal** and its **reference papers**. The hardware, firmware and dashboard are not built yet and will be added here as the project goes on.

<p align="center">
  <img src="docs/building-animation.gif" width="100%" alt="Animated 3D view of the building: ESP32 nodes in the kitchen, pump room and main gate send readings to the guard-room hub; the roof tank fills and the pump stops, gas is detected in the kitchen, the gate is forced at night, and each alert appears on the guard's OLED screen and in Telegram until the guard presses ACK.">
  <br><sub>How the system works inside the building: normal reporting → water tank warning → gas alert → gate forced at night → guard acknowledges.</sub>
</p>

📄 **Full proposal (PDF):** [docs/HCI_Project_Proposal_G07.pdf](docs/HCI_Project_Proposal_G07.pdf)

| | |
|---|---|
| **Course** | Human–Computer Interaction (HCI), Section E |
| **Group** | 07 |
| **Department** | Computer Science, American International University-Bangladesh (AIUB) |
| **Team** | S.M. Rahatul Islam · Adnan Raad · Jannatul Afrin · Mohaimenur Rahman Mahin |

## Contents

- [The problem](#the-problem)
- [Motivation](#motivation)
- [Proposed system](#proposed-system)
- [Features](#features)
- [References](#references)

## The problem

Most small buildings in Bangladesh, such as apartments and campus buildings, expect a single guard to watch the gate, the water tank, the pump room, the stairs and the people coming in. Problems rarely happen in front of the guard. An overflowing roof tank, a leaking pipe in the utility room, gas or smoke building up, or someone opening a back window at night can all go unnoticed for a long time.

Where monitoring exists, it is usually split across several devices that only show sensor values. The guard has no overall view of the building, and nothing tells him how serious a problem is, where it happened or what to check. Commercial building management systems solve this, but they are far too expensive and complex for small buildings.

The project addresses three issues:

| Issue | What it means |
|---|---|
| **No overall view of the building** | There is no single system covering water, environment, electrical, structural, weather and security conditions. |
| **Unusable data** | Sensors give raw values that do not tell the guard what happened, where, how serious it is or what to check first. |
| **Not affordable** | Integrated monitoring systems cost too much for small buildings and student-scale projects. |

## Motivation

Low-cost ESP32 boards now make it possible to monitor a whole building for under BDT 10,000. Recent studies show that ESP32 boards sense and report reliably. They have been used for:

- indoor air quality (Bakare & Abubaker, 2026)
- multiple environmental sensors with early warning (Ariyanto et al., 2026)
- water tanks (Irhadtanto et al., 2026)
- structural vibration (Lee et al., 2025)
- fire risk (Minh, 2025)
- door access with Telegram notifications (Reza & Ayuningtyas, 2026)
- solar power with OLED and Telegram notifications (Madjowa et al., 2026)

Almost all of these projects focus on a single area. Projects that connect several sensor nodes need extra hardware, such as a Raspberry Pi running an MQTT broker as a gateway (Naing et al., 2026) or a separate web and database server (Ariyanto et al., 2026). That raises the cost and adds points of failure, which is hard to justify for a small building.

Most importantly, these studies measure how well the machine performs: how accurate the sensors are, how fast data arrives and whether a message was sent. A user needs something different: to understand the data quickly, to know whether there is an emergency and to know what to do next. This project aims to build an affordable system that covers all of these areas, with interfaces designed around the guard and the residents.

## Proposed system

The system uses **four ESP32 boards**. Three sensor nodes are placed around the building and send their readings over Wi-Fi as HTTP/JSON messages. The fourth ESP32, in the guard room, receives the data and decides whether to raise an alert. It then:

- updates the guard's OLED display
- serves a web dashboard on the local network
- triggers the local alarm
- sends Telegram messages

No extra server, gateway or database is needed.

<p align="center">
  <img src="docs/block-diagram.png" alt="Block diagram: three ESP32 sensor nodes send HTTP/JSON over local Wi-Fi to the guard-room ESP32, which drives the OLED display, buzzer and LEDs, web dashboard and Telegram bot" width="100%">
  <br><sub>Figure 1. Block diagram of the proposed smart building monitoring, security and alert system.</sub>
</p>

| Board | Role | Main parts |
|---|---|---|
| ESP32-01 | Environment node | BME280, dust, MQ-2, IR flame, sound, rain |
| ESP32-02 | Water and energy node | HC-SR04, float switch, leak sensor, INA219, relay and pump |
| ESP32-03 | Security node | PIR, reed switch, RFID, keypad, SW-420, IR, MPU6050, SG90 |
| ESP32-04 | Guard-room controller | Alert rules, latest-value memory, node heartbeat |

## Features

| Feature | Components | How it solves the problem |
|---|---|---|
| Environment monitoring | BME280, dust sensor, sound sensor | Tracks temperature, humidity, pressure, dust and unusual noise, so poor conditions are noticed early. |
| Fire and gas warning (demo) | MQ-2, IR flame sensor | Raises an early warning when gas or a flame is detected, instead of waiting for someone to smell or see it. |
| Water tank and leak monitoring | HC-SR04, float switch, leak sensor, relay, mini pump | Shows the tank level, warns before overflow, detects water on the floor and can switch the pump. |
| Electrical monitoring | INA219 | Measures low-voltage DC voltage, current and power to show abnormal load in the demo circuit. |
| Structural and weather monitoring | MPU6050, rain sensor | Detects vibration or tilt in the model building and reports rain on the rooftop. |
| Security and access control | RC522 RFID, keypad, PIR, reed/MC-38, SW-420, IR sensors, SG90 servo | Lets only authorised RFID/PIN users open the door; warns about forced doors or windows, motion and tampering. |
| Guard-room OLED station | SSD1306 OLED, rotary encoder, buttons | Gives the guard one compact screen showing building status, the affected zone and active alerts, with a button to acknowledge. |
| Web dashboard | ESP32 web server, HTML/CSS/JavaScript | Lets authorised users check every area by category from a phone or laptop on the same Wi-Fi. |
| Local and remote alerts | Buzzer, LEDs, Telegram bot | Sounds and lights an alarm on site and sends a Telegram message, so someone is told even when away from the screen. |
| Clear, user-friendly alerts | Alert rules, event tracking, cooldown | Uses the same labels everywhere (Normal, Warning, Critical, System Fault), pairs colour with text, says what happened and where, and stops one problem from repeating the same alert. |
| Node health check | ESP32 heartbeat | Marks a sensor node as offline if it stops reporting, so a silent board is never mistaken for a safe building. |

Together, these features give the guard a simple, inexpensive overview of the whole building and turn raw sensor data into actionable alerts, all within BDT 10,000.

> [!WARNING]
> This is a prototype for educational purposes only. It is not a certified safety device.

## References

The PDFs of all eight papers are in [`references/`](references). All of them are open-access articles published under Creative Commons licences; see [references/README.md](references/README.md) for each licence.

1. Ariyanto, A. S. S., Triwibowo, D. N., Ashari, I. A., & Haryono, R. C. S. (2026). Implementasi dan evaluasi kinerja sistem IoT multisensor berbasis ESP32 untuk pemantauan dan peringatan dini lingkungan secara real-time. *JSAI: Journal Scientific and Applied Informatics, 9*(1), 118–125. [PDF](references/Ariyanto-2026-ESP32-multisensor-early-warning.pdf)
2. Bakare, M. S., & Abubaker, K. (2026). IoT-based indoor environmental monitoring system using multi-parameter sensing and ESP32-WROOM integration. *Discover Electronics, 3*, Article 6. https://doi.org/10.1007/s44291-026-00157-3 · [PDF](references/Bakare-Abubaker-2026-indoor-environment-monitoring.pdf)
3. Irhadtanto, B., Cuhanazriansyah, M. R., & Hendrawan, A. (2026). Design and implementation of a smart water tank monitoring system for optimising water management on campus. *Jurnal PTI, 13*(1), 18–24. https://doi.org/10.35134/jpti.v13i1.280 · [PDF](references/Irhadtanto-2026-smart-water-tank-monitoring.pdf)
4. Lee, J., Bang, G., Lee, Y., & Heo, G. (2025). Design and validation of the MANTiS-32 wireless monitoring system for real-time performance-based structural assessment. *Applied Sciences, 15*(15), 8394. https://doi.org/10.3390/app15158394 · [PDF](references/Lee-2025-MANTiS-32-structural-monitoring.pdf)
5. Madjowa, T. S. S., Jumiati, I., Ikhsan, H., Syahrir, A., Salmawaty, T., & Iskandar, Z. N. (2026). Solar power plant (PLTS) power monitoring system based on the Internet of Things (IoT) using the Blynk and Telegram platforms. *Emitor: Jurnal Teknik Elektro, 26*(1). https://doi.org/10.23917/emitor.v26i1.14225 · [PDF](references/Madjowa-2026-solar-power-monitoring.pdf)
6. Minh, N. X. (2025). Design of a smart fire monitoring and alert system for industrial warehouses using IoT. *Journal of Basic and Applied Research International, 31*(4), 172–176. https://doi.org/10.56557/jobari/2025/v31i49591 · [PDF](references/Minh-2025-warehouse-fire-alert.pdf)
7. Naing, A. M., Al-Hamid, D. Z., & Singh, A. (2026). An integrated IoT-based multi-sensor framework for real-time indoor environment and safety monitoring. *Sensors, 26*(12), 3702. https://doi.org/10.3390/s26123702 · [PDF](references/Naing-2026-multisensor-safety-monitoring.pdf)
8. Reza, D. A., & Ayuningtyas, B. (2026). Prototype of an RFID-based door lock system using an ESP32 microcontroller with Telegram notifications. *International Journal of Health, Engineering and Technology, 5*(2), 2365–2376. https://doi.org/10.55227/ijhet.v5i2.1050 · [PDF](references/Reza-Ayuningtyas-2026-RFID-door-lock-Telegram.pdf)

## Repository structure

```text
Smart-Building-Monitoring-System/
├── docs/
│   ├── HCI_Project_Proposal_G07.pdf   # submitted proposal
│   └── block-diagram.png              # Figure 1
├── references/                        # the 8 reference papers (open access)
└── README.md
```

## License

**All rights reserved.** © 2026 Mohaimenur Rahman Mahin. You are welcome to view this repository, but you need my written permission to copy, download for reuse, modify or share any part of it. To ask, email [mohaimenurrahmanmahin6883@gmail.com](mailto:mohaimenurrahmanmahin6883@gmail.com). See [LICENSE](LICENSE) for the full terms.

The papers in [`references/`](references) are not covered by this notice; each keeps its own Creative Commons licence.
