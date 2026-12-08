<div align="center">

<h1>⛽ ADC-Based Fuel Indicator</h1>

<p>
  <strong>A microcontroller-driven digital fuel level monitoring system using non-contact ultrasonic sensing and ADC signal processing.</strong>
</p>

![Patent App No](https://img.shields.io/badge/Patent_App_No-202341014141-ffb703?style=for-the-badge)
![Domain](https://img.shields.io/badge/Embedded_Systems-Microcontroller-00897B?style=for-the-badge)
![Sensor](https://img.shields.io/badge/Sensor-Ultrasonic_Level-1E88E5?style=for-the-badge)
![Processing](https://img.shields.io/badge/Signal-ADC_Filtering-6A1B9A?style=for-the-badge)

<p>
  <a href="#-key-features">Features</a> •
  <a href="#-system-workflow">Workflow</a> •
  <a href="#-hardware-components">Components</a> •
  <a href="#-project-images--patent">Images &amp; Patent</a>
</p>

</div>

---

## ✨ Key Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📡 Non-Contact Ultrasonic Sensing</h3>
      Measures distance to the fuel surface accurately without submerging mechanical float sensors inside the tank.
    </td>
    <td width="50%" valign="top">
      <h3>🔢 ADC Processing &amp; Filtering</h3>
      Converts analog/time-of-flight measurements through microcontroller ADC logic and noise filtering for stable readings.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📊 Digital Percentage Output</h3>
      Translates calibrated tank height directly into an easy-to-read fuel level percentage on a display module.
    </td>
    <td width="50%" valign="top">
      <h3>📜 Patented Engineering Design</h3>
      Filed under Indian <strong>Patent Application No: 202341014141</strong> for real-world tank monitoring applications.
    </td>
  </tr>
</table>

---

## ⚙️ System Workflow

```mermaid
flowchart LR
    classDef hw fill:#120924,stroke:#00f0ff,stroke-width:2px,color:#ffffff
    classDef proc fill:#1a1136,stroke:#ff007f,stroke-width:2px,color:#ffffff
    classDef out fill:#071f1a,stroke:#3ECF8E,stroke-width:2px,color:#ffffff

    TANK["⛽ Fuel Tank Surface"]:::hw --> US["📡 Ultrasonic Sensor<br/>Distance Measurement"]:::hw
    US --> MCU["🧠 Microcontroller<br/>ADC Processing &amp; Filtering"]:::proc
    MCU --> CALC["📐 Level Calibration<br/>Tank Volume %"]:::proc
    CALC --> DISP["🖥️ Display / Logger Output"]:::out
```

---

## 🧰 Hardware Components

<details>
<summary><strong>Click to expand bill of materials &amp; setup</strong></summary>

- **Microcontroller:** Arduino / compatible MCU
- **Sensor Module:** Ultrasonic distance sensor
- **Display Module:** Digital LCD / OLED readout (optional)
- **Power Supply:** Regulated DC supply
- **Prototype Setup:** Fuel tank test rig

</details>

> [!NOTE]
> Calibration constants in the microcontroller firmware map the measured empty-to-full sensor distance to `0%–100%` tank capacity.

---

## 📷 Project Images &amp; Patent

<details>
<summary><strong>Click to view prototype visuals &amp; patent filing (App. No: 202341014141)</strong></summary>

<br>

<div align="center">
  <img width="360" alt="ADC Fuel Indicator Prototype 1" src="https://github.com/user-attachments/assets/99908d9e-22ef-4a70-83c8-e866cd4f87ba" />
  <img width="360" alt="ADC Fuel Indicator Prototype 2" src="https://github.com/user-attachments/assets/a5e99631-d23f-48c1-91e9-d62f8bc2ce6a" />
  <img width="360" alt="ADC Fuel Indicator Prototype 3" src="https://github.com/user-attachments/assets/52be75b6-acbd-4515-8aa0-ce095036fb97" />
</div>

<br>

**Patent Application Number:** `202341014141`

![ADC Fuel Indicator Patent](https://github.com/user-attachments/assets/abcba713-4376-4fbd-8004-b0e2013751a3)

</details>

---

## 🤝 Author & License

Designed by **Kishorekumar S** ([itzzkishore](https://github.com/itzzkishore)) • Patent Application No: **202341014141**.
