# Optically Triggered Smart Rover

**Arduino-Based Robotic Control and Optical Emergency Braking System**

**Project:** Electrical and Computer Engineering | Spring 2026

## Project Overview

The Optically Triggered Smart Rover is an Arduino-based robotic vehicle designed to combine manual navigation with an automatic optical safety override.

The system uses light-dependent resistors (LDRs) to detect changes in ambient light and trigger an emergency braking response. A C++ finite-state machine manages transitions between manual operation and automatic braking.

This project explores embedded systems, sensor integration, digital and analog interfacing, motor control, and hardware-software integration.

## System Components

| Component | Function |
|---|---|
| Arduino Uno | Main microcontroller and control logic |
| LDR Photoresistors | Optical sensing and emergency override detection |
| L293D H-Bridge | Motor direction and speed control |
| IR Sensors | Additional sensing functionality |
| DC Motors | Rover propulsion |
| Voltage Divider | Converts changes in light-dependent resistance into measurable analog voltage |

## Control System

The Arduino executes a C++ finite-state machine that manages the rover's operating behavior.

Under normal conditions, the rover operates in manual navigation mode. When the optical sensing circuit detects a specified light condition, the controller transitions into an emergency braking state.

PWM motor control is implemented through the L293D driver.

Sensor thresholds were calibrated to account for ambient lighting variations and reduce unwanted motor oscillations.

## Engineering Highlights

- Designed and assembled the motor-control and optical sensing circuits.
- Developed Arduino C++ logic for manual-to-emergency-braking state transitions.
- Integrated a photoresistor voltage divider for analog light detection.
- Implemented PWM motor control through an L293D H-bridge.
- Calibrated optical detection thresholds to improve braking behavior.

## Project Demonstration

**[Watch the Smart Rover Demonstration on YouTube]([https://youtu.be/YOUR_VIDEO_ID](https://youtu.be/G4l3rR3TdY0))**

The demonstration illustrates the rover's movement and optical-triggered control behavior.

## Tools and Technologies

Arduino Uno · C++ · L293D H-Bridge · LDR Photoresistors · IR Sensors · PWM Motor Control · Multimeters

## Future Improvements

Potential improvements include more robust sensor calibration, additional obstacle-detection functionality, and expanded autonomous navigation capabilities.

