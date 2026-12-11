

<div<img width="4064" height="3048" alt="1000005069" src="https://github.com/user-attachments/assets/02a452f0-cf32-41b7-af06-6a17fa2e89d7" />
<img width="4064" height="3048" alt="1000005070" src="https://github.com/user-attachments/assets/8844e169-267d-4270-96aa-c870c3d35b13" />
<img width="4064" height="3048" alt="1000005071" src="https://github.com/user-attachments/assets/f861c078-9de1-43e0-b9e7-0835cacdf386" />
<img width="4064" height="3048" alt="1000005066" src="https://github.com/user-attachments/assets/8315ef58-b663-448d-817d-0a1fca606c54" />
 align="center">
  <h1>PROJECT C10-VIPER — DRIFT TELEMETRY CORE</h1>
  <h3><i>"Drifting Beyond Cardboard."</i></h3>
  <p>An ESP32-powered, custom-built cardboard RC drift truck featuring high-speed telemetry logging, hybrid halo lighting, and dual-tier Viper/Hellcat aesthetics.</p>
</div>

---
About The Project

PROJECT C10-VIPER isn't just another RC drift car. It is an experiment in combining custom mechanical fabrication (using recycled Amazon boxes), embedded programming, high-speed data logging, and cyberpunk aesthetics into one unified platform.

The system uses an ESP32-S3 to handle onboard telemetry and data logging. Instead of buying a $60 clear polycarbonate body, I hand-cut a 1967-1972 Chevy C10 "Action Line" body out of corrugated cardboard. The truck hosts an external SPI microSD module to log high-speed driving data, while custom rectangular LED halos provide both white (headlights) and red (drift mode) illumination.

---

Build Gallery

Cardboard C10 Front (Red Halo) Cardboard C10 Front (White Halo) Cardboard C10 Side View
(Insert Image URL) (Insert Image URL) (Insert Image URL)

Raw Cardboard Rear (Red Halos) Hellcat Logo Concept Viper Logo Concept
(Insert Image URL) (Insert Image URL) (Insert Image URL)

---

 Current Features

Control & Steering

· PS4/PS3 Wireless Gamepad control via Bluetooth (optional).
· Analog Steering Mode: Analog stick steering with adjustable servo responsiveness and sensitivity.
· Tilt Steering Mode: Uses the controller's accelerometer to steer, ignoring analog steering inputs at this point.
· Web/Mobile Control: Alternative driving interface via the ESP32 Web Dashboard.
· Servo Smoothing: Prevents jerky steering movements, perfect for holding smooth drift lines.

 Performance & Driving Dynamics

· Tiered Performance: Toggle between "Viper" Mode (street precision, limited power) and "Hellcat" Mode (full track aggression).
· Drift Dynamics: Instant power surges for initiating drifts, combined with a gyro-assisted counter-steer logic.
· Hybrid Halo Lights: Custom rectangular LED cutouts featuring switchable white (headlights) and red (drift mode) illumination.

Telemetry & Data Logging

· Onboard ESP32-S3: Acts as the dedicated telemetry brain.
· High-Speed SD Logging: Captures real-time speed and steering data without stuttering the control loop.
· SdFat Architecture: Uses Bill Greiman's SdFat library for reliable, rapid, small-block writes on the SD card.
· Live Web HUD: (If implemented) Hosts a custom, mobile-friendly web dashboard for live battery-voltage monitoring.

 Safety & Failsafes

· SD Initialization Failsafe: If the SD card fails to mount at boot, the system halts telemetry logging to prevent corrupted files.
· Adaptive Low Voltage Cutoff (LVC): Protects the LiPo battery from over-discharging with soft and hard power cuts.
· Hardware Power Stabilization: Bulk capacitors protect the system against SD card power spikes, preventing ESP32 brownouts.

---

System Deep Dive

 The Steering Pipeline

The steering system is built for holding drift angles. It applies an exponential curve (Expo) to the analog stick input to soften the center feel, combined with a Gyro Yaw Assist that automatically counter-steers when the rear tires lose traction.

 The Telemetry Pipeline

Logging data from a drifting car is hard on SD cards. They draw huge current spikes (>250mA) during internal erase cycles. The C10-VIPER utilizes a 100µF electrolytic capacitor and a 10µF ceramic capacitor soldered directly across the SD module's VCC and GND pins. This prevents the 3.3V rail from sagging, which would otherwise trigger an ESP32 brownout reset (usually around 2.8V) and result in silent data loss.

Pinout & Wiring:
This build strictly utilizes the default hardware SPI pins on the ESP32-S3 for maximum stability:

· MOSI: GPIO 11
· SCK: GPIO 12
· MISO: GPIO 13
· CS: GPIO 10
· Failsafe Note: GPIO 26–37 are strictly avoided. These are internally connected to the SPI flash/PSRAM on most ESP32 modules. Repurposing them will crash the board instantly.

 Failsafe Logic

Safety is built into the core loop and the physical build. If the controller disconnects for more than 1.5 seconds, the car comes to a complete halt, completely canceling any loop or logic that may activate when the gamepad is disconnected. The SD module is also wrapped in heat-shrink tubing, with a tiny drop of hot glue securing the microSD card so it doesn't fly out mid-drift.

---

Project Goal

The goal of the C10-VIPER is to push the boundaries of what a DIY hobbyist platform can do. By combining the raw, grassroots aesthetic of cardboard fabrication with ESP32 embedded signal processing, I aim to create a drift machine that is more fun, smarter, and uniquely personalized than any off-the-shelf body shell.

For more info, drop comments, open an Issue! or visit my YouTube channel (https://youtube.com/@uk.ueditz?si=vtVVQCiEPUfWfGXV)

 Support the C10-VIPER Build

If you'd like to support this project, you can send empty Amazon boxes, hot glue sticks, or 100µF capacitors to my garage.

( support me by sending usdt crypto coins to this tron network address TDD4eFM4tTyYeuL4TDLT4PW379f2hFdfM7)

---

<div align="center">
  <b>Built from scratch and inspired by a builder who refuses to pay $150 for an rc drift truck.</b>
</div>
