# Grid-Tower Defense
An isometric tower defense game that uses a grid system to place differently sized towers. Waves of enemies move in a determined path and the player must place towers to prevent them from reaching the end of the path. Towers are bought, sold, and upgraded with money that is gained from defeating enemies. The game ends once the players health reaches 0 or the 25th round is beaten.

Made in Unity.

<img width="1146" height="615" alt="image" src="https://github.com/user-attachments/assets/314bc58e-dcd9-4c9c-8a75-ad81ea5a6297" />
  
## Grid System
Using the Unity coordinates, a grid is created by storing those coordinates in an array. A grid manager is used to keep track of what the coordinates of the grid are and what cells of the grid are occupied.
### Grid Manager Features 
- Functions to display and resize the grid in engine using a context menu function
<img width="382" height="353" alt="image" src="https://github.com/user-attachments/assets/ade442a5-aa3a-4550-bcf5-8befd394b1a1" />

- Raycast to detect the current coordinate that the mouse is hovered over
- Ghost object to show if a tower is placeable or not depending on its size and obstacles on the grid
#### Placable: 
<img width="475" height="264" alt="image" src="https://github.com/user-attachments/assets/f7516a62-fce6-4d86-80f1-2081fc47b305" />

#### Not Placeable:
<img width="475" height="264" alt="image" src="https://github.com/user-attachments/assets/b7f503b6-4011-434c-89ec-c4980828105b" />

## Tower Types
Each tower has a different effect, range, size, and cost. Towers can be upgraded to increase their effect strength and range. 

### Cannon
- Type: Weapon
- Description: Fires high-damage bullets at enemies in range at slow intervals
- Size: 2x2
- Cost: $50
<img width="286" height="168" alt="image" src="https://github.com/user-attachments/assets/53555a75-7d3c-4499-af30-127bde602fa0" />

### Turret
- Type: Weapon
- Description: Fires low-damage bullets at enemies in range at fast intervals. 
- Size: 2x1
- Cost: $70
<img width="286" height="168" alt="image" src="https://github.com/user-attachments/assets/f488053b-efda-4fae-ae5d-ec6a66d29235" />

### Battery
- Type: Buff
- Description: Increases the damage of ally towers within range
- Size: 3x3
- Cost: $100
<img width="286" height="168" alt="image" src="https://github.com/user-attachments/assets/f3d83a56-162f-4bb9-be05-0b06fc84014d" />

### EMP
- Type: Debuff 
- Description: Slows down enemies withing range
- Size: 1x1
- Cost: $50
<img width="286" height="168" alt="image" src="https://github.com/user-attachments/assets/16c2b238-1327-4d94-b464-0343ff3a16b4" />
