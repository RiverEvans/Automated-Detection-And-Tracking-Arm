# Automated Object Detection & Tracking Robotic Arm

An intelligent dual-Arduino system that autonomously detects, locates, and tracks objects using ultrasonic sensing and servo control.

## What It Does

This project combines two Arduino systems to create an automated object detection and retrieval system:

- **Scanner Module:** A servo-mounted HC-SR04 ultrasonic sensor continuously sweeps a 105° area (35-140°) at 2° increments, scanning for objects within 25cm
- **Robotic Arm Controller:** A 4-DOF arm with pressure-sensitive gripper receives target coordinates and automatically points at detected objects
- **Edge Detection Algorithm:** When an object is found, the system continues scanning to find both edges, then calculates the geometric center for accurate targeting
- **Serial Communication:** Real-time data transmission between modules using TX/RX pins
- **Manual Override:** Potentiometer control with automatic calibration offset for fine-tuning alignment

Perfect for learning sensor integration, serial communication, and real-time control systems.
