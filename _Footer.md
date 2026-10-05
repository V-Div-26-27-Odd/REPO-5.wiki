```mermaid
graph TD
    %% Main Node
    MAIN["MAIN FUNCTION: Display and Maintain the Correct Date"]

    %% Category Nodes
    MAIN --> INPUT["1. INPUT<br>(Receive Data and User Commands)"]
    MAIN --> PROCESS["2. PROCESS<br>(Calculate and Manage Date)"]
    MAIN --> OUTPUT["3. MECHANICAL OUTPUT<br>(Move and Display)"]

    %% Input Sub-nodes
    INPUT --> I1["1. Receive time data (RTC / Wi-Fi)"]
    INPUT --> I2["2. Receive user commands (buttons)"]
    INPUT --> I3["3. Set date manually (user input)"]
    INPUT --> I4["4. Receive power (5V USB)"]

    %% Process Sub-nodes
    PROCESS --> P5["5. Calculate date (ESP32)"]
    PROCESS --> P6["6. Calculate month (ESP32)"]
    PROCESS --> P7["7. Calculate year (ESP32)"]
    PROCESS --> P8["8. Detect leap year (algorithm)"]
    PROCESS --> P9["9. Update calendar (software logic)"]

    %% Mechanical Output Sub-nodes
    OUTPUT --> O10["10. Move servo (SG90)"]
    OUTPUT --> O11["11. Flip cards (mechanism)"]
    OUTPUT --> O12["12. Align cards (guides/rails)"]
    OUTPUT --> O13["13. Display date (flip panels)"]
    OUTPUT --> O14["14. Display month (flip panels)"]
    OUTPUT --> O15["15. Display year (flip panels)"]