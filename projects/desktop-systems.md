<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/brand/ba1z3r-logo-horizontal-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="../assets/brand/ba1z3r-logo-horizontal-light.svg">
    <img alt="BA1Z3R Digital Studio" src="../assets/brand/ba1z3r-logo-horizontal-light.svg" width="320">
  </picture>
</p>

# Desktop & Systems Software

**[<- Back to Personal Projects Portfolio](../README.md)**

Three Windows desktop software suites built in VB.NET (WinForms) and Java (Swing/AWT) focusing on offline reliability, multi-role administration, and database integration.

---

## 1. Parent-Teacher QR Code Attendance System

- **Stack:** VB.NET, Windows Forms (WinForms), SQLite (`AttendanceSystem.db`), QR Code Generator & Scanner, PDF/Table Export
- **Problem Solved:** Speeds up classroom and event attendance logging on offline Windows laptops while giving teachers clean attendance summaries and exportable reports.
- **What Was Built:**
  - Dedicated desktop WinForms application supporting local roster management, batch QR code generation, and rapid QR check-in logging.
  - Automated attendance analytics and formatted report exports (`AttendanceTable`, `AttendanceMetrics`, and consolidated summary PDFs).
  - Precursor engineering foundation that directly informed later offline-first attendance architecture work.

---

## 2. Cinema Booking System (User & Admin Suite)

- **Stack:** VB.NET, Windows Forms (WinForms), MySQL (`MySql.Data.MySqlClient`)
- **Problem Solved:** Separates customer ticket purchasing from back-office movie scheduling and seat-inventory management across two coordinated desktop apps.
- **What Was Built:**
  - **Customer Application (`Cinema Booking System`):** Movie browsing, showtime selection, seat reservation, and ticket summary flow.
  - **Admin Application (`Cinema Booking System-ADMIN`):** Dedicated administrative console for managing movie listings, schedules, pricing, and booking records backed by MySQL queries.

---

## 3. Java Admin/Customer UI & Compiler Tools

- **Stack:** Java, Swing / AWT, Custom Lexical & Compiler Source
- **Problem Solved:** Explores dual-role desktop UI composition in Java alongside foundational compiler and language-processing mechanics.
- **What Was Built:**
  - Separate `AdminUI.java` and `CUSTOMER.java` desktop interfaces implementing role-specific workflows in pure Java GUI components.
  - Custom `compiler.java` implementation exploring tokenization, syntax handling, and structured source processing.

---

<p align="center">
  <a href="web-applications.md"><strong><- Previous: Full-Stack Web Apps</strong></a> ·
  <a href="../README.md"><strong>Back to Portfolio</strong></a> ·
  <a href="robotics-iot-foundations.md"><strong>Next: Robotics, IoT &amp; Foundations -></strong></a>
</p>

<p align="center">
  <sub>© 2026 BA1Z3R Digital Studio. All rights reserved.</sub>
</p>
