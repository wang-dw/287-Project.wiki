# SNAKE

![](https://github.com/wang-dw/287-Project/blob/master/Media/SnakeHome.jpg)  

[Video Demo](https://youtu.be/WnGfrH2Zboc)

### Project Report  
**Objective:**  
	The objective of our project is to create a simple game of snake. The rules are pretty straight forward; however, we did make slight changes to the rules. Here’s the rules for our snake game:   
* The snake always resets in the middle of the screen.   
* The food is spawned randomly within the valid region.  
* If the snake eats the food, then a segment of snake’s body is added onto the snake.   
* The bodies follow wherever the head of the snake goes.   
* If the snake runs into itself or goes off of the valid boundary, then you lose.   
* If the snake eats food 16 times, then you win. 
   
**Materials needed:**  
There are few materials that are required in order to play this game of snake. The first tool needed is Quartus. Without Quartus, the code would not be able to run, so make sure to download it first. The second is an Altera DE2-115 board. The DE2-115 board has many features that allow users to implement a wide range of designed circuits, which we used to implement our snake game. A PS/2 Keyboard will be the third tool needed, which will be the movement controls for our game. Last but not least, VGA monitor is also required as it is used to display the game.   

**Making the Game:**   
The first step of making our game is figuring how to display the VGA. We had no idea how to even begin generating VGA, so we based our VGA generator on a code we found on a website. After we got the VGA to work, we added borders to the edge of the display area. This is a fairly easy process; all we had to do is assign the counters for x and y within two boundaries within the display area and assign a color for it. After getting the border to display, we got the snake head to display in the center of the screen by performing a similar process.
     
After making the head of the snake, we then proceeded to give it movement. We initially built a state machine and used the push-buttons located on the DE2-115 board as the snake’s movement. However, it was pretty hard to control the snake with the push-buttons, so we convert to PS/2 keyboard inputs later on.  When converting from push-button inputs to PS/2 keyboard inputs, we built a separate module for keyboard inputs, assigned W, A, S, D to their own hexadecimal code, and called it into the main snake code. We had to modify the state machine to make it compatible with the keyboard input module.     

After implementing the movement, we tried to display the food with the same process as we did for the snake head and border. After we got the food to display, we made a randomizer for it so that it spawns in random locations each time the game resets. Our randomizer isn’t the greatest, however it still gets the job done.  
  
After getting the food to display and spawn randomly, we then figured out how to make the snake eat the food. We figured that the best way to implement it is when the snake head collides with the food, the food respawns in a different place. We had several issues with the collision due to the fact that we thought the collision method didn’t work. However, after spending hours, we finally figured out that the collision method works, but the clock is ticking at a different rate making the food respawn time be delayed, so we fixed it by setting the respawn timer to a different clock.  
  
Since we finally got the collision to work, we figured it would be appropriate to add the bodies of the snake. Since we don’t know how to make an Arraylist in Verilog, we just hard coded the body parts. We made 15 body segments total, each having their own x and y positions. we set their positions to the positions of the body segment in front of them.    

Finally, since we got the essentials for a snake game, we decided to not make our snake as lengthy as the original snake game, where you keep going until the snake fill up the whole screen. Therefore, we made it so that you will win the game if you ate the food 16 times. 
   
**Code Description:**  

![](https://github.com/wang-dw/287-Project/blob/master/Media/UpdatePage1.PNG)  
updateCLK()  
* Sends a delayed pulse to update the snake’s movement.
* Each time the clock ticks 2.5 million times it updates. 
 
![](https://github.com/wang-dw/287-Project/blob/master/Media/ReducePage1.PNG)  
clk_reduce()  
* Clock reduces the original 50 MHz clock to 25 MHz so it can display VGA. 
 
![](https://github.com/wang-dw/287-Project/blob/master/Media/KBInputPage1.PNG)  
kbInput()  
* Takes data from a PS/2 keyboard and allows movement input from it.  
* It uses hexadecimals values to read W, A, S, D as movement inputs. 
 
![](https://github.com/wang-dw/287-Project/blob/master/Media/VGAPage1.PNG)
![](https://github.com/wang-dw/287-Project/blob/master/Media/VGAPage2.PNG)  
VGA_generator()  
* It has a horizontal and vertical front and back porch and sets the display area within that region.  
* It counts each pixel separately according to each tick and syncs the horizontals with counter of x and the verticals with counter of y.  

![](https://github.com/wang-dw/287-Project/blob/master/Media/MainPage1.PNG)
![](https://github.com/wang-dw/287-Project/blob/master/Media/MainPage2.PNG)  
Snake()  
* Main module.  
* Brings all other modules together.  
* Assigns snake head and food to its corresponding values.  
* Created initial values for food, snake head and snake body positions.  
    * We hardcoded each body segment of the snake.  
![](https://github.com/wang-dw/287-Project/blob/master/Media/MainPage3.PNG)
![](https://github.com/wang-dw/287-Project/blob/master/Media/MainPage4.PNG)
![](https://github.com/wang-dw/287-Project/blob/master/Media/MainPage5.PNG)  
* 1st always block:  
    * Uses VGA clock.  
    * If reset is zero, we randomize the food to a different position. We set all the body segments to zero, along with win_game, game_over and foodCount.  
    * If reset is not zero:  
        * If the snake head or snake bodies collides with food, it respawns to a different location and adds one to the total food count.  
        * If food spawns in the border, respawn somewhere else.  
        * If snake head collides with any snake bodies or with the border, then game over.  
        * Adds one body each time the food counts increases by one.  
        * If food count is over 15, then you win the game.  
![](https://github.com/wang-dw/287-Project/blob/master/Media/MainPage6.PNG)  
* 2nd always block:  
    * Uses the updated pulse  
    * If reset is zero, initial position for snake is in the center of screen. 
    * If reset is not zero:  
        * Position for food is randomized.  
        * Body position is updated to the body position in front of it.  
        * Directional cases:  
             * Assigns how many pixels the snake moves when a direction is pressed.  
* 3rd always block:  
    * Uses VGA clock.  
    * Assigns the border value.  
    * Assigns colors to objects.   
![](https://github.com/wang-dw/287-Project/blob/master/Media/MainPage7.PNG)  
* 4th always block:  
    * Initializes red, green and blue VGA colors  

**How to Play:**   
	After running the program through the DE2-115 board, the border will be blue, food will be in red, and the snake will be white color. Press W to go up, S to go down, A to go left, and D to go right. To reset the game, use the KEY[0] button located on the bottom right of the DE2-115 board. When the screen turns red, it means that snake’s either gone off the valid area, or has collided with itself. When the screen turns green, it means that you ate the food 16 times and you won the game. Have fun and enjoy!  

**Conclusion:**  
	Overall this project is very difficult and time consuming due to low level language of Verilog. We have a base understanding of how Verilog functions however we don’t have enough information to implement any advanced functions that Verilog can offer.  

**Sources:**  
http://www.instructables.com/id/Snake-on-an-FPGA-Verilog/  
http://fpga4fun.com/PongGame.html  
https://github.com/ClementSu/Snake--Verilog-/blob/master/Snake.v
