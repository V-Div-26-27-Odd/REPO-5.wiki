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
    DrumDate --> StopDate[Stop card at<br>Stopper]

    MotorMonth --> DrumMonth[Rotate Month Drum<br>by 1 Position]
    DrumMonth --> StopMonth[Stop card at<br>Stopper]

    MotorYear --> DrumYear[Rotate Year Drum<br>by 1 Position]
    DrumYear --> StopYear[Stop card at<br>Stopper]

    StopDate --> Update[/Update Display<br>New Date, Month, Year/]
    StopMonth --> Update
    StopYear --> Update

    Update --> Stay([Stay on Current Date<br>Ready for Next Input Given By The RTC Module])
    Stay --> UserInput

