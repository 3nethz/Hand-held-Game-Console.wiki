# Goal
## Develop the Tetris game for the handheld gaming console project.

### C++ Tetris with SDL
Development: I initially developed a Tetris game in C++ using the SDL (Simple DirectMedia Layer) library. This allowed me to easily handle graphics and input for the game on desktop platforms.
Challenges: While SDL provided a good environment for game development on a computer, it turned out to be too resource-intensive for the low-power ESP32 module, which lacks the necessary graphical processing power for SDL.
### C Tetris with ncurses
Refinement: To adapt the Tetris game for a low-power microcontroller like the ESP32, I rebuilt the game using C and the ncurses library. This version is text-based, significantly reducing memory and processing requirements, making it more suitable for microcontroller environments.
Advantages:
Low resource usage: The text-based approach minimizes the need for graphical rendering, which is critical for a device with limited SRAM like the ESP32.
Portability: This version can be easily adapted for the ESP32, bringing me closer to the goal of running Tetris on a handheld device.
### Screenshots
![image](https://github.com/user-attachments/assets/71f1caf7-cd5b-4fe3-8ece-5f4a27653f0d)
![image](https://github.com/user-attachments/assets/afa073ec-d8c3-457e-ac90-4f7a4d32b830)

C++ (SDL): High-quality graphical version (screenshot will be provided).
C (ncurses): Simple text-based version, suitable for low-power modules (screenshot will be provided).
# Next Steps
I will continue refining the ncurses version of Tetris to ensure it is fully optimized for the ESP32 and begin testing it on actual hardware.

