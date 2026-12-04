# GAME_PROGRAM-EX--3

## Changing the Third Person Character Mesh and Adding Animations in Unreal Engine

### Aim
To replace the default Third Person Character mesh with a custom character mesh and implement animations such as idle and walking using Animation Blueprints and Blend Spaces in Unreal Engine.

### Experiment Description
This experiment demonstrates how to customize the default Third Person Character in Unreal Engine by replacing its character mesh with a Ninja character and implementing animations. Animation Blueprints, Animation Graphs, and Blend Spaces are used to control character movements and transitions between different animation states.

### Software Requirements
- Unreal Engine 5
- Unreal Engine Blueprint Visual Scripting
- Character Mesh and Animation Assets

### Implementation

**1. Importing the Custom Character Mesh**
- Download a suitable character model with skeletal mesh and animation assets.
- Import the character assets into the Unreal Engine Content Browser.
- Verify that the character mesh has a compatible skeleton.
- Select the Ninja character mesh for the player character.

**2. Changing the Third Person Character Mesh**
- Open the `BP_ThirdPersonCharacter` Blueprint.
- Select the Mesh component.
- Replace the default mannequin mesh with the imported Ninja skeletal mesh.
- Adjust the character's location and rotation to align the mesh correctly with the capsule component.
- Compile and save the Blueprint.

**3. Creating an Animation Blueprint**
- Navigate to the imported character's skeleton.
- Create a new Animation Blueprint.
- Open the Animation Blueprint to access the AnimGraph.
- Configure the animation logic to control the character's movement.

**4. Implementing Idle Animation**
- Import or select the Ninja Idle animation.
- Use the idle animation as the default animation state.
- Configure the AnimGraph to play the idle animation when the character is not moving.

**5. Creating a Blend Space for Walking**
- Create a new 1D or 2D Blend Space using the character's skeleton.
- Configure the movement parameters to control animation blending.
- Add the walking animation to the Blend Space.
- Set the appropriate movement speed values.
- Use the Blend Space to smoothly transition between idle and walking animations based on the character's movement.

**6. Configuring the Animation Graph**
- Open the Animation Blueprint's AnimGraph.
- Add the required animation nodes.
- Connect the Blend Space output to the Final Animation Pose.
- Configure the animation logic to update based on the character's movement speed.
- Assign the Animation Blueprint to the Ninja character's Mesh component.

**7. Testing the Character**
- Compile and save all Blueprints.
- Return to the Level Editor.
- Click Play to test the character.
- Verify that the Ninja character displays the idle animation when stationary and walking animation when moving.

### Screenshots

**1. Animation Blueprint – AnimGraph**

![Animation Graph](https://github.com/user-attachments/assets/fa4a93be-97d5-4c02-99a2-eb98508399a0)

**2. Ninja Character – Idle Animation**

![Ninja Idle Animation](https://github.com/user-attachments/assets/bfefd552-753d-461e-9ad0-e65dad94d59b)

**3. Blend Space – Walking Animation**

![Walking Blend Space](https://github.com/user-attachments/assets/a985277a-8cb7-42ca-9c4a-e4cde6deb8a6)

### Result
Successfully replaced the default Third Person Character mesh with a custom Ninja character and implemented idle and walking animations using Animation Blueprints, AnimGraphs, and Blend Spaces in Unreal Engine.
