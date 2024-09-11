# Welcome to the Handheld Gaming Console Project Wiki
This project involves building a portable retro-style gaming console powered by an ESP32 microcontroller. The console features a 2.4" TFT display, multiple buttons for game input, and IoT capabilities for online scoreboards and cloud updates.

The project is in progress, and this wiki will provide an overview of the design, development process, and technical details.

## 1. Project Overview
### Summary
Goal: Build a handheld, battery-powered retro gaming console with IoT functionality.
Microcontroller: ESP32.
Display: 2.4" TFT LCD.
Games: The first game is a Tetris clone, and more games will be added.
Key Features: Wi-Fi connectivity for remote score tracking and updates.
## 2. Hardware Components
1. Core Electronics
ESP32 Microcontroller: Handles game logic and communication.
2.4" TFT Display: For game visuals and user interaction.
Buttons: Tactile buttons for user input (up, down, left, right, select).
Li-ion Battery: Portable power supply.
TP4056 Charging Module: For charging the battery via USB.
2. Optional Add-Ons
Mini Speaker: For sound effects.
Audio Amplifier: To drive the speaker.
Joystick Module: For analog input (optional).
## 3. Software Development
1. Game Logic
Tetris in C++: The first game developed for the console.
Game Library: Custom game library for drawing shapes and handling input.
2. Libraries Used
TFT_eSPI: For managing the 2.4" TFT display.
Adafruit GFX: Lightweight graphics library for basic 2D shapes.
3. Future Software Enhancements
Additional Games: After Tetris, more retro-style games will be added.
Online Leaderboards: Using ESP32’s Wi-Fi to sync game scores with a remote server.