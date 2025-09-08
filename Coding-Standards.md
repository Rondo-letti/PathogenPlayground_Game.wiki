# Coding Standards

Pascal Case is used for script names, classes, methods, assets, and hierarchy elements.

For example:
* Script Name: PlayerController
* Class: PlayerController
* Method: PlayerController()
* Asset: PathogenPlayer
* Hierarchy: GameManager

Camel Case is used for variable names.

For example:
* Variable: moveSpeed


# Commenting

Commenting is used to explain the function of pieces of code in a concise sentence.

Comments abide by these conventions:
* Comments precede the corresponding code
* Space between the // and the start of comment
* Capital letters and proper punctuation used
* No full stop at the end

For example:
* // This is a comment
  
  [code is here]

# Code Scripts
## List
- BounceBehaviour
- EnemyBehaviour
- EnemyDashBehaviour
- EnemyExplodeBehaviour
- EnemySpawner
- GameManager
- GridManager
- HealthUpPowerup
- InfectionBehaviour
- InfectionSlider
- ParalaxController
- PlayerBehaviour
- PlayerController
- SpeedUpPowerup
- Tile
- Timer
- UIBehaviour

## Script Basic Outline
### BounceBehaviour
The script's basic function is to give enemy models a collision trigger when colliding with the player which bounces them off the player model.
### EnemyBehaviour
The script's basic function is to identify and detect players as a target and then move and rotate in order to chase the target. This script also involves a function to de-spawn this enemy if the target is outside of maximum detection range.
### EnemyDashBehaviour
The script's basic function is to identify and detect players as a target and then move and rotate in order to chase the target. This script also has multiple functions to give this specific enemy type the ability to dash a set distance and then to drift afterwards in order to chase the target. This script also involves a function to de-spawn this enemy if the target is outside of a maximum detection range.
### EnemyExplodeBehaviour
he script's basic function is to identify and detect players as a target and then move and rotate in order to chase the target. This script also has multiple functions which allow this enemy type to charge a short distance and release a large area of effect attack, as a result of the function it will also de-spawn acting as a destroy self type ability.
### EnemySpawner
The script's basic function is to spawn in 
### GameManager
The Script's basic function
### GridManager
The script's basic function is to create a grid over the current level for players to infect, this scripts is related to GameManager & InfectionBehaviour.
### HealthUpPowerup
The script's basic function
### InfectionBehaviour
The script's basic function is to detect collision with the player and the grid created by the GridManager script and to create a mask over the initial level map and replace it with a infected variant. The other major function is to increase the infection value within the game which is found within the GameManager script.
### InfectionSlider
The script's basic function is to detect the infection value within the game and move the slider in direct correlation to the infection value which is fund within the GameManager script.
### ParallaxContorller
The script's basic function is to create a parallax effect with the multiple background layers within each level.
### PlayerBehaviour
The script's basic function is
### PlayerController
The script's basic function is create an ability for players to control the direction and speed of the player model, this script also attaches the main game camera to the player model position.
### SpeedUpPowerup
The script's basic function 
### Tile
The script's basic function 
### Timer
The script's basic function is to commence a countdown which will showcase the game over scene if it reaches zero. 
### UIBehaviour
The script's basic function 



