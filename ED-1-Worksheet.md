<!-- Problem Definition Section -->
<h2>Problem Definition</h2>
<p>
  Traditional flip calendars require the user to manually rotate a knob or mechanism every day to update the date. This can be inconvenient and requires continuous user interaction, while also making it difficult to automatically handle different month lengths, February, leap years, and year changes.
</p>
<p>
  The proposed project aims to design and develop an automated motorized flip calendar that displays Month, Day, and Year using separate rotating card drums. Each drum will be driven by a geared DC motor through a gear mechanism and controlled by an ESP32, which will automatically determine and update the correct date.
</p>

<hr />

<!-- System Q&A / System Requirements Table -->
<h3>System Analysis & Q&amp;A</h3>

<table>
  <thead>
    <tr>
      <th style="width: 5%;">#</th>
      <th style="width: 30%;">Questions</th>
      <th style="width: 47%;">Answer / Description</th>
      <th style="width: 6%; text-align: center;">Objective</th>
      <th style="width: 6%; text-align: center;">Function</th>
      <th style="width: 6%; text-align: center;">Constraint</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>How can I change the date without manually rotating the calendar?</td>
      <td>The ESP32 automatically controls the motors to rotate the Month, Day and Year drums through their gear mechanisms.</td>
      <td style="text-align: center;">✓</td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
    </tr>
    <tr>
      <td>2</td>
      <td>Will I still be able to see the month, day and year separately?</td>
      <td>Yes. The design has three independent flip sections: Month, Day and Year, each with its own drum.</td>
      <td style="text-align: center;">✓</td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
    </tr>
    <tr>
      <td>3</td>
      <td>How will the Month section change?</td>
      <td>A dedicated N20 geared motor drives the Month drum through a gear reduction mechanism, allowing it to advance one month at a time.</td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">✓</td>
      <td style="text-align: center;"></td>
    </tr>
    <tr>
      <td>4</td>
      <td>How will the Day section change?</td>
      <td>A second N20 geared motor independently rotates the Day drum, advancing it by one day when required.</td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">✓</td>
      <td style="text-align: center;"></td>
    </tr>
    <tr>
      <td>5</td>
      <td>How will the Year section change?</td>
      <td>A third N20 geared motor drives the Year drum, allowing the year to change independently once every 12 months.</td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">✓</td>
      <td style="text-align: center;"></td>
    </tr>
    <tr>
      <td>6</td>
      <td>Why are three motors needed instead of one motor?</td>
      <td>Separate motors allow the Month, Day and Year mechanisms to operate independently, making the system simpler to control and reducing complicated mechanical linkages.</td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">✓</td>
    </tr>
    <tr>
      <td>7</td>
      <td>How does the ESP32 know when to rotate the drums?</td>
      <td>The ESP32 receives programmed date information and sends control signals to the motor drivers to rotate the required motor by the required amount.</td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">✓</td>
      <td style="text-align: center;"></td>
    </tr>
    <tr>
      <td>8</td>
      <td>How will the motor know that the drum has reached the correct position?</td>
      <td>The encoder on each N20 motor provides rotational feedback to the ESP32, allowing it to monitor motor movement and stop at the correct position.</td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">✓</td>
      <td style="text-align: center;"></td>
    </tr>
    <tr>
      <td>9</td>
      <td>What happens when the month has fewer than 31 days?</td>
      <td>The ESP32's calendar logic determines the correct number of days in the current month and commands the Day motor accordingly.</td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">✓</td>
      <td style="text-align: center;"></td>
    </tr>
    <tr>
      <td>10</td>
      <td>What happens during February and leap years?</td>
      <td>The ESP32 calculates whether the current year is a leap year and automatically uses 28 or 29 days for February.</td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">✓</td>
      <td style="text-align: center;"></td>
    </tr>
    <tr>
      <td>11</td>
      <td>Will the cards flip smoothly or suddenly?</td>
      <td>The motor speed can be controlled by the ESP32, while the gear reduction provides higher torque and slower rotation for a smooth flipping action.</td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">✓</td>
    </tr>
    <tr>
      <td>12</td>
      <td>What prevents the cards from getting stuck while flipping?</td>
      <td>The drum uses an axle, bearings and controlled motor speed so the cards remain aligned and move through a consistent flipping path.</td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">✓</td>
    </tr>
    <tr>
      <td>13</td>
      <td>Can the calendar operate automatically every day?</td>
      <td>Yes. The ESP32 can maintain the date and automatically activate the Day motor at midnight, while Month and Year motors operate only when their values need to change.</td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">✓</td>
      <td style="text-align: center;"></td>
    </tr>
    <tr>
      <td>14</td>
      <td>What happens if the power is switched off?</td>
      <td>A battery-backed or stored-date system can retain the calendar state, and the ESP32 can restore the correct date when power returns.</td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">✓</td>
    </tr>
    <tr>
      <td>15</td>
      <td>Can I manually adjust the calendar if the date becomes incorrect?</td>
      <td>Yes. Manual adjustment can be provided through a simple ESP32 interface such as a button, Bluetooth/Wi-Fi control, or a setup mode, while normal operation remains fully automatic.</td>
      <td style="text-align: center;"></td>
      <td style="text-align: center;">✓</td>
      <td style="text-align: center;"></td>
    </tr>
  </tbody>
</table>