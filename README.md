# Smart Home Security

> Arduino + IoT security system built and programmed by me.

## What I Built

I designed and implemented a complete multi-sensor smart home security system using Arduino.
The project combines authentication, hazard detection, and automated response logic in one real-time embedded application.

## My Skills Demonstrated

- Embedded C++ programming for Arduino (`main.cpp`)
- Real-time sensor integration and signal handling
- State-machine based system design (`IDLE`, `UNLOCKED`, `LOCKED`)
- Access control logic with RFID UID validation
- Security workflow design (failed-attempt policy + timed lockout)
- Hardware/software integration (servo, LEDs, buzzer, analog + digital sensors)
- Event logging design using timestamped serial output

## Core Functions I Implemented

- **RFID Access Control**
  - Verifies scanned card against allowed UID
  - Grants access and unlocks door when valid
  - Rejects unauthorized cards with visual/audio alerts

- **Smart Door Automation**
  - Controls servo motor for lock/unlock states
  - Auto-locks door after authorized access window

- **Threat Detection**
  - Gas leak detection with immediate alarm response
  - Proximity/motion detection using ultrasonic sensor
  - Light-aware behavior using LDR for dark/bright conditions

- **Security Logic**
  - Tracks failed RFID attempts
  - Activates timed lockout after repeated failures
  - Restores normal mode automatically after lockout expires

## Tech Stack

- Arduino Uno
- Embedded C++ (`main.cpp`)
- Tinkercad (simulation)
- MFRC522 RFID module
- HC-SR04 ultrasonic sensor
- MQ-2 gas sensor
- Servo motor, buzzer, LEDs, LDR

## Project Files

- `main.cpp` - C++ formatted version for GitHub viewers
- External demo video link included below

## Why This Project Matters

This project showcases my ability to build practical IoT security systems from idea to implementation, including sensor fusion, automated decision logic, and physical access control on constrained hardware.

## Demo Video

<video src="[https://ik.imagekit.io/1pieobz6f/vid.mp4](https://res.cloudinary.com/du3jqy2pd/video/upload/q_auto/f_auto/v1779951898/real-hardware_aotrdf.mp4)" controls width="900">
  Your browser does not support the video tag.
</video>
