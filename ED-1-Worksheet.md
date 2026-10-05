<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ED1 - Problem Definition</title>

  <style>
    body {
      font-family: Arial, Helvetica, sans-serif;
      background: #ffffff;
      color: #222;
      margin: 30px;
      line-height: 1.5;
    }

    h1 {
      text-align: center;
      color: #1f4e78;
      border-bottom: 3px solid #1f4e78;
      padding-bottom: 10px;
    }

    h2 {
      color: #1f4e78;
      margin-top: 35px;
      padding: 10px;
      background: #d9eaf7;
      border-left: 6px solid #1f4e78;
    }

    .table-container {
      overflow-x: auto;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 15px;
      min-width: 1000px;
    }

    th {
      background: #8faadc;
      color: #000;
      border: 1px solid #666;
      padding: 10px;
      text-align: center;
      font-weight: bold;
    }

    td {
      border: 1px solid #999;
      padding: 10px;
      vertical-align: top;
    }

    tr:nth-child(even) {
      background: #f2f2f2;
    }

    .question {
      width: 27%;
    }

    .answer {
      width: 36%;
    }

    .objective {
      width: 12%;
      background: #e2f0d9;
    }

    .function {
      width: 12%;
      background: #fff2cc;
    }

    .constraint {
      width: 13%;
      background: #fce4d6;
    }

    .problem-definition {
      background: #f8f9fa;
      border: 1px solid #aaa;
      border-radius: 6px;
      padding: 20px;
      margin-top: 15px;
      text-align: justify;
    }

    .problem-definition p {
      margin-bottom: 15px;
    }

    .highlight {
      font-weight: bold;
      color: #1f4e78;
    }
  </style>
</head>

<body>

  <h1>ED1 - Problem Definition</h1>

  <h2>Questions, Answers, Objectives, Functions and Constraints</h2>

  <div class="table-container">

    <table>

      <thead>
        <tr>
          <th>No.</th>
          <th class="question">Question</th>
          <th class="answer">Answer</th>
          <th class="objective">Objective</th>
          <th class="function">Function</th>
          <th class="constraint">Constraint</th>
        </tr>
      </thead>

      <tbody>

        <tr>
          <td>1</td>
          <td>
            How can I change the date without manually rotating the calendar?
          </td>
          <td>
            The ESP32 automatically controls the motors to rotate the
            Month, Day and Year drums through their gear mechanisms.
          </td>
          <td>✓</td>
          <td></td>
          <td></td>
        </tr>

        <tr>
          <td>2</td>
          <td>
            Will I still be able to see the month, day and year separately?
          </td>
          <td>
            Yes. The design has three independent flip sections:
            Month, Day and Year, each with its own drum.
          </td>
          <td></td>
          <td>✓</td>
          <td></td>
        </tr>

        <tr>
          <td>3</td>
          <td>
            How will the Month section change?
          </td>
          <td>
            A dedicated N20 geared motor drives the Month drum through
            a gear reduction mechanism, allowing it to advance one month
            at a time.
          </td>
          <td></td>
          <td>✓</td>
          <td></td>
        </tr>

        <tr>
          <td>4</td>
          <td>
            How will the Day section change?
          </td>
          <td>
            A second N20 geared motor independently rotates the Day drum,
            advancing it by one day when required.
          </td>
          <td></td>
          <td>✓</td>
          <td></td>
        </tr>

        <tr>
          <td>5</td>
          <td>
            How will the Year section change?
          </td>
          <td>
            A third N20 geared motor drives the Year drum, allowing
            the year to change independently once every 12 months.
          </td>
          <td></td>
          <td>✓</td>
          <td></td>
        </tr>

        <tr>
          <td>6</td>
          <td>
            Why are three motors needed instead of one motor?
          </td>
          <td>
            Separate motors allow the Month, Day and Year mechanisms
            to operate independently, simplifying control and reducing
            complicated mechanical linkages.
          </td>
          <td>✓</td>
          <td></td>
          <td></td>
        </tr>

        <tr>
          <td>7</td>
          <td>
            How does the ESP32 know when to rotate the drums?
          </td>
          <td>
            The ESP32 receives programmed date information and sends
            control signals to the motor drivers to rotate the required
            motor by the required amount.
          </td>
          <td></td>
          <td>✓</td>
          <td></td>
        </tr>

        <tr>
          <td>8</td>
          <td>
            How will the motor know that the drum has reached the correct position?
          </td>
          <td>
            An encoder on each N20 motor provides rotational feedback
            to the ESP32, allowing the controller to monitor movement
            and stop the motor at the correct position.
          </td>
          <td></td>
          <td>✓</td>
          <td>✓</td>
        </tr>

        <tr>
          <td>9</td>
          <td>
            What happens when the month has fewer than 31 days?
          </td>
          <td>
            The ESP32 calendar logic determines the correct number of
            days in the current month and commands the Day motor accordingly.
          </td>
          <td>✓</td>
          <td>✓</td>
          <td></td>
        </tr>

        <tr>
          <td>10</td>
          <td>
            What happens during February and leap years?
          </td>
          <td>
            The ESP32 calculates whether the current year is a leap year
            and automatically uses 28 or 29 days for February.
          </td>
          <td>✓</td>
          <td>✓</td>
          <td></td>
        </tr>

        <tr>
          <td>11</td>
          <td>
            Will the cards flip smoothly or suddenly?
          </td>
          <td>
            Motor speed can be controlled by the ESP32, while gear
            reduction provides higher torque and slower rotation for
            a smooth flipping action.
          </td>
          <td>✓</td>
          <td>✓</td>
          <td></td>
        </tr>

        <tr>
          <td>12</td>
          <td>
            What prevents the cards from getting stuck while flipping?
          </td>
          <td>
            The drum uses an axle, bearings and controlled motor speed
            so that the cards remain aligned and move through a
            consistent flipping path.
          </td>
          <td></td>
          <td>✓</td>
          <td>✓</td>
        </tr>

        <tr>
          <td>13</td>
          <td>
            Can the calendar operate automatically every day?
          </td>
          <td>
            Yes. The ESP32 maintains the date and automatically activates
            the Day motor at midnight, while the Month and Year motors
            operate only when their values need to change.
          </td>
          <td>✓</td>
          <td>✓</td>
          <td></td>
        </tr>

        <tr>
          <td>14</td>
          <td>
            What happens if the power is switched off?
          </td>
          <td>
            A battery-backed or stored-date system can retain the calendar
            state, allowing the ESP32 to restore the correct date when
            power returns.
          </td>
          <td>✓</td>
          <td></td>
          <td>✓</td>
        </tr>

        <tr>
          <td>15</td>
          <td>
            Can I manually adjust the calendar if the date becomes incorrect?
          </td>
          <td>
            Yes. Manual adjustment can be provided through an ESP32
            interface such as buttons, Bluetooth/Wi-Fi control or a
            setup mode, while normal operation remains automatic.
          </td>
          <td>✓</td>
          <td>✓</td>
          <td></td>
        </tr>

      </tbody>

    </table>

  </div>


  <h2>Problem Definition</h2>

  <div class="problem-definition">

    <p>
      Traditional flip calendars require the user to manually rotate a
      knob or mechanism every day to update the date. This can be
      inconvenient and requires continuous user interaction, while also
      making it difficult to automatically handle different month
      lengths, February, leap years and year changes.
    </p>

    <p>
      The proposed project aims to design and develop an
      <span class="highlight">automated motorized flip calendar</span>
      that displays <span class="highlight">Month, Day and Year</span>
      using separate rotating card drums. Each drum will be driven by
      a dedicated geared DC motor through a gear mechanism and controlled
      by an <span class="highlight">ESP32</span>, which will automatically
      determine and update the correct date.
    </p>

    <p>
      The system should provide accurate positioning, smooth card
      flipping, reliable operation and minimal manual intervention while
      maintaining a compact and visually simple mechanical design.
    </p>

  </div>

</body>
</html>