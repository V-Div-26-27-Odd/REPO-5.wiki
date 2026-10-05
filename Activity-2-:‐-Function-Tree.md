<div style="font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif; max-width: 900px; margin: 0 auto;">

  <!-- Outer Header -->
  <div style="background-color: #b4cae7; border: 1px solid #7a9ec7; text-align: center; font-weight: bold; padding: 8px; border-radius: 4px; color: #1a237e; font-size: 15px;">
    Activity 2 - Function Tree
  </div>

  <!-- Main Container -->
  <div style="background-color: #fbf9f4; border: 1px solid #d3d3d3; padding: 20px; border-top: none; border-radius: 0 0 4px 4px;">

    <!-- Main Function Box -->
    <div style="text-align: center; margin-bottom: 20px;">
      <div style="background-color: #2a5272; color: #ffffff; padding: 10px 20px; border-radius: 6px; font-weight: bold; display: inline-block; font-size: 14px;">
        MAIN FUNCTION: Display and Maintain the Correct Date
      </div>
    </div>

    <!-- Tree Columns -->
    <table style="width: 100%; border-collapse: separate; border-spacing: 12px 0; border: none; background: transparent;">
      <tr style="background: transparent;">
        
        <!-- Column 1: Input -->
        <td style="vertical-align: top; width: 33%; padding: 0; border: none; background: transparent;">
          <div style="background-color: #7bb5d7; color: #000000; padding: 10px; border-radius: 6px; font-weight: bold; text-align: center; font-size: 13px; margin-bottom: 8px;">
            1. INPUT (Receive Data and User Commands)
          </div>
          <div style="background-color: #c7e1f0; color: #000000; padding: 8px; border-radius: 4px; font-size: 12px; margin-bottom: 6px;">
            1. Receive time data (RTC / Wi-Fi)
          </div>
          <div style="background-color: #c7e1f0; color: #000000; padding: 8px; border-radius: 4px; font-size: 12px; margin-bottom: 6px;">
            2. Receive user commands (buttons)
          </div>
          <div style="background-color: #c7e1f0; color: #000000; padding: 8px; border-radius: 4px; font-size: 12px; margin-bottom: 6px;">
            3. Set date manually (user input)
          </div>
          <div style="background-color: #c7e1f0; color: #000000; padding: 8px; border-radius: 4px; font-size: 12px;">
            4. Receive power (5V USB)
          </div>
        </td>

        <!-- Column 2: Process -->
        <td style="vertical-align: top; width: 33%; padding: 0; border: none; background: transparent;">
          <div style="background-color: #429f64; color: #ffffff; padding: 10px; border-radius: 6px; font-weight: bold; text-align: center; font-size: 13px; margin-bottom: 8px;">
            2. PROCESS (Calculate and Manage Date)
          </div>
          <div style="background-color: #9bd2ab; color: #000000; padding: 8px; border-radius: 4px; font-size: 12px; margin-bottom: 6px;">
            5. Calculate date (ESP32)
          </div>