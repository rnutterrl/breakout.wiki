**Problem Description**

The goal of this project was to implement the class Atari Breakout game using Verilog for deployment on an FPGA board. Breakout is a tile matching arcade game where the player controls a paddle at the bottom of the scree to bounce a ball upward, breaking bricks arranged in rows at the top of the screen. The main challenge of this project was creating a fully functional video game system entirely in hardware logic, without the benefit of a processor, operating system, or software framework. All aspects of the video games had to be implemented using digital logic circuits described in Verilog. 

**Objectives **

* Create a fully functional Breakout game playable on FPGA hardware
* Implement VGA display output at standard resolution 
* Design modular, reusable Verilog components 
* Handle real-time collision detection between ball, paddle, bricks, and boundaries 
* Provide smooth, responsive paddle control via hardware inputs

**Background**

The implantation of this project required various technical challenges from displaying interface, real-time graphics rendering, game logic, and user interaction. Let's briefly describe what all these things entailed. Displaying interface requires VGA timing signals that conform to VGA monitor size at 60Hz standard, while also staying in time with display refresh and game logic updates. The display interface also controls any color display of video game components. Game logic required implementing game mechanics, including paddle movement, ball physics, and collision detection. It also kept up with the game state at the correct frame rate, while keeping up any events that are occurring. The user interaction implantation controls the knowledge of button inputs from the DE1-SoC board to real-time, while providing a response control of the paddle with minimal delay. 

Since we now have established a base problem and a simple design analysis, lets break down some of the key components. So what is VGA display technology? It is an analog video display standard that was created by International Business Machines (IBM) in 1987. The key characteristics of a VGA is analog signal transmission, 15-pin connector, and original resolution and color support. Analog signal transmission is when the VGA  uses continuous voltage levels to represent color intensity. The 15-pin connector is standard with each pin assigned to transmit RGB signals, synchronization data, or ground connections. Now the original resolution and color support is the initial VGA specifications that are controlled in a design based on the problem. The combination of these things allows the VGA to convert digital image data from the computer into varying electrical voltages due to the VGA's analog signal process. Each voltage level corresponds to a specific color intensity, allowing the monitor to recreate the image pixel by pixel. All this depends on precise timing signals to synchronize the display's refresh cycle with the graphic output. 
