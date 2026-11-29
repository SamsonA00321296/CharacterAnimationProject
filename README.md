# Samson Animation Project 

## MakeHuman & Blender

### Rig Character
![Model in blender with skeleton visable](https://github.com/SamsonA00321296/CharacterAnimationProject/blob/Development/Animation%20Project%20Media/ModelWithRig.png)

Here we have a character loosely based on Jim Carrey.
This was created in MakeHuman then exported to blender for rigging and animation.

## Animation Clip Creation

https://github.com/user-attachments/assets/fc2b7d71-5bd1-4c8d-b038-b83e5515586e


And here we have a selection of animations displayed in blender

## Unity

### Overview Video

https://github.com/user-attachments/assets/b07bf75e-d3a6-45b5-951d-06aded93dbaf



### Animation Tree
![Image of animation tree](https://github.com/SamsonA00321296/CharacterAnimationProject/blob/main/Animation%20Project%20Media/AnimationTree.png?raw=true)

Here we have an animation tree showing an idle/walk/run state, JumpStart state, InAir state, Jumpland state, Observing state, Trip state and Recover state.


### Blend Tree
![Image of blend tree](https://github.com/SamsonA00321296/CharacterAnimationProject/blob/main/Animation%20Project%20Media/BlendTree.png?raw=true)

Here we have a custom blend tree for the Observing state. This blends between a looking left animation, idle animation and looking right animation to smoothly allow the user to look left and right. (Press "L" then use left/right arrow key)

### Meta Channels
![Image of an animation with meta channels] (https://github.com/SamsonA00321296/CharacterAnimationProject/blob/main/Animation%20Project%20Media/MetaChanelExample.png?raw=true)

This image shows the "Trip" animation. Meta channels were used to disable the players walking, play a sound clip and transition to ragdoll. (Press "T" to trip) 



### Ragdoll
![Character slumped over a box in ragdoll] (https://github.com/SamsonA00321296/CharacterAnimationProject/blob/main/Animation%20Project%20Media/Ragdoll.png?raw=true)

The user can press "R" to enter ragdoll, alternatively they will enter ragdoll after tripping. Momentum is preserved when entering ragdoll.
