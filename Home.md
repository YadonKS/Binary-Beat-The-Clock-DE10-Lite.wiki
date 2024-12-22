## Overview 

This project is an FPGA based program that is designed to work as a digital two player game called the Beat the Clock Binary using both combinational and sequential logic. The game has a time-limit and players take turns guessing randomly generated 5-bit binary numbers. Scores by players and timers are recorded in real-time. For example, XOR gates can be used as combinational logic in verifying the player inputs against the generated binary numbers, and binary adders and subtractors can be used for timer calculations (decrementing timers). Example: when a game starts, the game state transition must track that and communicate to the turn change, countdown timer, score display, and eventually what happens to all game data. A clock divider was added to produce 1 Hz clock signal for game timing.
The project contains several modules in Verilog, the primary code and features. The 5-bit binary values are generated using a random number generator, and edge detection logic is added to make sure that the button presses are reactive for reset and pause functions. The player timers are represented by two 5-bit counters and are decremented in real-time with a 1 Hz clock that is extracted by a clock divider. The game checks which timers are active, updates random numbers, and resets values as required, providing seamless gameplay. The game also employs multiple 7-segment displays to display the timers and generates random numbers after each correct guess.
The project showcases an interesting example of the cohesive interaction between logical circuits and digital design technique so as to realize an interactive application. This project displays not only technical proficiency with combinational and sequential logic but also the creative aspect of designing something that is fun to play and competitive.

## Machine and Gameplay Description 

When the game starts, both player’s countdown timers start at 30 seconds and the timer values are displayed on the first two and the last two seven-segment displays of the FPGA (see below for visual explanations). One of the player’s timers start immediately counting down and they will have to input the binary value displayed on the middle two hexes using their switches (first 5 switches from the left on the FPGA board are for player 1’s inputs and the remaining 5 are for player 2’s inputs). When the starting player guesses the switch combination (binary combination) correctly, their timer pauses and the other player’s timer starts counting down. This process  is repeated until one of the players’ timer reaches zero, which results in the other player winning.

![Screenshot 2024-12-04 181213](https://github.com/user-attachments/assets/8852136e-7e64-4655-a099-3a257e12c60f)

The winner of the game is indicated on the last seven-segment display using the player number:
Player 1 wins or Player 2 wins  

![Screenshot 2024-12-04 182046](https://github.com/user-attachments/assets/bc9e536e-c1e7-42c8-a0b5-cdd700012305)



