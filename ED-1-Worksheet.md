<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>ED1 - Problem Definition</title>

<style>

* {
    box-sizing: border-box;
}

body {
    margin: 0;
    padding: 25px;
    font-family: Arial, Helvetica, sans-serif;
    background: #ffffff;
    color: #111111;
}

.container {
    max-width: 1600px;
    margin: auto;
}

/* Yellow strip similar to the spreadsheet */
.top-strip {
    height: 30px;
    background-color: #fff200;
    margin-bottom: 18px;
}

/* Table */
.table-wrapper {
    width: 100%;
    overflow-x: auto;
}

table {
    width: 100%;
    border-collapse: collapse;
    table-layout: fixed;
}

th,
td {
    border: 1px solid #777777;
    padding: 9px 10px;
    font-size: 14px;
    vertical-align: middle;
}

th {
    background-color: #8faadc;
    color: #000000;
    text-align: center;
    font-weight: bold;
}

/* Column widths */

.number {
    width: 45px;
    text-align: center;
}

.question {
    width: 27%;
}

.answer {
    width: 39%;
}

.objective {
    width: 8%;
    background-color: #d9ead3;
    text-align: center;
}

.function {
    width: 8%;
    background-color: #fff2cc;
    text-align: center;
}

.constraint {
    width: 8%;
    background-color: #f4cccc;
    text-align: center;
}

/* Alternate row color */
tbody tr:nth-child(even) td:not(.objective):not(.function):not(.constraint) {
    background-color: #eeeeee;
}

/* Check mark */
.check {
    font-size: 22px;
    font-weight: bold;
}

/* Legend */

.legend {
    margin-top: 15px;
    display: flex;
    gap: 12px;
    flex-wrap: wrap;
}

.legend span {
    padding: 6px 12px;
    border: 1px solid #999999;
    font-size: 13px;
}

.legend-objective {
    background-color: #d9ead3;
}

.legend-function {
    background-color: #fff2cc;
}

.legend-constraint {
    background-color: #f4cccc;
}

/* Problem Definition */

.problem-title {
    text-align: center;
    margin-top: 45px;
    margin-bottom: 15px;
    font-size: 25px;
    font-weight: bold;
}

.problem-box {
    border: 1px solid #888888;
    background-color: #fafafa;
    padding: 20px 25px;
    font-size: 15px;
    line-height: 1.7;
    text-align: justify;
}

.problem-box p {
    margin-top: 0;
    margin-bottom: 15px;
}

.problem-box p:last-child {
    margin-bottom: 0;
}

.highlight {
    font-weight: bold;
    color: #1f4e78;
}

/* Mobile */
@media screen and (max-width: 900px) {

    body {
        padding: 10px;
    }

    table {
        min-width: 1100px;
    }

}

</style>

</head>


<body>

<div class="container">

    <!-- Yellow Header -->
    <div class="top-strip"></div>


    <!-- Questions / Answers Table -->

    <div class="table-wrapper">

        <table>

            <thead>

                <tr>

                    <th class="number">
                        No.
                    </th>

                    <th class="question">
                        Question
                    </th>

                    <th class="answer">
                        Answer
                    </th>

                    <th class="objective">
                        Objective
                    </th>

                    <th class="function">
                        Function
                    </th>

                    <th class="constraint">
                        Constraint
                    </th>

                </tr>

            </thead>


            <tbody>


                <!-- Question 1 -->

                <tr>

                    <td class="number">
                        1
                    </td>

                    <td>
                        How can I change the date without manually rotating the calendar?
                    </td>

                    <td>
                        The ESP32 automatically controls the motors to rotate the
                        Month, Day and Year drums through their gear mechanisms.
                    </td>

                    <td class="objective">
                        <span class="check">✓</span>
                    </td>

                    <td class="function"></td>

                    <td class="constraint"></td>

                </tr>


                <!-- Question 2 -->

                <tr>

                    <td class="number">
                        2
                    </td>

                    <td>
                        Will I still be able to see the month, day and year separately?
                    </td>

                    <td>
                        Yes. The design has three independent flip sections:
                        Month, Day and Year, each with its own drum.
                    </td>

                    <td class="objective"></td>

                    <td class="function">
                        <span class="check">✓</span>
                    </td>

                    <td class="constraint"></td>

                </tr>


                <!-- Question 3 -->

                <tr>

                    <td class="number">
                        3
                    </td>

                    <td>
                        How will the Month section change?
                    </td>

                    <td>
                        A dedicated N20 geared motor drives the Month drum
                        through a gear reduction mechanism, allowing it to
                        advance one month at a time.
                    </td>

                    <td class="objective"></td>

                    <td class="function">
                        <span class="check">✓</span>
                    </td>

                    <td class="constraint"></td>

                </tr>


                <!-- Question 4 -->

                <tr>

                    <td class="number">
                        4
                    </td>

                    <td>
                        How will the Day section change?
                    </td>

                    <td>
                        A second N20 geared motor independently rotates the
                        Day drum, advancing it by one day when required.
                    </td>

                    <td class="objective"></td>

                    <td class="function">
                        <span class="check">✓</span>
                    </td>

                    <td class="constraint"></td>

                </tr>


                <!-- Question 5 -->

                <tr>

                    <td class="number">
                        5
                    </td>

                    <td>
                        How will the Year section change?
                    </td>

                    <td>
                        A third N20 geared motor drives the Year drum,
                        allowing the year to change independently once every
                        12 months.
                    </td>

                    <td class="objective"></td>

                    <td class="function">
                        <span class="check">✓</span>
                    </td>

                    <td class="constraint"></td>

                </tr>


                <!-- Question 6 -->

                <tr>

                    <td class="number">
                        6
                    </td>

                    <td>
                        Why are three motors needed instead of one motor?
                    </td>

                    <td>
                        Separate motors allow the Month, Day and Year
                        mechanisms to operate independently, simplifying
                        control and reducing complicated mechanical linkages.
                    </td>

                    <td class="objective">
                        <span class="check">✓</span>
                    </td>

                    <td class="function"></td>

                    <td class="constraint"></td>

                </tr>


                <!-- Question 7 -->

                <tr>

                    <td class="number">
                        7
                    </td>

                    <td>
                        How does the ESP32 know when to rotate the drums?
                    </td>

                    <td>
                        The ESP32 uses programmed calendar logic and sends
                        control signals to the motor drivers to rotate the
                        required motor by the required amount.
                    </td>

                    <td class="objective"></td>

                    <td class="function">
                        <span class="check">✓</span>
                    </td>

                    <td class="constraint"></td>

                </tr>


                <!-- Question 8 -->

                <tr>

                    <td class="number">
                        8
                    </td>

                    <td>
                        How will the motor know that the drum has reached
                        the correct position?
                    </td>

                    <td>
                        An encoder or position sensor provides feedback to
                        the ESP32, allowing the controller to monitor movement
                        and stop the drum at the correct position.
                    </td>

                    <td class="objective"></td>

                    <td class="function">
                        <span class="check">✓</span>
                    </td>

                    <td class="constraint">
                        <span class="check">✓</span>
                    </td>

                </tr>


                <!-- Question 9 -->

                <tr>

                    <td class="number">
                        9
                    </td>

                    <td>
                        What happens when the month has fewer than 31 days?
                    </td>

                    <td>
                        The ESP32 calendar logic determines the correct number
                        of days in the current month and commands the Day motor
                        accordingly.
                    </td>

                    <td class="objective">
                        <span class="check">✓</span>
                    </td>

                    <td class="function">
                        <span class="check">✓</span>
                    </td>

                    <td class="constraint"></td>

                </tr>


                <!-- Question 10 -->

                <tr>

                    <td class="number">
                        10
                    </td>

                    <td>
                        What happens during February and leap years?
                    </td>

                    <td>
                        The ESP32 calculates whether the current year is a
                        leap year and automatically handles 28 or 29 days
                        for February.
                    </td>

                    <td class="objective">
                        <span class="check">✓</span>
                    </td>

                    <td class="function">
                        <span class="check">✓</span>
                    </td>

                    <td class="constraint"></td>

                </tr>


                <!-- Question 11 -->

                <tr>

                    <td class="number">
                        11
                    </td>

                    <td>
                        Will the cards flip smoothly or suddenly?
                    </td>

                    <td>
                        Motor speed is controlled by the ESP32, while gear
                        reduction provides higher torque and slower rotation
                        for smooth and controlled card flipping.
                    </td>

                    <td class="objective">
                        <span class="check">✓</span>
                    </td>

                    <td class="function">
                        <span class="check">✓</span>
                    </td>

                    <td class="constraint"></td>

                </tr>


                <!-- Question 12 -->

                <tr>

                    <td class="number">
                        12
                    </td>

                    <td>
                        What prevents the cards from getting stuck while flipping?
                    </td>

                    <td>
                        The drum uses aligned shafts, bearings and controlled
                        motor speed so the cards remain aligned and follow
                        a consistent flipping path.
                    </td>

                    <td class="objective"></td>

                    <td class="function">
                        <span class="check">✓</span>
                    </td>

                    <td class="constraint">
                        <span class="check">✓</span>
                    </td>

                </tr>


                <!-- Question 13 -->

                <tr>

                    <td class="number">
                        13
                    </td>

                    <td>
                        Can the calendar operate automatically every day?
                    </td>

                    <td>
                        Yes. The ESP32 maintains the date and activates the
                        Day motor at the required time, while the Month and
                        Year motors operate only when their values need to change.
                    </td>

                    <td class="objective">
                        <span class="check">✓</span>
                    </td>

                    <td class="function">
                        <span class="check">✓</span>
                    </td>

                    <td class="constraint"></td>

                </tr>


                <!-- Question 14 -->

                <tr>

                    <td class="number">
                        14
                    </td>

                    <td>
                        What happens if the power is switched off?
                    </td>

                    <td>
                        The system can store the current date or use a
                        battery-backed real-time clock so the correct date
                        can be restored when power returns.
                    </td>

                    <td class="objective">
                        <span class="check">✓</span>
                    </td>

                    <td class="function"></td>

                    <td class="constraint">
                        <span class="check">✓</span>
                    </td>

                </tr>


                <!-- Question 15 -->

                <tr>

                    <td class="number">
                        15
                    </td>

                    <td>
                        Can I manually adjust the calendar if the date becomes incorrect?
                    </td>

                    <td>
                        Yes. A setup mode can be provided through buttons,
                        Bluetooth or Wi-Fi control while normal operation
                        remains automatic.
                    </td>

                    <td class="objective">
                        <span class="check">✓</span>
                    </td>

                    <td class="function">
                        <span class="check">✓</span>
                    </td>

                    <td class="constraint"></td>

                </tr>


            </tbody>

        </table>

    </div>


    <!-- Legend -->

    <div class="legend">

        <span class="legend-objective">
            ✓ Objective
        </span>

        <span class="legend-function">
            ✓ Function
        </span>

        <span class="legend-constraint">
            ✓ Constraint
        </span>

    </div>


    <!-- Problem Definition -->

    <h2 class="problem-title">
        Problem Definition
    </h2>


    <div class="problem-box">

        <p>
            Traditional flip calendars require the user to manually rotate
            a knob or mechanism every day to update the date. This can be
            inconvenient and requires continuous user interaction, while
            also making it difficult to automatically handle different
            month lengths, February, leap years and year changes.
        </p>


        <p>
            The proposed project aims to design and develop an
            <span class="highlight">
                automated motorized flip calendar
            </span>
            that displays
            <span class="highlight">
                Month, Day and Year
            </span>
            using separate rotating card drums. Each drum will be driven
            by a dedicated geared DC motor through a gear mechanism and
            controlled by an
            <span class="highlight">
                ESP32
            </span>,
            which will automatically determine and update the correct date.
        </p>


        <p>
            The system should provide accurate positioning, smooth card
            flipping, reliable operation and minimal manual intervention
            while maintaining a compact and visually simple mechanical design.
        </p>

    </div>

</div>

</body>
</html>