[ED](https://docs.google.com/spreadsheets/d/1MG-eM1rvUCAiCSzlumaakWj7RvlLgfDU/edit?usp=drive_link&ouid=100312121768103053365&rtpof=true&sd=true)

# Team-5: Design & Development Worksheet

| # | Questions | Answers | Objective | Function | Constraint |
|---|---|---|:---:|:---:|:---:|
| 1 | What is the main purpose of the calendar? | To display the correct date, month, year and time. | | ✓ | |
| 2 | How will the calendar know the correct date? | The ESP32 will use an RTC module to track the date and time. | | ✓ | |
| 3 | How will the date be displayed? | Individual mechanical flip panels will display the date. | | ✓ | |
| 4 | Why use flip panels? | They provide a clear and mechanical way to change the display. | ✓ | | |
| 5 | How will the month be changed? | The ESP32 will command the month flip mechanism. | | ✓ | |
| 6 | How will the year be changed? | The year flip panel will be updated when required. | | ✓ | |
| 7 | How will the system handle leap years? | The ESP32 will calculate leap years automatically. | | ✓ | |
| 8 | How will the user correct the date? | Buttons will allow the user to set or correct the date. | | ✓ | |
| 9 | What will control the flip mechanism? | SG90 servo motors will rotate the flip panels. | | ✓ | |
| 10 | How many servo motors will be used? | Three servos will control the date, month and year panels. | | | ✓ |
| 11 | What material will be used for the body? | Transparent or opaque acrylic sheets will be used. | | | ✓ |
| 12 | Why use acrylic instead of wood? | Acrylic is lightweight, clean-looking and easy to fabricate. | ✓ | | |
| 13 | How compact should the calendar be? | The target size is approximately 180 × 70 × 70 mm. | | | ✓ |
| 14 | Should the displayed information be easy to read? | Yes, large high-contrast numbers and letters will be used. | ✓ | | |
| 15 | Will the calendar also display time? | Yes, an OLED display will show time and day. | | ✓ | |
| 16 | What happens when power is switched off? | The RTC retains the date and time, and the system resumes after power returns. | | ✓ | |
| 17 | How will the flip panels be supported? | Each panel will use a hinge pin and mechanical support. | | ✓ | |
| 18 | Should the calendar be reliable? | Yes, the mechanism will use properly aligned panels and controlled servo movement. | ✓ | | |
| 19 | Should the design be attractive? | Yes, the acrylic housing will provide a modern and clean appearance. | ✓ | | |
| 20 | What are the main design priorities? | Reliability, compactness, ease of use, display clarity and aesthetics. | ✓ | | |

---

### Problem Definition
Design and develop a compact, automatic mechanical calendar that displays the day, month, and year clearly, while using a servo-driven rotary digit mechanism to automatically update the date based on real-time information from an RTC.