# 🧠 Self-Recovering Operating System (Python Simulation)

A Python-based simulation of a **self-recovering operating system** that demonstrates how modern OS-level fault detection and autonomous recovery mechanisms work at a conceptual level.

This project is **not a real operating system**, but a **high-fidelity simulation** designed to model core OS behaviors such as process management, health monitoring, fault detection, and self-healing — all implemented in Python for clarity and experimentation.

---

## 📌 Overview

Modern computing systems increasingly rely on **autonomous recovery** to maintain reliability without manual intervention.  
This project explores how an operating system can:

- Monitor its internal state continuously
- Detect abnormal behavior or failures
- Recover automatically to restore system stability

The simulation mimics real OS subsystems and demonstrates how **self-healing principles** used in operating systems, distributed systems, and autonomous platforms can be modeled programmatically.

---

## ⚙️ Core Features

- **Process Simulation**
  - Simulates OS-like processes with lifecycle states: `Running`, `Waiting`, `Crashed`.

- **Health Monitoring System**
  - Continuously observes process behavior using a watchdog-style loop.

- **Fault Detection Engine**
  - Detects:
    - Unexpected process termination
    - Resource overuse
    - Unresponsive processes

- **Self-Recovery Mechanism**
  - Automatically restarts failed processes
  - Reallocates resources dynamically
  - Logs recovery actions

- **Logging & Diagnostics**
  - Maintains detailed logs for failures, recoveries, and system events.

- **Modular Architecture**
  - Components structured similar to real OS subsystems:
    - Process Manager
    - Health Monitor
    - Fault Detector
    - Recovery Manager

---

## 🧩 Conceptual Architecture
+-----------------------+
| Process Manager |
+----------+------------+
|
+----------v------------+
| Health Monitor |
+----------+------------+
|
+----------v------------+
| Fault Detection Unit |
+----------+------------+
|
+----------v------------+
| Recovery Manager |
+-----------------------+

