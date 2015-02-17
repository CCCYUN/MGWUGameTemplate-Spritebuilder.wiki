# Game Design
### Objective

Collect enough data to decide whether the planet is habitable. Each level is a new planet.


### Gameplay Mechanics

The game uses normal platformer physics. A player can move, jump and climb. There would be disaster and aliens in each planet, aliens are killed by jumping on top of them, and the player should avoid the disaster.

The world contains the player(accompanied by a robot to collect data), aliens, disaster and platforms.


### Level Design

Levels should be focused around a single puzzle that either introduces a new mechanic, tests the players recall of an old mechanic, or combines mechanics to create a more challenging experience.

Since the controls rely on swipes and not a joystick like normal platformers, levels should be laid out horizontally. Levels should not force a player to backtrack. It is best to design levels so the player can flow through them without having to repeatedly stop.

# Technical

### Scenes

* Main Menu (needs continue button to avoid level select when possible)
* Level Select
* Gameplay

### Controls/Input

Swipe based controls
* Swipe left/right to move left/right
* Swipe up to jump
* Tap to cancel movement
* When near ladder, swipe up/down to climb
* Tap and hold to rewind time

### Classes/CCBs

Scenes
* Main Menu
* Level Select
* Gameplay
Nodes/Sprites
* Entity (abstract superclass)
* Player
* Aliens

# MVP Milestones

### Week 1 (2/17 - 2/22/2015)
* Add gravity to all entities/objects
* Control scheme for player

### Week 2 (2/23 - 3/1/2015)
* Implement alien and disaster 
* Rewind implementation

### Week 3 (3/2 - 3/8/2015)
* Level design 
* Save user data 

### Week 4 (3/9 - 3/15/2015) - spring break

### Week 5 (3/16 - 3/22/2015)- finishing core gameplay
* Refine levels -- playtest even more often!!
* Refine control scheme

### Week 6 (3/23 - 3/29/2015)
* Level select scene
* Determine what other polish is needed

### Week 7 (3/30 - 4/5/2015)
Work on rewinding particle effects
Integrate analytics

### Week 8 (4/6 - 4/12/2015) 
Screenshots
Write game description for App store