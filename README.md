# 👟 SmartShoe for Real-Time Ground Reaction Force Estimation using Edge-Deployed MLP

> **Description**: I worked to make a wireless, portable Smart Shoe system for real-time prediction of Ground Reaction Forces (GRF), temporal gait parameters, and Center of Pressure (CoP) using edge-deployed machine learning. The insole integrates four sealed silicone air bladder coils connected to differential pressure sensors, sampling foot pressure at the toe, metatarsophalangeal (1-2 and 3-4), and heel regions. A custom-trained Convolutional Neural Network was quantized and deployed on a Portenta H7 microcontroller via the MicroFlow library for onboard inference. The system was validated against AMTI Force Plates (gold standard, Fz capacity: 1112 N) and the VICON Nexus motion capture system. A subsequent clinical study with five healthy and five Parkinson's disease participants demonstrated statistically significant differences in pressure distribution and force profiles across diverse terrains.


<div align="center">

<p float="left">
<img src="Images/Shoe.jpeg" alt="Competition Stack" width="40%" />
  <img src="Images/ShoeFP.jpeg" alt="Robot Setup" width="36%" />
</p>

</div>


---

## 📋 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)

---

## 🎯 Overview

Ground Reaction Forces (GRF) are fundamental biomechanical metrics used in clinical gait assessment, sports performance analysis, and rehabilitation monitoring. Traditionally, GRF measurement requires laboratory-grade force plates — expensive, spatially confined, and impractical for continuous real-world use. This project develops a **fully wireless, wearable Smart Shoe** that predicts GRF in real-time using embedded machine learning, without requiring any external laboratory equipment.

The system uses a custom-designed insole with four silicone air bladder coils positioned at anatomically relevant foot regions (toe, MTP 1-2, MTP 3-4, heel). Each coil acts as a pressure pad connected to a differential pressure sensor, capturing the dynamic pressure distribution during gait. Combined with 6-axis IMU data, the sensor fusion provides a rich representation of foot biomechanics for GRF prediction.

A Multi-Layer Perceptron is trained offline in Python using data collected concurrently from the Smart Shoe and AMTI Force Plates. The model is then quantized and deployed directly onto the microcontroller via MicroFlow, enabling on-board real-time inference without any external compute. Wireless transmission sends predictions and raw sensor readings to a companion device for monitoring.

**Clinical Validation**: Beyond healthy subjects, the system was applied in a study comparing five healthy and five elderly Parkinson's disease participants across diverse walking terrains. The resulting GRF and pressure data revealed statistically significant differences between populations, demonstrating the system's sensitivity and clinical utility.

---

## ✨ Key Features

### 🔧 Core Capabilities

- ✅ **Air Bladder Insole** — 4 sealed silicone coil pressure pads at toe, MTP 1-2, MTP 3-4, heel
- ✅ **Differential Pressure Sensors** — Sparkfun Qwiic Micropressure connected via 4-channel multiplexer
- ✅ **6-DOF IMU** — ICM-20948 at heel for temporal gait parameter validation
- ✅ **On-Board CNN Inference** — MLP quantized and deployed via MicroFlow on Portenta H7
- ✅ **Wireless Transmission** — Real-time GRF prediction without tethering
- ✅ **AMTI Force Plate Validation** — Gold-standard M-shaped GRF curve reproduction
- ✅ **VICON Nexus Integration** — Synchronized motion capture for temporal gait validation
- ✅ **Clinical Application** — Parkinson's vs. healthy cohort comparison on diverse terrains
- ✅ **CoP Estimation** — Center of Pressure tracking from pressure distribution

---

## 🏗️ System Architecture

### Data Flow

```
        Pressure Sensors (x4) + IMU (6-axis)
                      │
                      ▼
              Portenta H7 MCU
              Drift + saturation correction
                      │
                      ▼
             On-board MLP inference
             (MicroFlow quantized model)
                      │
              ┌───────┴────────┐
              │                │
              ▼                ▼
        GRF prediction    Raw sensor log
        (wireless tx)     (SD card)
              │
              ▼
        Companion device
        Gait dashboard
        (GRF, CoP, temporal params)
```

---

<div align="center">

### 👟 From Wearable Shoe to Clinical GRF — Edge AI for Real-World Gait Analysis

**Air Bladder Insole → Pressure + IMU → On-Board CNN → Wireless GRF Prediction**


---

[⬆ Back to Top](#-smart-shoe-for-wireless-ground-reaction-force-prediction-using-on-board-deep-learning)

</div>

---