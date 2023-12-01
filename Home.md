# Welcome to the Unity Bullet Hell Engine Wiki!


## Features
### Player Movement:
- Player movement is achieved by attaching to rings and lines.
- Player free movement (TODO).
### Improved Performance:
- Projectile spawners and projectile object creations are queued in an instantiation schedule. Developers can set the maximum instantiations per tick and - maximum destructions per tick (default is 2 for both).
- Custom collision detection (TODO). This feature doesn't use Unity colliders and rigidbodies to enhance performance.
### Level Development:
- Levels can be customized by adding game objects with different action components to the level controller. It utilizes Unity's serialized fields for - easy customization.
- Supports spawn actions, dialogue actions (TODO), background change actions (TODO), and object movement actions (TODO).
- Projectiles and spawners are added as prefabs within Resources/Prefabs and can be selected to spawn through a spawn action.

### Projectiles:
- Translational movement: moves projectile in a straight line with given speed and acceleration
- Rotatiational movement: projectile rotates around select object
- Functional movement: supports cos, sin, ax+b, can be piecewise (TODO)





