IOT VEHICLE TRACKING & THEFT PREVENTION SYSTEM
Student-friendly browser demo

HOW TO RUN (WINDOWS)
1. Extract the ZIP file to a folder (for example, Desktop\iot_vehicle_tracker).
2. Open the extracted folder.
3. Double-click index.html.
4. It opens in Chrome, Edge or Firefox. No installation or server is required.
5. Click START under Movement simulation to see sample GPS readings, speed, route movement and geofence alerts.
6. Use the virtual LOCK/UNLOCK button and geofence switch to demonstrate the dashboard.

PROJECT CONTENTS
- index.html: dashboard layout
- style.css: dashboard styling
- app.js: simulated GPS, speed, geofence, alerts and virtual lock state

IMPORTANT LIMITATIONS
This is a working software demonstration using simulated GPS data. It does not connect to an ESP32, NEO-6M, GSM module or a real vehicle. The lock/unlock button only changes the dashboard's virtual status; it does not operate a relay, engine or ignition. Do not connect this student demo to a real vehicle ignition system.

HARDWARE EXTENSION
Your source document describes ESP32 + NEO-6M GPS and optional GSM. This first version lets you demonstrate the software/dashboard part safely. Real GPS integration can be added as a read-only telemetry feature after confirming the exact modules and wiring.
