#Team and Title Details

Team 2 (Wednesday tutorial)
![](wiki/red.jpg)

Members:
* Atiqul Islam(100085612)
* Albertus Tanardy(100082794)
* Aydin Sopian(100084745)
* Isal Korale(100085560)
* Zaid Jamshaid(101210075)

Title:
* DX_Ball_Game

***

#Overview of the gameplay


The gameplay consist of three main objects which consist of the bricks, a ball and a paddle. This game is intended to be played on platforms such as PC or Mac. In this game the player will have a set of bricks in various colors (blue, yellow, green, red, prink) on the top of the screen and a grey ball will be placed on a paddle consisting the same color as the ball on the lower portion of the screen. The goal of this game is to use the ball to try to chip away the bricks located on the higher proportion of the screen.The game doesn't currently have audio styles implemented to it.

***

#Game screens and flow
Game Flow: 
![](wiki/Flow.jpg)
The game follows a fairly simple Flow. First, the main menu is shown, from where the user can select to start the game or exit the game or view the high scores. If the user start the gameplay, the game keeps record of the high score, and send the score back to the "High score".

Game Screen: 
![](wiki/s.jpg)
This is the main menu, Here we have Game Play button, high score button and Exit button

![](wiki/s1.jpg)
This is the simple gameplay screen. And this same screen is used for level 2,3 and 4 as well. Only the structure of the bricks changes (see Gameplay section for more detail)

***

#User Interface


 The Game itself is based on a very simple concept. The main page is not really professional, and all of the text is scattered there is no sequence to it it barely visible and makes it hard to navigate. Once you start the game in the initial stages it is very hard to play as the ball is too close to the bricks. The Colours of the tiles are very bright. There is no sound to the game. While you are playing the game, you do not have an option to pause the game.  The game also displays the Memory Usage and Angle which makes the game look very congested at the top and during our iteration we are planning to remove that.
The game also need a Pause button which could be used to pause or exit the game. There are minor issues with the Physics the ball moves randomly when it hits a certain area of the brick. The game in complete is 4 Levels.


![](UI1.jpg)
![](wiki/UI2.jpg)
***

#Gameplay

The game play is based on the classic 2000 arcade game Breakout. The first level starts with an array of bricks (with different colors) towards the top of the widow and a paddle and ball at the bottom. When the player inputs a left click, the ball will be launched from the paddle into the bricks. If the ball hits a brick, the brick will disappear and the player score will increase. Additionally the angle at which the ball will rebound off of surfaces as well as it's speed is determined by the angle of impact on the surface. Lastly the player will lose if they allow the ball to touch the bottom of the window four times. The player can prevent the ball from hitting the bottom of the screen by moving the paddle with their mouse to block the ball and rebound it upwards. If the player succeeds in getting rid of all the bricks, the player will be advanced to another level in which the boxes are ordered differently. There are four levels in total, increasing in difficulty. Below is an image showing the four levels in the game.
![](wiki/DXBallLevels.jpg)

***
#Assets

* hitting, gameplay sounds.
* background picture for menu, gameplay picture,(if we use an image as the background of the game).

***
#Functional Issues
* No pause function
* High score can't be stored
* There are hit-box issues during gameplay with the paddle and the brick
     * The ball sometimes goes through the brick after breaking it
     * The ball sometimes bounces off of circles at unequal angles

***
#Bug Fixes

1.On the game menu once the player clicks on “High Scores” the button is unresponsive, since there is so feedback returned the game stays on the menu without showing the high scores.

2.During game play when the ball hits the paddles, the ball gets stuck inside the paddle and bounces several times within the paddle before leaving the paddle as shown in the image below.

3.The ball doesn’t successful make contact with the paddle, but non-the less bounce back off in close proximity to the paddle.

