Welcome to the Arduino-color-TETRIS-for-VGA--monitor wiki!
Hello to all, 

I have reproduced a color version of the classical game TETRIS running for a VGA monitor, by means of a bare Arduino Uno and few other components. 
![](https://lh5.googleusercontent.com/-58CPx4rLTd8/VnhsXwgNTzI/AAAAAAAAAXw/jiqTWrZHL2k/w958-h766-no/Tetris.JPG)
The goal was avoid any special shield or supporting IC. The only needed components are four buttons, few resistors and a DSUB15 connector (the standard 15 pin VGA one). 
The simple schematic is shown in the picture below. 
![](https://lh3.googleusercontent.com/-ESZ2qu6mKx8/Vh60nysPvNI/AAAAAAAAAVo/mEzPqEmh3sc/w957-h510-no/Schematics.png)
I used Arduino IDE 1.6.4. and the VGAx library done by Smaffer and publish on GitHub here. 


This library allows to use four color with a resolution of 120 x 60 pixels, not many but enough for this retro-game. I optimized the graphic for a 4:3 VGA monitor. The wide-screen is too deformed at the moment, but I plan to write a version where you can choose the monitor type. 

The code is pretty messy but the game runs smoothly, it has a score bar and speed increment when you go to the next level. 


---------------------------
As usual, 
Enjoy!
