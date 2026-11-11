# Perpetual Calendar - Bill of Materials & Circuit Setup

## 📦 Required Components List

| Component | Quantity | Purpose / Description |
| :--- | :---: | :--- |
| **ESP32 DevKit** | 1 | Primary microcontroller managing motor logic & RTC timing |
| **7.4V Li-ion Battery Pack** | 1 | Main system power source |
| **Power Switch** | 1 | Master ON/OFF inline power switch |
| **5V Step-Down Regulator** | 1 | Converts 7.4V battery output to stable 5V for ESP32 |
| **DS3231 RTC Module** | 1 | High-precision Real-Time Clock module (I2C interface) |
| **L298N Motor Driver** | 2 | Dual H-bridge motor drivers (Driver 1: M1 & M2, Driver 2: M3) |
| **DC Gear Motors** | 3 | Actuators for Date (Top), Month (Middle), and Year (Output) drums |

---

## ⚡ Circuit Architecture (Mermaid Diagram)

```mermaid
flowchart LR
    subgraph Power["🔋 Power System"]
        Batt["7.4V Li-ion Battery Pack"] -->|7.4V +| Switch["Power Switch"]
        Switch -->|7.4V Rail| Reg["5V Buck Step-Down Regulator"]
    end

    subgraph Control["🧠 Processing & Timing"]
        Reg -->|5V Power| ESP32["ESP32 DevKit"]
        RTC["DS3231 RTC Module"] <-->|I2C: SDA / SCL| ESP32
    end

    subgraph Actuators["⚙️ Motor Drivers & Motors"]
        Switch -->|7.4V Power| L298N_1["L298N Driver 1\n(Motors 1 & 2)"]
        Switch -->|7.4V Power| L298N_2["L298N Driver 2\n(Motor 3)"]

        ESP32 -->|Control Signals| L298N_1
        ESP32 -->|Control Signals| L298N_2

        L298N_1 --> M1["Motor 1\n(Top / Date Section)"]
        L298N_1 --> M2["Motor 2\n(Middle / Month Section)"]
        L298N_2 --> M3["Motor 3\n(Bucket / Year Output)"]
    end

    Batt -.-|Common GND| Reg
    Reg -.-|Common GND| ESP32
    ESP32 -.-|Common GND| L298N_1
    ESP32 -.-|Common GND| L298N_2