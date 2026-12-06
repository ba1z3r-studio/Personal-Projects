<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/brand/ba1z3r-logo-horizontal-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="../assets/brand/ba1z3r-logo-horizontal-light.svg">
    <img alt="BA1Z3R Digital Studio" src="../assets/brand/ba1z3r-logo-horizontal-light.svg" width="320">
  </picture>
</p>

# AI, NLP & Analytical Systems

**[<- Back to Personal Projects Portfolio](../README.md)**

Four applied machine learning, natural language processing, and empirical performance-benchmarking projects built in Python and Java.

---

## 1. Citation Converter (APA-to-IMRAD System)

- **Stack:** Python, PyTorch, Hugging Face Transformers (`t5-small`), Flask, Regex, CSV Dataset Tooling
- **Problem Solved:** Converting and standardizing structured references and manuscript sections between citation styles manually is slow and error-prone.
- **What Was Built:**
  - Data cleaning and mapping scripts (`Cleaner.py`, `dataclean.py`, `citation_reference_mapping.csv`) to normalize raw citation datasets before model training.
  - Custom PyTorch `T5-small` sequence-to-sequence citation conversion pipeline trained in Google Colab (`10` epochs) with automated token-level evaluation (**Token F1: `0.829`**, Normalized Accuracy: `0.350`, Exact Match: `0.300`) plus encoding-safe BLEU and ROUGE-L evaluation hooks.
  - Flask web interface (`citation_app` / `citation_converter_project`) supporting document upload, automated style detection, and formatted output generation.

<p align="center">
  <img src="../assets/citation-t5-training-curves.png" alt="T5 Citation Converter Training and Validation Loss and Accuracy Curves" width="90%"><br>
  <sub>Colab training run: T5-small Training vs. Validation Loss and Training Accuracy across epochs (0.829 Token F1).</sub>
</p>

---

## 2. Market Forecasting Web App & Real-Time Object Detector

- **Stack:** Python, Scikit-Learn (`RandomForest`), Flask, OpenCV DNN (`MobileNet-SSD`)
- **Problem Solved:** Combines tabular time-series price prediction with real-time computer vision detection in two focused ML prototypes.
- **What Was Built:**
  - **Produce Price Forecasting App (`Forecasting/`):** Trained a Random Forest regression model on historical market data (`kalimati_tarkari_dataset.csv`) with serialized feature schemas (`model_features.json`) and a Flask prediction UI (`app.py`).
  - **Real-Time Object Detector (`Object Detector/`):** Live webcam inference pipeline (`camera.py`) running OpenCV's DNN module over `MobileNetSSD` (`prototxt` + `caffemodel`) for multi-object bounding-box detection in real time.

---

## 3. Automata & Runtime Benchmark Suite

- **Stack:** Python, Java, Matplotlib, CSV Telemetry
- **Problem Solved:** Quantitatively comparing language runtime behavior and formal-language execution models instead of relying on guesswork.
- **What Was Built:**
  - Cross-language benchmark simulations evaluating execution performance, memory footprint, file I/O throughput, concurrency, and syntax verbosity.
  - Automated chart generation scripts (`import matplotlib.py`) producing comparative visualizations (`performance.png`, `memory_usage.png`, `code_verbosity.png`, `error_handling.png`, `syntax_clarity.png`).

---

## 4. Battery vs. Charging CPU Power Analytics

- **Stack:** Python, Matplotlib, Windows Power Telemetry
- **Problem Solved:** Measuring how laptop CPU performance scales and throttles when running compute workloads on battery power compared to AC charging mode.
- **What Was Built:**
  - Paired profiling scripts organized under `BATTERY MODE` and `CHARGING MODE` test harnesses to capture repeatable execution timings and resource behavior across power states.
  - Comparative visual reports plotting runtime variance between unplugged and plugged-in states.

---

<p align="center">
  <a href="dimlight-smartlight.md"><strong><- Previous: DimLight SmartLight</strong></a> ·
  <a href="../README.md"><strong>Back to Portfolio</strong></a> ·
  <a href="web-applications.md"><strong>Next: Full-Stack Web Apps -></strong></a>
</p>

<p align="center">
  <sub>© 2026 BA1Z3R Digital Studio. All rights reserved.</sub>
</p>
