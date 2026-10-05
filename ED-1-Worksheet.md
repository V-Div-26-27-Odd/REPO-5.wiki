<div align="center">

# ED1 – Problem Definition

</div>

<table>
  <thead>
    <tr>
      <th width="5%">No.</th>
      <th width="30%">Questions</th>
      <th width="40%">Answers / Proposed Solution</th>
      <th width="10%">Objective</th>
      <th width="10%">Function</th>
      <th width="10%">Constraint</th>
    </tr>
  </thead>

  <tbody>

    <tr>
      <td align="center"><b>1</b></td>
      <td>
        How can I change the date without manually rotating the calendar?
      </td>
      <td>
        The ESP32 automatically controls the motors to rotate the Month, Day
        and Year drums through their gear mechanisms.
      </td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td align="center"><b>2</b></td>
      <td>
        Will I still be able to see the month, day and year separately?
      </td>
      <td>
        Yes. The design has three independent flip sections: Month, Day and
        Year, each with its own drum.
      </td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td align="center"><b>3</b></td>
      <td>
        How will the Month section change?
      </td>
      <td>
        A dedicated N20 geared motor drives the Month drum through a geared
        rotation mechanism, allowing it to advance one month at a time.
      </td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td align="center"><b>4</b></td>
      <td>
        How will the Day section change?
      </td>
      <td>
        A second N20 geared motor independently rotates the Day drum,
        advancing it one day when required.
      </td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td align="center"><b>5</b></td>
      <td>
        How will the Year section change?
      </td>
      <td>
        A third N20 geared motor drives the Year drum, allowing the year to
        change independently once every 12 months.
      </td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td align="center"><b>6</b></td>
      <td>
        Why are three motors needed instead of one motor?
      </td>
      <td>
        Separate motors allow the Month, Day and Year mechanisms to operate
        independently, making the system simpler to control and reducing
        complicated mechanical linkages.
      </td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td align="center"><b>7</b></td>
      <td>
        How does the ESP32 know when to rotate the drums?
      </td>
      <td>
        The ESP32 receives programmed date information and sends control
        signals to the motor drivers to rotate the required motor by the
        required amount.
      </td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td align="center"><b>8</b></td>
      <td>
        How does the motor know that the drum has reached the correct position?
      </td>
      <td>
        The encoder on each N20 motor provides rotational feedback to the
        ESP32, allowing the motor to stop at the correct position.
      </td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td align="center"><b>9</b></td>
      <td>
        What happens when the month has fewer than 31 days?
      </td>
      <td>
        The ESP32's calendar logic determines the correct number of days in
        the current month and commands the Day motor accordingly.
      </td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td align="center"><b>10</b></td>
      <td>
        What happens during February and leap years?
      </td>
      <td>
        The ESP32 calculates whether the current year is a leap year and
        automatically uses 28 or 29 days for February.
      </td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td align="center"><b>11</b></td>
      <td>
        Will the cards flip smoothly or suddenly?
      </td>
      <td>
        The motor speed can be controlled by the ESP32, while the gear
        reduction provides higher torque and slower rotation for a smooth
        flipping action.
      </td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td align="center"><b>12</b></td>
      <td>
        What prevents the cards from getting stuck while flipping?
      </td>
      <td>
        The drum uses an axle, bearings and controlled motor speed so the
        cards remain aligned and move through a consistent flipping path.
      </td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td align="center"><b>13</b></td>
      <td>
        Can the calendar operate automatically every day?
      </td>
      <td>
        Yes. The ESP32 can maintain the date and automatically activate the
        Day motor at midnight, while the Month and Year motors operate only
        when their values need to change.
      </td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td align="center"><b>14</b></td>
      <td>
        What happens if the power is switched off?
      </td>
      <td>
        A battery-backed RTC or stored date system can retain the calendar
        state, and the ESP32 can restore the correct date when power returns.
      </td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

    <tr>
      <td align="center"><b>15</b></td>
      <td>
        Can I manually adjust the calendar if the date becomes incorrect?
      </td>
      <td>
        Yes. Manual adjustment can be provided through a simple ESP32
        interface such as buttons, Bluetooth/Wi-Fi control, or a setup mode,
        while normal operation remains fully automatic.
      </td>
      <td></td>
      <td></td>
      <td></td>
    </tr>

  </tbody>
</table>

<br>

<div align="center">

## Problem Definition

</div>

<table>
  <tr>
    <td>

      Traditional flip calendars require the user to manually rotate a knob
      or mechanism every day to update the date. This can be inconvenient and
      requires continuous user interaction, while also making it difficult to
      automatically handle different month lengths, February, leap years, and
      year changes.

    </td>
  </tr>
</table>

<br>

<table>
  <tr>
    <td>

      The proposed project aims to design and develop an automated motorized
      flip calendar that displays Month, Day, and Year using separate rotating
      card drums. Each drum will be driven by a geared DC motor through a gear
      mechanism and controlled by an ESP32, which will automatically determine
      and update the correct date.

    </td>
  </tr>
</table>

<br>

---

## System Overview

```text
                    ┌──────────────────────┐
                    │        ESP32         │
                    │  Main Controller     │
                    └──────────┬───────────┘
                               │
             ┌─────────────────┼─────────────────┐
             │                 │                 │
             ▼                 ▼                 ▼
      ┌────────────┐    ┌────────────┐    ┌────────────┐
      │ DAY MOTOR  │    │MONTH MOTOR │    │ YEAR MOTOR │
      │   N20      │    │    N20     │    │    N20     │
      └─────┬──────┘    └─────┬──────┘    └─────┬──────┘
            │                 │                 │
            ▼                 ▼                 ▼
      ┌──────────┐      ┌──────────┐      ┌──────────┐
      │Day Drum  │      │Month Drum│      │Year Drum │
      │ 1–31     │      │ Jan–Dec  │      │ 2026...  │
      └──────────┘      └──────────┘      └──────────┘

                               ▲
                               │
                        ┌──────┴──────┐
                        │   DS3231    │
                        │     RTC     │
                        └─────────────┘