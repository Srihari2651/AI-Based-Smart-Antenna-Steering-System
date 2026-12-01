<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2C2C2C,100:C0C0C0&fontColor=ffffff&fontSize=46&height=180&width=1200&text=AI%20Based%20Antenna%20Predication%20System&desc=ESP32%20%C2%B7%20nRF24%20%C2%B7%20RandomForest%20Module&descSize=18&descAlignY=68" alt="Embedded C Learning" width="100%" />
</p>


[![Domain](https://img.shields.io/badge/Domain-RF%20%26%20Wireless%20Comms-0A66C2?style=for-the-badge)](.)
[![MCU](https://img.shields.io/badge/Controller-ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)](.)
[![RF](https://img.shields.io/badge/Transceivers-4x%20nRF24L01+%20PA%2FLNA-2EA44F?style=for-the-badge)](.)
[![ML](https://img.shields.io/badge/ML%20Model-Random%20Forest-F7931E?style=for-the-badge&logo=python&logoColor=white)](.)

<p>
  <a href="#-project-overview">Overview</a> •
  <a href="#-system-architecture">Architecture</a> •
  <a href="#-hardware-setup">Hardware</a> •
  <a href="#-ai--signal-processing-pipeline">AI Pipeline</a> •
  <a href="#-repository-structure">Repo Structure</a> •
  <a href="#-getting-started">Getting Started</a>
</p>

</div>

---
## 📌 Project Overview

**Ever wondered how a wireless system can "sense" where a signal is coming from without bulky mechanical radar?**

Our **AI-Based Antenna Beam Prediction System** pinpoints the exact direction of an incoming **2.4 GHz wireless signal** in real time. Instead of relying on complex phase-shifting hardware, we combine multi-node RF sensing with machine learning to turn raw signal variations into an accurate Angle of Arrival (AoA) prediction.

### ⚙️ How It All Comes Together
* **The Signal Source:** A **2.4 GHz nRF24L01+ transmitter** broadcasts wireless test packets from different directions.
* **The RF Ear:** A multi-receiver array of **nRF24L01+ PA/LNA modules** captures the incoming wave simultaneously, picking up subtle spatial differences in signal strength and link behavior.
* **The Embedded Brain:** An **ESP32 microcontroller** (working alongside an **Arduino Uno** and an **OLED display**) gathers the live receiver readings and renders the output right on screen.
* **The AI Intelligence:** A trained **Random Forest machine learning model** analyzes those multi-receiver signal patterns to predict the exact incoming angle -60° to +60°, giving the system the directional awareness needed for smart beam steering.
