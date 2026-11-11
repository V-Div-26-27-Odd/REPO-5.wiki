# Perpetual Calendar - Working Flowchart

```mermaid
flowchart TD
    Start([Start]) --> Init[/Initialize ESP32<br>and Motor Drivers/]
    Init --> Display[/Display Current Date<br>e.g. 16 SEP 2026/]
    Display --> UserInput[User Presses Next / Previous Button<br>or Model Runs Automatically]

    UserInput --> MotorDate[Run Date Motor<br>1 Day]
    UserInput --> MotorMonth[Run Month Motor<br>1 Month]
    UserInput --> MotorYear[Run Year Motor<br>1 Year]

    MotorDate --> DrumDate[Rotate Date Drum<br>by 1 Position]
    DrumDate --> StopDate[Stop Motor at<br>Stopper]

    MotorMonth --> DrumMonth[Rotate Month Drum<br>by 1 Position]
    DrumMonth --> StopMonth[Stop Motor at<br>Stopper]

    MotorYear --> DrumYear[Rotate Year Drum<br>by 1 Position]
    DrumYear --> StopYear[Stop Motor at<br>Stopper]

    StopDate --> Update[/Update Display<br>New Date, Month, Year/]
    StopMonth --> Update
    StopYear --> Update

    Update --> Stay([Stay on Current Date<br>Ready for Next Input])
    Stay --> UserInput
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
