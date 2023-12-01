Welcome to the unity_bullet_hell_engine wiki!

This is a bullet hell engine for unity.

## Features
### Player movement:
- Player movement by attaching to rings and lines
- Player free movement (todo)

### Improved performance:
- Projectile spawners and projectile object creations are queued in an instantiation schedule. Developer can set max instanatiatons per tick and max destructions per tick (default is 2 for both). 
- Custom collision detection (todo). Doesn't using unity colliders and rigidbodies to improve performance

### Level development:
- Levels can be customized by adding gameobjects with different action components to the level controller. Uses Unity serizalied fields for easy customization. 
- Supports spawn actions, dialogue actions (todo), background change action (todo), object movement action (todo)
- Projectiles and spawners are added as prefabs within resources/prefabs and can be selected to spawn through a spawn action




