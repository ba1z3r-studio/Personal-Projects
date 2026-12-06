<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/brand/ba1z3r-logo-horizontal-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="../assets/brand/ba1z3r-logo-horizontal-light.svg">
    <img alt="BA1Z3R Digital Studio" src="../assets/brand/ba1z3r-logo-horizontal-light.svg" width="320">
  </picture>
</p>

# Flagship Spotlight: AnimalVision

**[<- Back to Personal Projects Portfolio](../README.md)**

<p>
  <img alt="Domain: Computer Vision & Deep Learning" src="https://img.shields.io/badge/Domain-Computer%20Vision-EA580C?style=flat-square">
  <img alt="Model: 2-Stage Fine-Tuned MobileNetV2" src="https://img.shields.io/badge/Model-MobileNetV2%20(10%20Classes)-0A0A0A?style=flat-square">
  <img alt="Validation Accuracy: 94.86% on 5,230 Images" src="https://img.shields.io/badge/Val%20Accuracy-94.86%25%20(5%2C230%20Images)-15803D?style=flat-square">
  <img alt="Stack: Python · TensorFlow/Keras · Flask · OpenCV · Chart.js" src="https://img.shields.io/badge/Stack-TensorFlow%20%C2%B7%20Flask%20%C2%B7%20OpenCV%20%C2%B7%20Chart.js-52525B?style=flat-square">
</p>

---

## Live Application Interface

<p align="center">
  <img src="../assets/animalvision-dashboard.png" alt="AnimalVision Real-Time Deep Learning Classification Dashboard" width="95%">
</p>

*Actual rendered Flask web interface featuring dual Upload Image / Live Camera modes, live Base vs. Fine-Tuned model switching, Top 10 Predictions panel, and Model Reliability telemetry.*

---

## Why This Build Matters

**AnimalVision** was built manually end-to-end, from dataset preparation and two-stage transfer learning in TensorFlow/Keras through backend inference APIs and an interactive browser analytics dashboard. Rather than stopping at a notebook accuracy print, the project turns a fine-tuned convolutional network into a responsive dual-mode web application that lets users compare a frozen-backbone base model directly against a fine-tuned model in real time.

---

## Custom 2-Stage Transfer Learning Architecture

```mermaid
flowchart LR
    Input["Input Image or Webcam Frame\n160 x 160 x 3 RGB"]
    Pre["Preprocessing\nResize + Normalize"]
    Backbone["MobileNetV2 Backbone\n(ImageNet Pre-Trained)\nStage 1: Frozen | Stage 2: Top 30 Layers Unfrozen"]
    Pool["GlobalAveragePooling2D"]
    Dense1["Dense(128, ReLU)"]
    Drop["Dropout(0.3)"]
    Out["Dense(10, Softmax)\n10 Animal Classes"]
    UI["Flask REST API -> Chart.js Dashboard\nTop 10 Bars · Reliability Index · Live Trend"]

    Input --> Pre --> Backbone --> Pool --> Dense1 --> Drop --> Out --> UI
```

### Verified Colab Evaluation Results (`26,169` Total Images)

Trained in Google Colab across **`20,939` training images** and evaluated on **`5,230` held-out validation images** spanning all 10 classes. A comparative **`ResNet50` (`224x224`)** experiment was also run alongside duplicate-image cleaning, confirming that 2-stage fine-tuned **`MobileNetV2`** delivered both higher accuracy and faster inference.

| Model Stage | Validation Accuracy | Validation Loss | Notes |
| :--- | :---: | :---: | :--- |
| **Base `MobileNetV2` (Frozen Backbone)** | `93.96%` | `0.3868` | Custom classification head trained for 30 epochs |
| **Fine-Tuned `MobileNetV2` (Top 30 Layers Unfrozen)** | **`94.86%`** | **`0.2364`** | Weighted Avg F1: `0.95` · Macro Avg F1: `0.94` (`5,230` images) |

<table>
  <tr>
    <td width="42%" align="center">
      <img src="../assets/animalvision-accuracy-comparison.png" alt="Base vs Fine-Tuned Validation Accuracy Comparison" width="100%"><br>
      <sub>Base vs. Fine-Tuned Validation Accuracy</sub>
    </td>
    <td width="58%" align="center">
      <img src="../assets/animalvision-confusion-matrix.png" alt="10-Class Confusion Matrix for Fine-Tuned MobileNetV2" width="100%"><br>
      <sub>10-Class Confusion Matrix (Fine-Tuned Model, 5,230 Validation Images)</sub>
    </td>
  </tr>
</table>

### Per-Class Evaluation Breakdown (`5,230` Validation Images)

| Class | Precision | Recall | F1-Score | Support |
| :--- | :---: | :---: | :---: | ---: |
| `butterfly` | `0.99` | `0.95` | `0.97` | `422` |
| `cat` | `0.94` | `0.90` | `0.92` | `331` |
| `chicken` | `0.96` | `0.98` | `0.97` | `619` |
| `cow` | `0.90` | `0.93` | `0.91` | `373` |
| `dog` | `0.94` | `0.95` | `0.95` | `972` |
| `elephant` | `0.92` | `0.97` | `0.95` | `289` |
| `horse` | `0.94` | `0.93` | `0.93` | `524` |
| `sheep` | `0.94` | `0.88` | `0.91` | `364` |
| `spider` | `0.98` | `0.99` | `0.99` | `964` |
| `squirrel` | `0.94` | `0.95` | `0.95` | `372` |
| **Overall / Weighted Avg** | **`0.95`** | **`0.95`** | **`0.95`** | **`5,230`** |

---

## Engineering Highlights

| Component | Implementation Detail |
| :--- | :--- |
| **Two-Stage Fine-Tuning** | Stage 1 trains the custom classification head (`GlobalAveragePooling2D -> Dense(128, ReLU) -> Dropout(0.3) -> Dense(10, Softmax)`) on frozen `MobileNetV2` features; Stage 2 unfreezes the top 30 layers for domain-specific refinement. |
| **Auto-Architecture Model Loader** | The Flask backend (`app.py`) inspects available `.h5` weights and automatically reconstructs matching base or fine-tuned architectures so users can switch models directly in the UI. |
| **Dual Input Modes** | Supports both drag-and-drop static image uploads (with instant preview) and live HTML5 Canvas webcam capture sending periodic frames for continuous classification. |
| **Interactive Telemetry Dashboard** | Built with Bootstrap 5, Font Awesome, and Chart.js to display top-10 probability bars, confidence scores, certainty levels, and a composite reliability index. |
| **Defensive API Handling** | CORS-enabled Flask REST endpoints with strict payload validation and graceful fallback when optional weight files are absent. |

---

## Tech Stack

- **Deep Learning:** Python, TensorFlow, Keras (`MobileNetV2` `160x160x3`)
- **Image Processing:** OpenCV, Pillow, NumPy
- **Backend:** Flask, Flask-CORS
- **Frontend:** Vanilla JavaScript, Bootstrap 5, Chart.js 4, Font Awesome 6, custom glassmorphic dark CSS

---

<p align="center">
  <a href="../README.md"><strong><- Back to Personal Projects Portfolio</strong></a> ·
  <a href="dimlight-smartlight.md"><strong>Next Flagship: DimLight SmartLight -></strong></a>
</p>

<p align="center">
  <sub>© 2026 BA1Z3R Digital Studio. All rights reserved.</sub>
</p>
