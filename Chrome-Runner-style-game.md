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

Time is pre built into ursina and we use that to close the application upon winning and losing. Depending on gameplay results these functions are called, delaying application.quit() using time.sleep()

![image](https://github.com/user-attachments/assets/4ac26f2d-69ef-4029-9da4-d2e18b8c18f6)

I added simple dev credits if the player happens to jump over the teleports at the end of each stage. Did you know the first gaming easter egg was a dev credit from Warren Robbinett inside of Atari's Adventure? 

* application - https://www.ursinaengine.org/api_reference.html#application

