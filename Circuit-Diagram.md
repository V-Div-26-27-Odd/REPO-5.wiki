
<img width="1536" height="1024" alt="circuit diagram" src="https://github.com/user-attachments/assets/c895b54f-92b3-48a4-b790-2765be80080c" />
# Perpetual Calendar - Circuit Diagram

```mermaid
flowchart LR
    subgraph PowerSystem["🔋 Power Supply System"]
        Batt["7.4V Li-ion Battery Pack"] -->|7.4V +| Switch["Power Switch"]
        Switch -->|7.4V Rail| Reg["5V Step-Down Regulator"]
    end

    subgraph Controller["🧠 Microcontroller & RTC"]
        Reg -->|5V Power| ESP32["ESP32 DevKit"]
        RTC["DS3231 RTC Module"] <-->|I2C: SDA / SCL| ESP32
    end

    subgraph Drivers["⚙️ Motor Drivers & Actuators"]
        Switch -->|7.4V Power| L298N_1["L298N Motor Driver 1\n(Motors 1 & 2)"]
        Switch -->|7.4V Power| L298N_2["L298N Motor Driver 2\n(Motor 3)"]

        ESP32 -->|GPIO Control| L298N_1
        ESP32 -->|GPIO Control| L298N_2

        L298N_1 --> M1["Motor 1\n(Top Section / Date)"]
        L298N_1 --> M2["Motor 2\n(Middle Section / Month)"]
        L298N_2 --> M3["Motor 3\n(Bucket / Output / Year)"]
    end

    %% Shared Grounding Connections
    Batt -.-|Common GND| Reg
    Reg -.-|Common GND| ESP32
    ESP32 -.-|Common GND| L298N_1
    ESP32 -.-|Common GND| L298N_2