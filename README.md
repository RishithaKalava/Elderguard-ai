# ELDERGUARD AI – Intelligent Elderly Fall Detection & Emergency Assistance

An interactive, edge-first healthcare telemetry web application that simulates a 3-axis accelerometer stream, extracts sliding-window kinematic features, classifies movement using an in-browser CART Decision Tree, and runs a cancellable emergency assistance workflow.

> **Demonstration & Safety Notice:** This application uses reproducible synthetic accelerometer data and operates in **Simulated Test Mode** by default. Model metrics reflect performance on a held-out synthetic test split and do not represent clinical validation. The emergency workflow never automatically contacts emergency services; phone dialer actions (`tel:`) require explicit user interaction.

---

## Core Edge-AI Pipeline

```text
3-Axis Accelerometer (X, Y, Z @ 50 Hz)
  → Zero-G Calibration & Euclidean Magnitude √(X² + Y² + Z²)
  → Sliding Window Buffer (25 samples)
  → Feature Extraction (9 Statistical & Kinematic Features)
  → CART Decision Tree Classifier (Gini Impurity)
  → Activity Classification (Normal / Abnormal / Fall Detected)
  → Emergency Countdown & Caregiver Assistance (Simulated)
