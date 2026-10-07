<h2 align="center">Means 1 (Reference Design) — Automated Perpetual Flip Calendar</h2>

<p align="center">
  <b>Overview:</b> An automated desktop split-flap calendar that mechanically updates and displays the date, month, and year using an ESP32 microcontroller, DC motor drive system, and rechargeable battery pack.
</p>

<br>

<table width="100%">
  <thead>
    <tr>
      <th align="left">Component</th>
      <th align="left">Function in System</th>
      <th align="center" width="10%">Qty</th>
      <th align="right" width="18%">Unit Price (INR)</th>
      <th align="right" width="18%">Total Price (INR)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Flip Cards / Drum Modules</b></td>
      <td>Display mechanisms showing Date, Month, and Year panels</td>
      <td align="center">3</td>
      <td align="right">₹350</td>
      <td align="right">₹1,050</td>
    </tr>
    <tr>
      <td><b>DC Geared Motor + pulley/gears
<img width="1536" height="1024" alt="i" src="https://github.com/user-attachments/assets/31d6b800-31ae-452a-b842-c3056d2b1ea9" /></b></td>
      <td>Rotational actuator driving the card drums via timing belt</td>
      <td align="center">1</td>
      <td align="right">₹300</td>
      <td align="right">₹300</td>
    </tr>
    <tr>
      <td><b>ESP32 Dev Board</b></td>
      <td>Central microcontroller for date logic and motor sequence control</td>
      <td align="center">1</td>
      <td align="right">₹400</td>
      <td align="right">₹400</td>
    </tr>
    <tr>
      <td><b>L298N Motor Driver Board</b></td>
      <td>Dual H-bridge module delivering power switching to the motor</td>
      <td align="center">1</td>
      <td align="right">₹160</td>
      <td align="right">₹160</td>
    </tr>
    <tr>
      <td><b>7.4V Li-ion Battery Pack</b></td>
      <td>Rechargeable DC power source for portable operation</td>
      <td align="center">1</td>
      <td align="right">₹450</td>
      <td align="right">₹450</td>
    </tr>
    <tr>
      <td><b>3D Printed Frame & Acrylic Bezel Case</b></td>
      <td>Protective enclosure and structural mounting frame</td>
      <td align="center">1</td>
      <td align="right">₹500</td>
      <td align="right">₹500</td>
    </tr>
    <tr>
      <td colspan="4" align="right"><b>Total Estimated Cost:</b></td>
      <td align="right"><b>₹2,860</b></td>
    </tr>
  </tbody>
</table>

<br>

<h3>Product System Description</h3>
<ul>
  <li><b>Core Processing:</b> The ESP32 board manages timing calculations and triggers motor actions to cycle the flip panels automatically.</li>
  <li><b>Mechanical Drive:</b> A DC geared motor linked via a timing belt and pulley system delivers high torque rotation to turn the split-flap drums accurately.</li>
  <li><b>Power & Enclosure:</b> The integrated 7.4V Li-ion battery allows for wireless operation inside a durable 3D printed chassis with a clear acrylic bezel face.</li>
</ul>