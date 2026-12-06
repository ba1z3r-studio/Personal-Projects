<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/brand/ba1z3r-logo-horizontal-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="../assets/brand/ba1z3r-logo-horizontal-light.svg">
    <img alt="BA1Z3R Digital Studio" src="../assets/brand/ba1z3r-logo-horizontal-light.svg" width="320">
  </picture>
</p>

# Flagship Spotlight: DimLight (Adaptive SmartLight)

**[<- Back to Personal Projects Portfolio](../README.md)**

<p>
  <img alt="Domain: Edge AI & Embedded IoT" src="https://img.shields.io/badge/Domain-Edge%20AI%20%26%20IoT-EA580C?style=flat-square">
  <img alt="Compute: Raspberry Pi 4B + TFLite" src="https://img.shields.io/badge/Edge%20Compute-Raspberry%20Pi%204B%20(TFLite)-0A0A0A?style=flat-square">
  <img alt="Actuation: Arduino UNO R3 + RobotDyn AC Dimmer" src="https://img.shields.io/badge/Hardware-Arduino%20UNO%20%2B%20AC%20Dimmer-52525B?style=flat-square">
</p>

---

## Why This Build Matters

**DimLight (Adaptive SmartLight)** bridges computer vision with real mains-voltage hardware. Instead of requiring voice commands or phone apps to adjust room lighting, an edge camera on a **Raspberry Pi 4B** recognizes what the person in the room is doing and automatically fades physical AC lighting to an ergonomic brightness level through an **Arduino UNO R3** and **RobotDyn AC Dimmer** module.

---

## Hardware-to-AI System Pipeline

```mermaid
flowchart LR
    Cam["OV5647 PiCamera2\n320 x 240 @ 20 FPS"]
    RPi["Raspberry Pi 4B\nTFLite MobileNetV2\n224 x 224 Inference"]
    Buf["Temporal Stability Filter\n5-Frame Confirmation Buffer\n+ 8s Reading/Texting Hold"]
    Ser["USB Serial Bridge\n9600 Baud + Periodic Heartbeat"]
    Ard["Arduino UNO R3\nSmooth Fade Engine\n(5% / 30ms Steps)"]
    Dim["RobotDyn AC Dimmer\nZero-Cross Phase Control"]
    Lamp["Physical Room Lighting\n20% to 90% Brightness"]

    Cam --> RPi --> Buf --> Ser --> Ard --> Dim --> Lamp
```

---

## Adaptive Brightness State Machine

```mermaid
stateDiagram-v2
    [*] --> StandardIdle: Startup (60%)
    StandardIdle --> UsingComputer: 5 frames confirmed (90%)
    StandardIdle --> ReadingBook: 5 frames confirmed (70%)
    StandardIdle --> TextingMessage: 5 frames confirmed (40%)
    StandardIdle --> PowerSaving: No person detected (20%)

    UsingComputer --> StandardIdle: Activity changed
    ReadingBook --> StandardIdle: 8s exit hold elapsed
    TextingMessage --> StandardIdle: 8s exit hold elapsed
    PowerSaving --> StandardIdle: Person re-entered
```

### Target Brightness Profiles

| Detected Activity / State | Target Brightness | Stability & UX Rule |
| :--- | :---: | :--- |
| **`using_computer`** | **90%** | High ambient visibility to reduce monitor-to-room contrast glare. |
| **`reading_book`** | **70%** | Focused reading illumination with an extended **8-second exit hold** so brief posture shifts do not dim the page. |
| **`Standard / idle`** | **60%** | Comfortable neutral baseline when present without a specific task posture. |
| **`texting_message`** | **40%** | Softened ambient lighting with an **8-second exit hold** for comfortable phone use. |
| **`Power Saving / No Person`** | **20%** | Automatic low-power standby when the room is empty. |

---

## Engineering Highlights

| Subsystem | Technical Design |
| :--- | :--- |
| **Custom MobileNetV2 Fine-Tuning** | Trained in `Adaptive_SmartLight_MobileNetV2_Finetune.ipynb` and exported to quantized TensorFlow Lite (`mobilenet_model_lite.tflite`) for responsive CPU inference on Raspberry Pi 4B. |
| **Anti-Flicker Temporal Filtering** | Raw frame predictions are never sent straight to the lamp. A **5-frame consecutive confirmation buffer** prevents noisy single-frame misclassification from causing visual flicker. |
| **Hardware-Smooth Dimming** | The Arduino firmware steps brightness smoothly in **5% increments every 30ms** rather than jumping abruptly between levels. |
| **Serial Protocol & Heartbeat Fail-Safe** | Structured 9600-baud serial commands paired with a heartbeat timeout ensure the Arduino stays synchronized with the Raspberry Pi and handles disconnects safely. |
| **Complete Hardware Engineering Docs** | Backed by dedicated setup, wiring, serial protocol, and technical research specifications (`SETUP`, `WIRING`, `PROTOCOL`, `TECHNICAL_RESEARCH`). |

---

## Tech Stack

- **Edge Vision & Inference:** Python, TensorFlow Lite, MobileNetV2 (`224x224`), PiCamera2 (`OV5647`, `320x240 @ 20fps`)
- **Embedded Firmware:** Arduino C++ (`dimlight_controller.ino`), Serial UART (`9600` baud)
- **Physical Hardware:** Raspberry Pi 4B, Arduino UNO R3, RobotDyn AC Light Dimmer Module

---

<p align="center">
  <a href="animalvision.md"><strong><- Previous Flagship: AnimalVision</strong></a> ·
  <a href="../README.md"><strong>Back to Portfolio</strong></a> ·
  <a href="ai-nlp-research.md"><strong>Next: AI, NLP &amp; Analytics -></strong></a>
</p>

<p align="center">
  <sub>© 2026 BA1Z3R Digital Studio. All rights reserved.</sub>
</p>
