**Problem Description**

The goal of this project was to implement the class Atari Breakout game using Verilog for deployment on an FPGA (Field-Programmable Gate Array) board. Breakout is a tile matching arcade game where the player controls a paddle at the bottom of the scree to bounce a ball upward, breaking bricks arranged in rows at the top of the screen. The objective is to destroy all bricks without letting the ball fall past the paddle.

The main challenge of this project was creating a fully functional video game system entirely in hardware logic, without the benefit of a processor, operating system, or software framework. All aspects of the video games had to be implemented using digital logic circuits described in Verilog. This hardware approach meant that all game mechanics, graphics rendering, and user input handling had to be implemented as synchronous digital circuits operating in parallel, rather than sequential software instructions.

**Objectives**

* Create a fully functional Breakout game playable on FPGA hardware with smooth gameplay and accurate physics
* Implement VGA display output at standard 640x480 resolution at 60Hz refresh rate
* Design modular, reusable Verilog components with clear separation of concerns between display control, game logic, and graphics rendering
* Handle real-time collision detection between ball, paddle, bricks, and boundaries 
* Provide smooth, responsive paddle control via hardware button inputs with minimal input latency

**Background**

The implementation of this project required addressing several interconnected technical challenges: VGA display interface, real-time graphics rendering, game physics and logic, and user interaction handling. 

VGA Display Technology:
VGA (Video Graphic Array) is an analog video display standard introduced by IBM in 1987 that remains widely supported on modern displays and FPGA development boards. Understanding VGA is essential to this project because the FPGA must generate precisely timed signals to produce a stable image. 

Game Logic Challenges:
Implementing Breakout in hardware requires solving several specific problems; collision detection, physics simulation, frame-rate managements and input synchronization. The collision detection system must check whether the ball intersects with the paddle, walls, or any of 40 individual blocks. In hardware, these checks happen combinatorically in parallel but must complete within a single clock cycle to maintain timing. Physics simulation keeps the ball with constant velocity, bounce off surfaces at appropriate angles, and respond to collisions. The system must track both position and velocity for the ball. Frame-rate management keeps the game logic update at a constant rate. This requires a frame tick generator to trigger updates at appropriate intervals. Input synchronization controls the synchronization between the button on the DE1-SoC board to the system clock for detection. 

The final challenge is integrating these components into a cohesive system where timing is maintained, signals are properly synchronized, and data flows correctly between modules. The top module must generate appropriate clock signals, instantiate and connect all submodules and synchronize external inputs to system clock. This modular approach allows each component to be developed and tested independently while ensuring they work together as a complete system.

