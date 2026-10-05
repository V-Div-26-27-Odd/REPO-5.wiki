<div style="font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif; background-color: #fcfbfa; padding: 25px; border: 1px solid #e1e4e8; border-radius: 8px; max-width: 950px; margin: 0 auto;">

  <!-- Main Function Header -->
  <div style="text-align: center; margin-bottom: 25px;">
    <div style="background-color: #2b5278; color: #ffffff; padding: 12px 24px; border-radius: 8px; display: inline-block; font-weight: bold; font-size: 16px; box-shadow: 0 2px 4px rgba(0,0,0,0.1);">
      MAIN FUNCTION: Display and Maintain the Correct Date
    </div>
  </div>

  <!-- Connector Line Down -->
  <div style="width: 2px; height: 15px; background-color: #2b5278; margin: -25px auto 15px auto;"></div>

  <!-- Three Categories Container -->
  <div style="display: flex; justify-content: space-between; gap: 15px; align-items: flex-start;">

    <!-- Category 1: Input -->
    <div style="flex: 1; display: flex; flex-direction: column; gap: 10px;">
      <div style="background-color: #72aed0; color: #000000; padding: 12px; border-radius: 8px; text-align: center; font-weight: bold; font-size: 14px;">
        1. INPUT (Receive Data and User Commands)
      </div>
      <div style="background-color: #bbdef0; color: #000000; padding: 10px 12px; border-radius: 6px; font-size: 13px;">
        1. Receive time data (RTC / Wi-Fi)
      </div>
      <div style="background-color: #bbdef0; color: #000000; padding: 10px 12px; border-radius: 6px; font-size: 13px;">
        2. Receive user commands (buttons)
      </div>
      <div style="background-color: #bbdef0; color: #000000; padding: 10px 12px; border-radius: 6px; font-size: 13px;">
        3. Set date manually (user input)
      </div>
      <div style="background-color: #bbdef0; color: #000000; padding: 10px 12px; border-radius: 6px; font-size: 13px;">
        4. Receive power (5V USB)
      </div>
    </div>

    <!-- Category 2: Process -->
    <div style="flex: 1; display: flex; flex-direction: column; gap: 10px;">
      <div style="background-color: #48a268; color: #ffffff; padding: 12px; border-radius: 8px; text-align: center; font-weight: bold; font-size: 14px;">
        2. PROCESS (Calculate and Manage Date)
      </div>
      <div style="background-color: #8ed0a4; color: #000000; padding: 10px 12px; border-radius: 6px; font-size: 13px;">
        5. Calculate date (ESP32)
      </div>
      <div style="background-color: #8ed0a4; color: #000000; padding: 10px 12px; border-radius: 6px; font-size: 13px;">
        6. Calculate month (ESP32)
      </div>
      <div style="background-color: #8ed0a4; color: #000000; padding: 10px 12px; border-radius: 6px; font-size: 13px;">
        7. Calculate year (ESP32)
      </div>
      <div style="background-color: #8ed0a4; color: #000000; padding: 10px 12px; border-radius: 6px; font-size: 13px;">
        8. Detect leap year (algorithm)
      </div>
      <div style="background-color: #8ed0a4; color: #000000; padding: 10px 12px; border-radius: 6px; font-size: 13px;">
        9. Update calendar (software logic)
      </div>
    </div>

    <!-- Category 3: Mechanical Output -->
    <div style="flex: 1; display: flex; flex-direction: column; gap: 10px;">
      <div style="background-color: #f3b13f; color: #000000; padding: 12px; border-radius: 8px; text-align: center; font-weight: bold; font-size: 14px;">
        3. MECHANICAL OUTPUT (Move and Display)
      </div>
      <div style="background-color: #fcd88a; color: #000000; padding: 10px 12px; border-radius: 6px; font-size: 13px;">
        10. Move servo (SG90)
      </div>
      <div style="background-color: #fcd88a; color: #000000; padding: 10px 12px; border-radius: 6px; font-size: 13px;">
        11. Flip cards (mechanism)
      </div>
      <div style="background-color: #fcd88a; color: #000000; padding: 10px 12px; border-radius: 6px; font-size: 13px;">
        12. Align cards (guides/rails)
      </div>
      <div style="background-color: #fcd88a; color: #000000; padding: 10px 12px; border-radius: 6px; font-size: 13px;">
        13. Display date (flip panels)
      </div>
      <div style="background-color: #fcd88a; color: #000000; padding: 10px 12px; border-radius: 6px; font-size: 13px;">
        14. Display month (flip panels)
      </div>
      <div style="background-color: #fcd88a; color: #000000; padding: 10px 12px; border-radius: 6px; font-size: 13px;">
        15. Display year (flip panels)
      </div>
    </div>

  </div>
</div>