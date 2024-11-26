This game is a simple Chrome dinosaur running game

Press W to jump and avoid the blocks, can you complete both stages and win?

[runnerGame.zip](https://github.com/user-attachments/files/17837919/runnerGame.zip)


Here is the website I got my documentation from. While I explain the games I will link the exact page I looked at for that information. 
* https://www.ursinaengine.org/documentation.html

![image](https://github.com/user-attachments/assets/e1f9c346-29be-434d-98e4-38c6c6822f33)



We first need to import ursina into the py file. We will also import sys so we can exit the application upon loss. All objects are made up of entities. You can change size, position, color, add colliders etc.
* (Entities - https://www.ursinaengine.org/entity_basics.html)
* (Entities 2 - https://www.ursinaengine.org/api_reference.html#Entity)


![image](https://github.com/user-attachments/assets/49573ce8-d23f-47c4-8d07-b315b680c26b)


You can make entities appear and disappear using .visible. Each stage has a teleport at the end, the first teleport loops into a stage 2 scenario, while teleport2 is the entity that ends the game on a win. Both share the same position, with it being teleport2.visible = False it won't override the first teleport. 

We want the camera to look at the player, using camera.look_at(player) we can do just that. We will come back to the camera later.

* https://www.ursinaengine.org/api_reference.html#camera

![image](https://github.com/user-attachments/assets/56725306-6bf4-4e77-b030-bb8a9ca99a6f)

We can also add and remove text with the same logic as the entities. We can scale and put them into specific positions on screen for a nice HUD.

* https://www.ursinaengine.org/api_reference.html#Text

![image](https://github.com/user-attachments/assets/e23cdd42-dec9-41e4-a0f4-a904f979f5da)

We use import time for time.sleep() to add a delay before application.quit() closes the game.

* application - https://www.ursinaengine.org/api_reference.html#application 
![image](https://github.com/user-attachments/assets/4ac26f2d-69ef-4029-9da4-d2e18b8c18f6)

I added simple dev credits if the player happens to jump over the teleports at the end of each stage. Did you know the first gaming easter egg was a dev credit from Warren Robbinett inside of Atari's Adventure? 

The stage2 function takes all the enemy entities and scales them twice their size for a challenging stage 2. The first teleport is swapped out as well as the games objectives. Players position goes back to the beginning of the line and the game proceeds.
* application - https://www.ursinaengine.org/api_reference.html#application


![image](https://github.com/user-attachments/assets/f3876a76-1cfe-4bd8-b153-c98d424f1e11)

This is the update function, it updates the code every frame and is used for score keeping and such. Global brings in the jumpTimer and jumping variables. Player x += 0.15 within the update makes the player move right constantly as a rate of 15. THis is how were gonna get our gameplay loop. Inputs use held_keys[], so pairing W with the false jumping variable we get a jump, the jumptimer shoots to 0.75. 
If the player is jumping they are suspended at y = 2 while the timer counts down with time.dt. When the jumptimer reaches 0 the player is put back to y = 0.

* https://www.ursinaengine.org/api_reference.html#Keys

The camera is back and with it in the update function, it will constantly stay looking at the player as well as move alongside them.  

![image](https://github.com/user-attachments/assets/fc9b33e3-3eea-4ba7-858c-b97840dff286)

These are the collisions between the player and enemy entities. if the player intersects an enemy the gameOver text displays, invoke calls exitGame and it closes after the delay in the function. 

* https://www.ursinaengine.org/api_reference.html#Collider
* https://www.ursinaengine.org/api_reference.html#ursinastuff


![image](https://github.com/user-attachments/assets/6c1f44eb-bfc2-49df-891d-81c2f7920114)

If the player intersects with the teleport entity the stage2 function is called. If the player intersects with the second teleporter the gameWin text is displayed, the completeGame function is invoked and the game closes just like in the endGame function. If the player jumps over the teleports and intersects with the invisible easterEggBlock then devCredits is called. 

runner.run() runs the game of course, enjoy!
