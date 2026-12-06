<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/ba1z3r-logo-horizontal-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/brand/ba1z3r-logo-horizontal-light.svg">
    <img alt="BA1Z3R Digital Studio" src="assets/brand/ba1z3r-logo-horizontal-light.svg" width="380">
  </picture>
</p>

<h1 align="center">Personal Projects &amp; R&amp;D Portfolio</h1>

<p align="center">
  <strong>21 independent engineering builds across Edge AI, Computer Vision, IoT Hardware, Full-Stack Web, Desktop Systems, and Robotics.</strong>
</p>

<p align="center">
  <img alt="21 Personal Builds" src="https://img.shields.io/badge/Portfolio-21%20Personal%20Projects-0A0A0A?style=for-the-badge">
  <img alt="Domains: AI · IoT · Web · Desktop · Robotics" src="https://img.shields.io/badge/Domains-AI%20%C2%B7%20IoT%20%C2%B7%20Web%20%C2%B7%20Desktop%20%C2%B7%20Robotics-52525B?style=for-the-badge">
  <img alt="Flagships: AnimalVision & DimLight" src="https://img.shields.io/badge/Flagships-AnimalVision%20%26%20DimLight-EA580C?style=for-the-badge">
</p>

---

## Overview

Before and alongside commercial product releases (**[CAS](https://github.com/ba1z3r-studio/CAS-Showcase)** and **[BananaAI](https://github.com/ba1z3r-studio/BananaAI-Showcase)**), I built these **21 personal projects** to push hands-on engineering across neural networks, embedded Raspberry Pi and Arduino hardware, encrypted messaging, load-tested web apps, and Windows desktop tools.

Every entry below documents real software or hardware built from scratch. Source code, trained weights, and private datasets stay in private archives; this public showcase focuses on architecture, engineering decisions, and verified capabilities.

---

## Flagship Personal Spotlights

<table>
  <thead>
    <tr>
      <th width="50%" align="center">AnimalVision: Fine-Tuned 10-Class Classifier</th>
      <th width="50%" align="center">DimLight: Adaptive Edge-AI SmartLight</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">
        <a href="projects/animalvision.md">
          <img src="assets/animalvision-dashboard.png" alt="AnimalVision Real-Time AI Classifier Dashboard" width="100%">
        </a><br><br>
        <img alt="TensorFlow & Keras" src="https://img.shields.io/badge/TensorFlow%2FKeras-MobileNetV2%20Fine--Tuned-EA580C?style=flat-square">
        <img alt="94.86% Val Accuracy" src="https://img.shields.io/badge/Val%20Accuracy-94.86%25%20(5%2C230%20Imgs)-15803D?style=flat-square">
      </td>
      <td align="center">
        <br>
        <strong>OV5647 PiCamera2 &rarr; Raspberry Pi 4B (TFLite MobileNetV2)</strong><br>
        <strong>&rarr; 5-Frame Stability Buffer &rarr; 9600-Baud Serial</strong><br>
        <strong>&rarr; Arduino UNO R3 &rarr; RobotDyn AC Dimmer</strong><br><br>
        <code>90% Computer · 70% Reading · 60% Idle · 40% Texting · 20% Standby</code><br><br>
        <img alt="Edge AI: TFLite on RPi 4B" src="https://img.shields.io/badge/Edge%20AI-RPi%204B%20%2B%20TFLite-EA580C?style=flat-square">
        <img alt="Hardware: Arduino + AC Dimmer" src="https://img.shields.io/badge/Hardware-Arduino%20UNO%20%2B%20AC%20Dimmer-0A0A0A?style=flat-square">
      </td>
    </tr>
    <tr>
      <td valign="top">
        Manually curated and trained 2-stage <code>MobileNetV2</code> transfer-learning classifier for <strong>10 animal species</strong>, paired with an auto-architecture model loader and a live Flask web dashboard featuring drag-and-drop upload, webcam capture, confidence charts, and model reliability metrics.
      </td>
      <td valign="top">
        End-to-end physical IoT lighting controller that classifies user activity on a <strong>Raspberry Pi 4B</strong> at 20 FPS using quantized <code>TFLite MobileNetV2</code> and smoothly dims real AC lighting via an <strong>Arduino UNO R3</strong> and <strong>RobotDyn AC Dimmer</strong> with heartbeat fail-safes.
      </td>
    </tr>
    <tr>
      <td align="center">
        <strong><a href="projects/animalvision.md">Read AnimalVision Deep-Dive -&gt;</a></strong>
      </td>
      <td align="center">
        <strong><a href="projects/dimlight-smartlight.md">Read DimLight Deep-Dive -&gt;</a></strong>
      </td>
    </tr>
  </tbody>
</table>

---

## Complete 21-Project Directory

### 1. Flagship AI & Edge Hardware Builds
| # | Project | Primary Stack | Summary | Details |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **AnimalVision** *(Flagship)* | Python, TensorFlow/Keras, Flask, OpenCV, Chart.js | 2-stage fine-tuned MobileNetV2 10-class animal classifier with dual upload/webcam dashboard. | [Deep-Dive](projects/animalvision.md) |
| **2** | **DimLight / Adaptive SmartLight** *(Flagship)* | Raspberry Pi 4B, TFLite, PiCamera2, Arduino C++, AC Dimmer | Real-time behavior-driven AC room dimmer with 5-frame anti-flicker buffer and serial heartbeat. | [Deep-Dive](projects/dimlight-smartlight.md) |

### 2. AI, NLP & Analytical Systems (`projects/ai-nlp-research.md`)
| # | Project | Primary Stack | Summary | Details |
| :--- | :--- | :--- | :--- | :--- |
| **3** | **Citation Converter (APA-to-IMRAD)** | Python, Flask, Regex, Custom ML/NLP | Automated citation parser and style converter with dataset cleaning and web upload workflow. | [View Section](projects/ai-nlp-research.md#1-citation-converter-apa-to-imrad-system) |
| **4** | **Market Forecasting & Real-Time Object Detector** | Python, Scikit-Learn, Flask, OpenCV MobileNet-SSD | Random Forest produce price forecasting web app paired with a live MobileNet-SSD webcam detector. | [View Section](projects/ai-nlp-research.md#2-market-forecasting-web-app--real-time-object-detector) |
| **5** | **Automata & Concurrency Benchmark Suite** | Python, Java, Matplotlib | Language-comparison simulations measuring concurrency, file I/O, memory usage, and code verbosity. | [View Section](projects/ai-nlp-research.md#3-automata--runtime-benchmark-suite) |
| **6** | **Battery vs. Charging CPU Power Analytics** | Python, Matplotlib, System Telemetry | Comparative profiling scripts evaluating CPU workload behavior on battery vs. AC charging modes. | [View Section](projects/ai-nlp-research.md#4-battery-vs-charging-cpu-power-analytics) |

### 3. Full-Stack Web Applications (`projects/web-applications.md`)
| # | Project | Primary Stack | Summary | Details |
| :--- | :--- | :--- | :--- | :--- |
| **7** | **EduQuestHub** | Python, Flask, SQLite, HTML/CSS/JS | Interactive learning platform built for structured lessons, quizzes, and student progress tracking. | [View Section](projects/web-applications.md#1-eduquesthub) |
| **8** | **EduGame (Gamified Learning App)** | Python, Flask, JavaScript, AI Q&A | Gamified study web app combining interactive quiz loops with AI-assisted question answering. | [View Section](projects/web-applications.md#2-edugame-gamified-learning-platform) |
| **9** | **QuizQuest** | Python, Flask, HTML/CSS/JS | Fast web-based quiz engine designed for timed practice sessions and score feedback. | [View Section](projects/web-applications.md#3-quizquest) |
| **10** | **Subject Enlisting System + Load Testing** | Python, Flask, SQL, Apache JMeter | Enrollment web application stress-tested with JMeter thread groups and KPI throughput plans. | [View Section](projects/web-applications.md#4-subject-enlisting-system--load-testing-suite) |
| **11** | **Hotel Management System** | Python, Flask, SQL (21 Schema/Query Scripts) | Full booking, room status, and front-desk management system backed by normalized SQL schemas. | [View Section](projects/web-applications.md#5-hotel-management-system) |
| **12** | **Encrypted Mail & Messaging System** | Python, Flask, ChaCha20-Poly1305 | End-to-end authenticated email encryption client built around the ChaCha20-Poly1305 AEAD cipher. | [View Section](projects/web-applications.md#6-encrypted-mail--messaging-system-chacha20-poly1305) |
| **13** | **Sumeer Coffee Ordering Web App** | HTML, CSS, JavaScript, SQL | Responsive coffee shop ordering interface with menu selection, cart state, and order summary flow. | [View Section](projects/web-applications.md#7-sumeer-coffee-ordering-web-app) |

### 4. Desktop & Systems Software (`projects/desktop-systems.md`)
| # | Project | Primary Stack | Summary | Details |
| :--- | :--- | :--- | :--- | :--- |
| **14** | **Parent-Teacher QR Code Attendance System** | VB.NET, WinForms, SQLite, QR Engine | Offline Windows desktop attendance tracker with QR code scanning, metrics, and PDF/table exports. | [View Section](projects/desktop-systems.md#1-parent-teacher-qr-code-attendance-system) |
| **15** | **Cinema Booking System (User & Admin Suite)** | VB.NET, WinForms, MySQL | Dual-application desktop booking suite separating customer ticket reservation from admin management. | [View Section](projects/desktop-systems.md#2-cinema-booking-system-user--admin-suite) |
| **16** | **Java Admin/Customer UI & Compiler Tools** | Java, Swing/AWT | Desktop customer and admin GUI paired with custom lexical and compiler tooling experiments. | [View Section](projects/desktop-systems.md#3-java-admincustomer-ui--compiler-tools) |

### 5. Robotics, IoT & Programming Foundations (`projects/robotics-iot-foundations.md`)
| # | Project | Primary Stack | Summary | Details |
| :--- | :--- | :--- | :--- | :--- |
| **17** | **Raspberry Pi Autonomous Robotics Scripts** | Python, Raspberry Pi GPIO, OpenCV | Modular motor-control, wheel calibration, and vision-assisted ball-tracking scripts (`car.py`, `ball-scan.py`). | [View Section](projects/robotics-iot-foundations.md#1-raspberry-pi-robotics-scripts) |
| **18** | **Arduino Fire Alarm System** | C++ (Arduino), Flame/Gas Sensors, Buzzer | Embedded hardware alert system monitoring sensor thresholds to trigger real-time fire alarms. | [View Section](projects/robotics-iot-foundations.md#2-arduino-fire-alarm-system) |
| **19** | **Bluetooth RC Car & Controller** | Arduino C++, HC-05 Bluetooth, Android | Wireless motor-driven RC car controlled over serial Bluetooth commands from a mobile interface. | [View Section](projects/robotics-iot-foundations.md#3-bluetooth-rc-car--controller) |
| **20** | **Interactive Web UI Prototype (iHCI)** | HTML5, CSS3, Responsive Layout | Human-computer interaction web prototype focused on layout clarity, navigation, and form usability. | [View Section](projects/robotics-iot-foundations.md#4-interactive-web-ui-prototype) |
| **21** | **DSA & Core Programming Foundations** | Python, C++, Java | Structured algorithm exercises, data structures, file I/O utilities, and OOP lab builds. | [View Section](projects/robotics-iot-foundations.md#5-dsa--core-programming-foundations) |

---

## Explore More from BA1Z3R Digital Studio

- **[BA1Z3R Digital Studio Profile](https://github.com/ba1z3r-studio):** Studio overview, engineering philosophy, and contact links
- **[CAS Showcase](https://github.com/ba1z3r-studio/CAS-Showcase):** 100% offline 3-platform campus attendance suite (Server, Laptop, Android NFC)
- **[BananaAI Showcase](https://github.com/ba1z3r-studio/BananaAI-Showcase):** Completed `.NET 10` Windows desktop banana variety and ripeness intelligence app

---

<p align="center">
  <sub>© 2026 BA1Z3R Digital Studio. All rights reserved.</sub>
</p>
