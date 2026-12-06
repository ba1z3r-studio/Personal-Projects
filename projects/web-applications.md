<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/brand/ba1z3r-logo-horizontal-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="../assets/brand/ba1z3r-logo-horizontal-light.svg">
    <img alt="BA1Z3R Digital Studio" src="../assets/brand/ba1z3r-logo-horizontal-light.svg" width="320">
  </picture>
</p>

# Full-Stack Web Applications

**[<- Back to Personal Projects Portfolio](../README.md)**

Seven full-stack web builds spanning edtech platforms, load-tested enrollment systems, SQL-backed hospitality management, authenticated email encryption, and e-commerce ordering.

---

## 1. EduQuestHub

- **Stack:** Python, Flask, SQLite, HTML5, CSS3, JavaScript
- **Problem Solved:** Centralizes self-paced learning modules, interactive quizzes, and learner progress inside one lightweight web portal.
- **What Was Built:**
  - Multi-page Flask web application backed by a local relational database (`edugames.db`) for storing quiz content, user sessions, and score progression.
  - Structured UI views for topic selection, quiz execution, and immediate performance feedback.

---

## 2. EduGame (Gamified Learning Platform)

- **Stack:** Python, Flask, JavaScript, Local AI Q&A Scripts
- **Problem Solved:** Keeps learners engaged during study drills by pairing game-style progression with automated question-answering helpers.
- **What Was Built:**
  - Gamified web learning flow with interactive scoring mechanics and modular challenge rounds.
  - Experimental Python AI Q&A modules (`Ai.py`, `download_models.py`) designed to answer topic questions from local text context.

---

## 3. QuizQuest

- **Stack:** Python, Flask, HTML5, CSS3, JavaScript
- **Problem Solved:** Provides a distraction-free web quiz runner for timed practice and instant review.
- **What Was Built:**
  - Lightweight Flask backend and responsive client templates supporting structured question banks, answer validation, and end-of-round score summaries.

---

## 4. Subject Enlisting System & Load Testing Suite

- **Stack:** Python, Flask, SQL (`subject_enlisting.sql`), Apache JMeter (`.jmx`)
- **Problem Solved:** Models high-concurrency subject enrollment workflows and validates how the server holds up under simulated peak traffic.
- **What Was Built:**
  - Complete Flask subject-enlisting web application with relational SQL schema (`subject_enlisting.sql`).
  - Dedicated Apache JMeter test plans (`Flask Test.jmx`, `Test Plan API.jmx`, `Thread Group.jmx`) to benchmark response latency, error rates, and throughput under concurrent load.

---

## 5. Hotel Management System

- **Stack:** Python, Flask, SQL (21 Schema & Query Scripts), HTML/CSS/JS
- **Problem Solved:** Replaces manual room ledgers with a structured booking, guest, and room-availability web system.
- **What Was Built:**
  - Full-stack Flask hospitality application backed by normalized relational SQL schemas covering rooms, reservations, guests, and billing workflows.
  - Clean separation between guest reservation flows and administrative room-status management.

---

## 6. Encrypted Mail & Messaging System (ChaCha20-Poly1305)

- **Stack:** Python, Flask, `ChaCha20-Poly1305` Authenticated Encryption (AEAD)
- **Problem Solved:** Protects email message confidentiality and tamper integrity end-to-end before messages leave the client.
- **What Was Built:**
  - Flask web mail interface supporting inbox viewing, message composition, drafts, and authenticated payload encryption/decryption using **ChaCha20-Poly1305**.
  - Key-management and decryption workflow tested against live message transport without exposing plaintext content in transit.

---

## 7. Sumeer Coffee Ordering Web App

- **Stack:** HTML5, CSS3, JavaScript, SQL (`hcifinal.sql`)
- **Problem Solved:** Gives small cafe operators a clean, mobile-friendly digital menu and checkout flow.
- **What Was Built:**
  - Responsive storefront UI (`Sumeer Coding`) supporting product browsing, beverage selection, cart calculations, and order summary generation across mobile and desktop viewports.

---

<p align="center">
  <a href="ai-nlp-research.md"><strong><- Previous: AI, NLP &amp; Analytics</strong></a> ·
  <a href="../README.md"><strong>Back to Portfolio</strong></a> ·
  <a href="desktop-systems.md"><strong>Next: Desktop &amp; Systems -></strong></a>
</p>

<p align="center">
  <sub>© 2026 BA1Z3R Digital Studio. All rights reserved.</sub>
</p>
