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
<img width="1536" height="1024" alt="circuit diagram" src="https://github.com/user-attachments/assets/c4ca881c-df29-4bca-9f14-5d3895543722" />

