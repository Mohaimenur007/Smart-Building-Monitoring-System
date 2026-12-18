# Smart Building Monitoring, Security and Alert System

**A low-cost, gateway-free ESP32 system that keeps watch over a small building and alerts the guard: research proposal**

![Status](https://img.shields.io/badge/status-proposal-6f906f)
![Field](https://img.shields.io/badge/field-HCI%20%C2%B7%20IoT-4f6f52)
![Hardware](https://img.shields.io/badge/hardware-4%20%C3%97%20ESP32-E7352C?logo=espressif&logoColor=white)
![Budget](https://img.shields.io/badge/budget-under%20BDT%2010%2C000-8a7a52)

> [!NOTE]
> This repository holds the **proposal only**. The hardware, firmware and test results are not built yet and will be added here as the project goes on.

---

**Title:** Design and Evaluation of a Low-Cost, Gateway-Free ESP32 Smart Building Monitoring, Security and Alert System: Technical Reliability and Guard Situation Awareness

**Research field:** Human–Computer Interaction (HCI), applied to IoT smart-building and safety-alert systems

**Course:** Human–Computer Interaction, American International University-Bangladesh (AIUB)

## Contents

- [Background](#background)
- [Research gap](#research-gap)
- [Problem statement](#problem-statement)
- [Aim](#aim)
- [Objectives](#objectives)
- [Research questions](#research-questions)
- [Theoretical framework](#theoretical-framework)
- [Research design](#research-design)
- [Methodology](#methodology)
- [Expected contributions](#expected-contributions)
- [Limitations](#limitations)
- [Key references](#key-references)

## Background

Most small apartment buildings in Bangladesh have a single guard, who is expected to look after everything: the gate, the water tank, the pump room and the stairs. Problems rarely start where he happens to be sitting. The roof tank can overflow, a pipe can leak behind the pump, or someone can force a back window, and hours may pass before anyone notices.

A few cheap ESP32 boards can now watch all of these spots at once, and recent studies show they sense problems and pass the data along well. Sending an alert is only part of the job, though. A person still has to see the alert, understand it and act on it in time. This study focuses on that human part of the chain.

## Research gap

Eight recent studies show the same pattern: nearly every project picks one problem and stays with it. Bakare and Abubaker (2026) study indoor air, Reza and Ayuningtyas (2026) door locks, Irhadtanto et al. (2026) water tanks, Lee et al. (2025) structural vibration, Minh (2025) fire, and Madjowa et al. (2026) solar power. Very few cover a whole building at once.

When a project does link several sensor boards, it usually adds another machine in the middle. Naing et al. (2026) used a Raspberry Pi with an MQTT broker, and Ariyanto et al. (2026) relied on a PHP and MySQL server. That works in a lab, but in a small building every extra device adds cost and setup, and is one more thing that can fail.

The biggest gap is what happens after an alert is sent, which most papers stop measuring. They report sensor accuracy and how fast data reached a server (215–310 ms in one case; Bakare & Abubaker, 2026), or they count an alert as a success once it has been sent. Only one team asked users for their views, and only two people answered (Irhadtanto et al., 2026). Whether these alerts help a real person respond is still unknown.

## Problem statement

It is still unknown whether a few cheap ESP32 boards, with no gateway and no server, can do three things:

- watch several parts of a building at once
- send a warning quickly without sending it three times
- help a guard understand what is happening and what to do

Until this is tested, such systems may only add noise to a guard's shift without making the building safer.

## Aim

To build a low-cost ESP32 system that monitors a building, supports its security and raises an alarm when something goes wrong, without a gateway or server. The study then tests two things: whether the system works reliably, and whether it makes the guard's job easier.

## Objectives

1. Build four ESP32 boards that monitor the building's environment, water, DC power, vibration, rain and access security, with a safe fire and gas demonstration, for less than BDT 10,000.
2. Measure how close the sensor readings are to the true values, and whether the boards keep communicating without dropping messages.
3. Stage realistic problems, such as a leak or a forced door, and measure how quickly and how reliably the alert reaches the guard station and Telegram.
4. Let real people try two kinds of guard alert, one that only shows a reading and one that says what to do, and find out which works better.
5. Ask participants how easy the system was to use, and record what they would change.

## Research questions

| | Question |
|---|---|
| **RQ1** | Can a cheap ESP32 setup with no gateway reliably monitor seven parts of a building? How accurate are its sensors, and how dependably do the boards communicate? |
| **RQ2** | When something goes wrong, how fast and how reliably does the alert reach the guard station and Telegram? How often does the system raise a false alarm or send the same alert twice? |
| **RQ3** | Do guards respond faster and choose better when an alert says what happened, where and what to do, than when it only shows a reading? How easy do they find the system to use? |

## Theoretical framework

The study draws on three established ideas.

**Situation awareness** (Endsley, 1995). People act well when they can see what is happening, understand it and predict what will happen next. This idea shapes the layout of the alert screen. It also gives a way to test guards: after each scenario, a few short questions check how much they understood.

**Signal detection theory** (Green & Swets, 1966). An alarm has to catch real problems without crying wolf. If it goes off for nothing too often, people stop paying attention, even when it matters. For this reason the system waits a moment before reacting, ignores small changes in the readings and does not repeat alerts. The study counts both the real problems the system catches and the false alarms it raises.

**Usability**, as defined in ISO 9241-11: people should complete their task without wasted effort and be reasonably satisfied. The study measures this through task completion, response time and the System Usability Scale (Brooke, 1996).

## Research design

The study follows **Design Science Research** (Hevner et al., 2004; Peffers et al., 2007), which suits projects whose main goal is to build a working system and test it against clear targets. The reviewed studies used similar build-then-test approaches, such as R&D and the ADDIE model, so the results can be compared with theirs.

The evaluation uses **mixed methods**. RQ1 and RQ2 concern the hardware and software, so they are answered by repeating the same trials many times and measuring the results. RQ3 concerns people, so it needs a fair comparison with real participants and their own feedback on what worked and what did not.

## Methodology

### System

```mermaid
flowchart LR
    S["Node S<br/>Safety"] -- "HTTP / JSON over Wi-Fi" --> H
    U["Node U<br/>Utility"] -- "HTTP / JSON over Wi-Fi" --> H
    A["Node A<br/>Access"] -- "HTTP / JSON over Wi-Fi" --> H
    H["Guard-room hub<br/>ESP32"] --> O["OLED, buzzer<br/>and LEDs"]
    H --> W["Local web<br/>dashboard"]
    H --> T["Telegram<br/>alerts"]
```

The design is kept as simple as possible. Three ESP32 boards sit in different parts of the building, read their sensors and send a short HTTP/JSON message every few seconds to a fourth board in the guard room. The guard-room board is the centre of the system:

- it decides when a reading counts as an alert
- it updates a small OLED screen
- it serves a basic web page on the local network
- it sends Telegram messages

There is no broker, no extra computer and no database to maintain.

### Technical testing

1. **Sensor accuracy.** Each sensor is compared with a trusted reference, such as a thermometer, a ruler in the tank or a multimeter, and the error is recorded.
2. **Communication.** Each node sends 1,000 updates to the guard board, and the delivery rate and delay are measured.
3. **Staged problems.** Eight scenarios are run ten times each, from a leaking pipe and an overfull tank to an unauthorised door opening and a board that suddenly stops responding.
4. **False alarms.** The system runs for two hours with nothing happening; any alert in that time counts as a false alarm.

### User study

- **Participants:** 12 volunteers, each playing the guard for one session.
- **Design:** everyone tries both alert styles. Six start with each style, so the order does not bias the results.
- **Distraction task:** participants sort cards while they wait, because a real guard is rarely watching a screen the whole time.
- **Measures:** response time, whether the right action was chosen, and how well the participant can say what happened and where.
- **After the session:** the System Usability Scale and a short interview about what was clear and what was confusing.

### Analysis

| Data | Method |
|---|---|
| Accuracy, delivery, latency | Means with 95% confidence intervals |
| Alert style comparison | Paired t-test, or Wilcoxon signed-rank test if the data are not normal |
| Usability | SUS scores against the benchmarks of Bangor et al. (2008) |
| Interviews | Thematic analysis (Braun & Clarke, 2006) |

### Ethics

All participants will be told what the study involves and will give written consent. No camera or microphone recordings will be made. Fires and gas leaks will only be simulated, and every circuit in the model runs on low voltage, so no one is put at risk.

## Expected contributions

- **A working system:** a documented ESP32 setup that another student could rebuild for under BDT 10,000, with honest figures on how it performs without a gateway.
- **A test method:** a simple way to test alerts all the way to the person reading them, not only to a server.
- **A practical answer:** whether guards respond better when an alert says what to do instead of only showing a number.

## Limitations

- **Lab model only.** All testing happens on a model building, so a good result shows the idea can work, not that it will protect a real building.
- **Low-cost sensors.** The gas, flame, dust and sound sensors are inexpensive hobby parts. They show that something has changed, but not by exactly how much.
- **Small sample.** Twelve participants, mostly students, is a small group, and experienced guards may react differently.
- **Short sessions.** A single session cannot capture the alarm fatigue that builds up over weeks.
- **Internet dependence.** Telegram needs the internet, but the buzzer, lights and screen in the guard room keep working without it.

## Key references

- Ariyanto et al. (2026). *JSAI*, 9(1), 118–125.
- Bakare & Abubaker (2026). *Discover Electronics*, 3, 6. https://doi.org/10.1007/s44291-026-00157-3
- Irhadtanto et al. (2026). *Jurnal PTI*, 13(1), 18–24. https://doi.org/10.35134/jpti.v13i1.280
- Lee et al. (2025). *Applied Sciences*, 15(15), 8394. https://doi.org/10.3390/app15158394
- Madjowa et al. (2026). *Emitor*, 26(1). https://doi.org/10.23917/emitor.v26i1.14225
- Minh (2025). *JOBARI*, 31(4), 172–176. https://doi.org/10.56557/jobari/2025/v31i49591
- Naing et al. (2026). *Sensors*, 26(12), 3702. https://doi.org/10.3390/s26123702
- Reza & Ayuningtyas (2026). *IJHET*, 5(2), 2365–2376. https://doi.org/10.55227/ijhet.v5i2.1050
- Theory sources: Bangor et al. (2008); Braun & Clarke (2006); Brooke (1996); Endsley (1995); Green & Swets (1966); Hevner et al. (2004); ISO 9241-11 (2018); Peffers et al. (2007).
