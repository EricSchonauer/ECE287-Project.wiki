# Color Rush Report
Color Rush is an infinite runner coded in Verilog and run on the Altera DE2-115 FPGA. It was created by Eric Schonauer and Jacob Huff for the ECE 287 final project at Miami University.

[Link to our YouTube Video](https://youtu.be/CCelCE-7G54)

## Background
### Infinite Runner Games
An infinite runner game can be classified as any game where the player avoids obstacles and works towards staying alive. Today, popular infinite runner games such as Flappy Bird and Temple Run allow the user to play as a bird or adventurer. In Flappy Bird, users fly through a series of pipes while tapping the screen to make the bird fly upwards or downwards in order to fly through the pipe openings. In Temple Run, users jump over obstacles, slide under obstacles, and move left and right in order to escape from the temple while collecting coins. In both of them the player’s main objective is to avoid the obstacles for as long as they can.

### Our Infinite Runner Game
To achieve a successful and unique infinite runner game, we decided to implement a grid system as our screen background. We hoped that by doing so users could see the exact location of both the obstacles and the player. This would, in theory, help the player succeed at dodging the obstacles.

With the grid system in place, our game looked geometric and similar to graph paper. To stick with this theme, block shapes, like those found in Tetris, seemed fitting for our obstacles. We chose a 2 by 2 square, an S shape, a Z shape, a horizontal rectangle, and a few others as our obstacles. These shapes can be seen below in our pictures and video. To contrast the black background, we provided a rainbow of colors for the obstacles. 

Additionally, a score counter displayed on the seven segment displays of the FPGA show the score of the user. As the user continues to move the player around and avoid obstacles, the score constantly increases. When the game ends and the player collides with an obstacle, the final score of the user is displayed on the seven segment displays.


![](https://i.imgur.com/HabqzOY.jpg)


## How to Play the Game
To start the game flip the start switch (SW0). As soon as the switch is flipped, the game will start and you can start moving and dodging obstacles using the four buttons. The obstacles will move from the right side of the screen to the left and will slowly speed up the longer you successfully dodge them. Once you strike an obstacle the word “LOSER” will display on the screen. To play again you simply flip the start switch down and back up.

## Design Description
### Overall Design
The design of our infinite runner is written in Verilog and can be run using Quartus and programming it to an FPGA. While our Verilog file contains over 1000 lines of code, we systematically broke down each part of the game into modules. Each module implements a specific task and is instantiated in the top level module. Below, each subsection corresponds to a different task within the code and explains how each is carried out.

### Setting Up the VGA Output
The first step in creating our infinite runner was to learn how to use the VGA output on our DE2-115 FPGA. After some research, we decided to download a Simon game from Github and utilize it to learn how to control the VGA port. We began dissecting the Verilog for the Simon game and uploading it to our board to determine how the VGA vertical sync, horizontal sync, front porch, and back porch work. Eventually, after some testing and learning, we were able to remove the Simon game and draw a small red box through the VGA port. While we did use some of the code from the game to display the box, we did increase our understanding of how to set up the syncs and porches. 

### Drawing using the VGA
To draw using the VGA, we created a draw module. We sent the coordinates of objects  into the module and created if statements to indicate where we wanted something drawn on the screen. Then through assigning R, G, and B values to indicate the red, green, and blue, we were able to draw our player, grid system, and obstacles in their corresponding pixel location.

### Player Movement
Player movement for our game was controlled through the four debounced buttons on the FPGA. Any given button press would correctly update the x or y coordinates of the player on the screen which would then be sent to our VGA draw module. From there the screen would be updated so the movement would look instantaneous to the player. To keep the player’s object from flying across the screen at the rate of the 50 MHz clock as it updates the position relative to that clock, we created a 20 Hz pulse to sync the player movement to. That means that the max rate of player movement is 20 blocks per second. 

### Obstacle Logic & Collisions
In the obstacle module, we defined each obstacle by the four blocks that compose it. For example, the yellow square obstacle consists of four individual grid squares. We labeled these individual blocks as s0, s1, s2, and s3 and defined the off screen positions for each block and for each obstacle shape. By choosing the top row as each obstacles’ off screen starting point, determining the actual location of each obstacle from a random number generation became a simple multiplication statement. 

To move the obstacles across the screen, we chose to send a pulse to our obstacle module. This pulse, called clockPulse, is defined in our top level module, and it continuously turns on and off as the countPulse increases. When the countPulse reaches a threshold called pulseMax, it resets back to zero and causes the clockPulse to switch to the opposite state. We decided to design the game with the obstacles increasing in speed, so to implement this, we took the pulseMax and subtract 4500 from it every time the countPulse resets to zero. In a more general explanation, the x coordinate of each obstacle decreases by 32 pixels or one grid block every cycle of the clockPulse, and the clockPulse begins to switch between low and high quicker and quicker as the game progresses. This makes the obstacles move faster and faster.

For collisions, we wrote a separate collide module to determine when the player collides with an obstacle. We sent the pixel location of s0, s1, s2, and s3 for each obstacle and the pixel location of the player into the collide module. Then through the use of multiple if statements, the location of the player and the locations of the obstacles are checked to if they correspond to the same pixel. If this happens, a lose signal is outputted from this module. In our top level module, a small always block with an if statement determines when to send the lose signal to the display module to draw the loser screen. This is used to keep the lose signal on past when the collision occurs.

![](https://i.imgur.com/5x1JFG7.png)

### Obstacle Generation
From the beginning we wanted our obstacles to be random and each game to be different from the last. To achieve this we built a linear feedback shift register (LFSR) to generate pseudorandom numbers. These pseudorandom numbers are then used to decide where each obstacle will be located vertically as it comes across the screen as well as what kind of shape the obstacle will be. To generate the obstacles that the player is meant to dodge we created a module that takes the random numbers for the location and the shape and creates the necessary object on the screen. The module is also responsible for keeping track of the obstacles’ coordinates. 

To do these things we built the obstacle module as a finite state machine so that it can change states according to what each obstacle needs to do. These are things such as when the object has passed the left edge of the screen and needs to be reset, or when the new random number should be grabbed. To ensure that all the obstacles are not aligned at any point (making it impossible to not lose) we added a delay to each instantiation of the obstacle module. So at the start of a given game there is a delay between each obstacle before the next one will come across the screen, helping to keep the objects spread out. Each independent obstacle you see on screen is just one instantiation of this obstacle module.


![](https://i.imgur.com/vdLtGDM.png)

1. Position/Shape are set and the first time through the finite state machine
2. Position/Shape are set but not the first time through the finite state machine
3. If 1 or 2 is not true
4. Delay time for the object is reached
5. Delay time has not been reached
6. Object has moved off the screen
7. Object is still moving across the screen




### The Linear Feedback Shift Register (LFSR)
For the LFSR in our game we built a module that could be instantiated as many times as needed for each object. In the end we decided on using one LFSR per each object with the pseudorandom number to generate the shape and the number to generate the position of the obstacle coming from the same LFSR. The shift register shifted to generate a new number not on the 50 MHz clock but on a pulse from the corresponding obstacle module so that it gave a new random number only when needed. This way every random number is used and no numbers are skipped to increase randomness and not allow for the same few random numbers of an LFSR to be used over and over again.

To make sure that our random numbers didn’t tend towards a pattern or not appear random enough we had to make sure we used good “taps” for the shift register. To get taps that would work well for our shift register we referenced an online source that had specific taps for every size register.

So that every game could be different it was necessary to seed the LFSR’s with different starting states for each game. This was achieved by having a counter start upon the game start that cycles through at the rate of the 50 MHz clock. When the player makes his/her first move the value of the counter is collected and transmuted differently for every LFSR instantiation so that each register has a different seed. Using this technique, it would be nearly impossible to recreate any given game.



![](https://i.imgur.com/Eiw8qOM.png)



### Scoring
In Color Rush the score increases as you play, eventually stopping as you lose. To keep track of score as well as how it should be displayed on the seven-segment displays we built a finite state machine. This FSM makes sure that the score only counts once the game has started running as well as making sure to stop it from increasing once the game ends. Since the displays are displaying decimal numbers and not binary numbers, it was necessary to create states to decide when a number should be carried to the next place over so that it counts up correctly. We wanted the score to increase faster as the game sped up so that the points earned reflected the increase in game difficulty, and so we synced the score counter to the same pulse that the obstacle movement was based on.

## Results
Overall the project stayed mostly according to the design plans we had made in our proposal. No visible part of the design worked any different that we had originally expected. The code for the VGA was hard to understand at first but once we did we really started to progress on the game, getting a little more achieved each time we met. What we expected to be the most difficult part was generating the obstacles and working on making the randomness seem truly random and smooth. We built each part independently and slowly worked out how to fit it all together and get it working. 

What we did not expect to be so difficult was the debugging process. Taking the time to find what seemed to be minute errors in the code (though they caused not so minute errors) took much more time than we had anticipated and caused us a lot of grief. Thankfully we did not have more than just a few bug fixes to make.

## Conclusion
For our game to run it takes many small pieces all working together and communicating with one another. Our code takes something to keep track of input to move the player as well as seed our LFSR. This LFSR is then used for each obstacle for pseudorandom generation of their starting location as well as which shape comes across the screen. Logic also had to be created for the movement of the objects across the screen and the acceleration of this, as well as logic to account for when the player collides with one of these objects. Lastly score was implemented in order to have something to keep track of how well the game was played.

This project taught us more than any project so far, how to design and engineer something from start to finish, going from just some ideas on a piece of paper to a full fledged final project. In total it took us about 75 hours to go from our first bits of code to a finished working game, which for us is more than we have ever had to do for one project. Even though the size and intricacy of the game is modest compared to what is possible on an FPGA, it did well to teach us how to design something that to us is very large in scale.

### Citations
We referenced gitHub user heatonbe's [Verilog code](https://github.com/heatonbe/simonSays_FPGA_DE2-115_Verilog/blob/master/vgaInstructable%20-%20MASTER%20-%202.11.15/simonSaysVGA.v) for his Simon game to implement and understand the VGA. You can see this on lines 80-92 and lines 154-189 in our verilog (.v) file.

For our taps on our LFSR we referenced Roy Ward and Tim Molteno's [Table of Linear Feedback Shift Registers](http://courses.cse.tamu.edu/walker/csce680/lfsr_table.pdf). You can see this on line 999 of our verilog (.v) file.


