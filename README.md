# 🔍 Metal Detector Circuit — Analog Integrated Circuit Project

> A low-cost, portable metal detector circuit built using the IC 555 timer and an insulated copper coil. Designed as part of the **ECB1204 – Analog Integrated Circuit** course at M. Kumarasamy College of Engineering (Autonomous).

---

## 📌 Project Overview

This project implements a metal detector circuit that detects metallic objects by sensing changes in electromagnetic inductance. When a metal object comes near the copper coil, the inductance changes, altering the oscillator frequency — which is then converted into an audible sound via a speaker.

**Department:** Electronics and Communication Engineering  
**Institution:** M. Kumarasamy College of Engineering (Autonomous), Karur – 639113  
**Submitted by:** Jeevithasri R  
**Academic Year:** November 2024

---

## 🎯 Problem Statement

Design a metal detector circuit that can:
- Efficiently detect metallic objects with high sensitivity and reliability
- Provide clear **audio indication** upon detection
- Operate in a **small to medium range**
- Be **compact, portable, and low-cost**
- Use **minimal power**
- Reduce interference from environmental factors

**Suitable for:** Safety checks, locating lost items, treasure hunting, small-scale industrial use.

---

## ⚙️ How It Works

The circuit is based on the principle of **electromagnetic induction**:

1. The **IC 555 timer** is configured in **astable mode** to generate an oscillating AC signal.
2. This signal is passed through a **100-turn insulated copper coil**, creating a magnetic field.
3. When a **metal object** comes near the coil, eddy currents are induced in the metal, changing the coil's inductance.
4. This inductance change **alters the oscillator frequency**.
5. The frequency change is detected and converted into an **audible tone** via the speaker.

---

## 🧰 Components Required

| Component               | Specification         | Quantity |
|------------------------|-----------------------|----------|
| Timer IC               | IC 555                | 1        |
| Speaker                | 8 Ω / 0.5W           | 1        |
| Resistor               | 100 KΩ               | 1        |
| Electrolytic Capacitor | 25V                   | 3        |
| Disc Capacitor         | 0.01 µF               | 1        |
| Insulated Copper Coil  | 100 turns, 6 cm dia   | 1        |
| Battery                | 5V                    | 1        |

---

## 💰 Bill of Materials (Cost)

| Component               | Cost (INR) |
|------------------------|------------|
| IC 555 Timer           | ₹20        |
| Speaker                | ₹30        |
| Resistor               | ₹1         |
| Electrolytic Capacitor | ₹2         |
| Disc Capacitor         | ₹5         |
| Insulated Copper Coil  | ₹40        |
| Battery                | ₹40        |
| **Total**              | **₹138**   |

---

## 🔩 Component Explanations

### IC 555 Timer
Acts as an **astable oscillator** — generates an alternating signal that drives the copper coil and creates the electromagnetic field.

### Insulated Copper Coil (100 turns, 6 cm)
The **sensing element** of the circuit. Metal objects near the coil induce eddy currents, changing the coil's inductance and altering the oscillation frequency.

### Speaker (8 Ω / 0.5W)
Converts the electrical signal changes into **audible sound**. A change in tone = metal detected.

### Resistor (100 KΩ)
Controls current flow and works with capacitors to **set the oscillator frequency**.

### Electrolytic Capacitors (25V × 3)
Stabilize voltage, smooth fluctuations, and help determine **timing and frequency** of oscillations.

### Disc Capacitor (0.01 µF)
Fine-tunes the oscillator frequency and **filters high-frequency noise**.

### Battery (5V)
Powers the entire circuit — timer, coil, and speaker.

---

## 📐 Circuit Design Summary

- IC 555 in **astable mode**
- 100 KΩ resistor + capacitors set the frequency
- Copper coil (100 turns, 6 cm diameter) acts as the sensor
- 8 Ω speaker provides audio output
- Powered by a 5V battery

---

## 🖼️ Circuit Diagram

![Circuit Diagram](circuit%20diagram.png)

---

## 🔧 Hardware Model

![Hardware Model](hardware.png)

---

## ✅ Results

The metal detector circuit successfully:
- Detected metallic objects with **clear audio feedback**
- Demonstrated **low power consumption**
- Showed effective resistance to **non-metallic interference**
- Proved to be a **reliable and scalable** foundation for future improvements

> Minor susceptibility to electromagnetic noise was observed in highly noisy environments.

---

## 🚀 Future Improvements

- Enhanced sensitivity for detecting smaller/deeper metals
- Environmental noise calibration
- LED visual indicator in addition to audio
- Adjustable sensitivity control (potentiometer)
- PCB design for compact form factor

---

## 📜 License

Submitted for academic purposes under  
**ECB1204 – Analog Integrated Circuit**, B.E. (ECE)  
M. Kumarasamy College of Engineering (Autonomous), Anna University Chennai.

---

## 🙏 Acknowledgements

Special thanks to:
- **Dr. R. Rajesh Kanna M.E., Ph.D.** – Project Supervisor
- **Dr. A. Kavitha M.E., Ph.D.** – Head of Department, ECE
- **M. Kumarasamy College of Engineering (Autonomous)**
