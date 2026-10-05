<h2>Project Contributors: Team 08</h2>

<table>
  <thead>
    <tr>
      <th>Serial No.</th>
      <th>Name</th>
      <th>GitHub ID</th>
      <th>Roll Number</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">1</td>
      <td>Anjum Tamboli</td>
      <td>anjumtamboli</td>
      <td align="center">2240</td>
    </tr>
    <tr>
      <td align="center">2</td>
      <td>Jyothi Swaroop HJ</td>
      <td>jyothiswaroop0827</td>
      <td align="center">2244</td>
    </tr>
    <tr>
      <td align="center">3</td>
      <td>Pooja Jadar</td>
      <td>PoojaJadar09</td>
      <td align="center">2230</td>
    </tr>
    <tr>
      <td align="center">4</td>
      <td>Shreyas</td>
      <td>shrey-yess</td>
      <td align="center">2234</td>
    </tr>
    <tr>
      <td align="center">5</td>
      <td>Smrithi</td>
      <td>Smrithi123-hub</td>
      <td align="center">2213</td>
    </tr>
  </tbody>
</table>

<h2>00 ED Worksheet - Team 08</h2>

<table>
  <thead>
    <tr>
      <th>#</th>
      <th>Questions</th>
      <th>Answers</th>
      <th>Objective</th>
      <th>Function</th>
      <th>Constraint</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>What is the main purpose of the calendar?</td>
      <td>To display the correct date, month, year and time.</td>
      <td></td>
      <td align="center">✓</td>
      <td></td>
    </tr>
    <tr>
      <td>2</td>
      <td>How will the calendar know the correct date?</td>
      <td>The ESP32 will use an RTC module to track the date and time.</td>
      <td></td>
      <td align="center">✓</td>
      <td></td>
    </tr>
    <tr>
      <td>3</td>
      <td>How will the date be displayed?</td>
      <td>Individual mechanical flip panels will display the date.</td>
      <td></td>
      <td align="center">✓</td>
      <td></td>
    </tr>
    <tr>
      <td>4</td>
      <td>Why use flip panels?</td>
      <td>They provide a clear and mechanical way to change the display.</td>
      <td align="center">✓</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>5</td>
      <td>How will the month be changed?</td>
      <td>The ESP32 will command the month flip mechanism.</td>
      <td></td>
      <td align="center">✓</td>
      <td></td>
    </tr>
    <tr>
      <td>6</td>
      <td>How will the year be changed?</td>
      <td>The year flip panel will be updated when required.</td>
      <td></td>
      <td align="center">✓</td>
      <td></td>
    </tr>
    <tr>
      <td>7</td>
      <td>How will the system handle leap years?</td>
      <td>The ESP32 will calculate leap years automatically.</td>
      <td></td>
      <td align="center">✓</td>
      <td></td>
    </tr>
    <tr>
      <td>8</td>
      <td>How will the user correct the date?</td>
      <td>Buttons will allow the user to set or correct the date.</td>
      <td></td>
      <td align="center">✓</td>
      <td></td>
    </tr>
    <tr>
      <td>9</td>
      <td>What will control the flip mechanism?</td>
      <td>SG90 servo motors will rotate the flip panels.</td>
      <td></td>
      <td align="center">✓</td>
      <td></td>
    </tr>
    <tr>
      <td>10</td>
      <td>How many servo motors will be used?</td>
      <td>Three servos will control the date, month and year panels.</td>
      <td></td>
      <td></td>
      <td align="center">✓</td>
    </tr>
    <tr>
      <td>11</td>
      <td>What material will be used for the body?</td>
      <td>Transparent or opaque acrylic sheets will be used.</td>
      <td></td>
      <td></td>
      <td align="center">✓</td>
    </tr>
    <tr>
      <td>12</td>
      <td>Why use acrylic instead of wood?</td>
      <td>Acrylic is lightweight, clean-looking and easy to fabricate.</td>
      <td align="center">✓</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>13</td>
      <td>How compact should the calendar be?</td>
      <td>The target size is approximately 180 × 70 × 70 mm.</td>
      <td></td>
      <td></td>
      <td align="center">✓</td>
    </tr>
    <tr>
      <td>14</td>
      <td>Should the displayed information be easy to read?</td>
      <td>Yes, large high-contrast numbers and letters will be used.</td>
      <td align="center">✓</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>15</td>
      <td>Will the calendar also display time?</td>
      <td>Yes, an OLED display will show time and day.</td>
      <td></td>
      <td align="center">✓</td>
      <td></td>
    </tr>
    <tr>
      <td>16</td>
      <td>What happens when power is switched off?</td>
      <td>The RTC retains the date and time, and the system resumes after power returns.</td>
      <td></td>
      <td align="center">✓</td>
      <td></td>
    </tr>
    <tr>
      <td>17</td>
      <td>How will the flip panels be supported?</td>
      <td>Each panel will use a hinge pin and mechanical support.</td>
      <td></td>
      <td align="center">✓</td>
      <td></td>
    </tr>
    <tr>
      <td>18</td>
      <td>Should the calendar be reliable?</td>
      <td>Yes, the mechanism will use properly aligned panels and controlled servo movement.</td>
      <td align="center">✓</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>19</td>
      <td>Should the design be attractive?</td>
      <td>Yes, the acrylic housing will provide a modern and clean appearance.</td>
      <td align="center">✓</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>20</td>
      <td>What are the main design priorities?</td>
      <td>Reliability, compactness, ease of use, display clarity and aesthetics.</td>
      <td align="center">✓</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>

<h3>Problem Definition</h3>
<p>Design and develop a compact, automatic mechanical calendar that displays the day, month, and year clearly, while using a servo-driven rotary digit mechanism to automatically update the date based on real-time information from an RTC.</p>