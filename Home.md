Welcome to the TimeGun wiki!

# GameObjects in scene
## GameController
### GameController Script
Realize time property
//maybe some more
## Player
Realize movement, has rigitbody and colider

Controlled by Player script
### Player script
realize movement ( void move(Vector2))

realize dead (if time ended or killed)

realize spawn/respawn to spawn point

### Design
Animation, sprites, etc

## SpawnPoint
empty object with position

## GoalPoint
empty object with position

## Gun
### Gun Script
realize "Shot" (void shot(GameObject target_object))

Shot is a line between player and target object

has state property
### Design
// TODO
## BackGround
// TODO
## Premitives
dynamyc parts of level

they are clickable

call void shot(this) 

and using Gun state to set self time scale when clicked

also change GameController time property 

### Movable interface (script)
realize time controll. has (void set_time_scale(float scale))

## UI
// TODO
## InputController
Stick and button to change Gun state

## Bargraph
represents GameController time property



