# Goal:
Research available microcontroller options and potential games for the handheld gaming console project.

## Microcontroller Options
### ESP32

Pros: Built-in Wi-Fi and Bluetooth, suitable for IoT integration, relatively cost-effective.
Cons: Limited SRAM (512KB), may require careful optimization for graphics-heavy games.
### STM32

Pros: More robust for higher performance, can handle more demanding tasks.
Cons: More expensive and complex to set up compared to the ESP32, less community support for IoT projects.
### Raspberry Pi Zero W

Pros: Higher processing power, can run more advanced games.
Cons: Higher power consumption, potential overheating, adds complexity with Linux environment.
## Game Options
### Tetris

Description: A simple yet classic retro-style game that involves moving and rotating falling blocks to fit them into rows.
Suitability: Low processing power required, good fit for ESP32.
### Snake

Description: Players control a growing snake that must avoid obstacles and its own tail while eating items.
Suitability: Simple to implement, can work efficiently with the ESP32’s resources.
Pong

Description: A basic two-player table tennis simulation, ideal for low-power systems.
Suitability: Simple mechanics, low resource requirements.
# Summary
After comparing various microcontroller options, I’ve concluded that the ESP32 is the most feasible due to its balance between cost, features, and community support. As for games, Tetris and Snake are the most suitable initial games due to their low processing power requirements and simple graphics.

# Next Steps
I will move forward with the ESP32 and start focusing on developing game logic for Tetris, followed by Snake.

