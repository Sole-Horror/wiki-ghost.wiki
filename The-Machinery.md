The machinery (this is where the majority of your wiki content should be focused)
What are the mechanics, rules and economies you’re basing your project around? What are the larger meta-structures?
Comprehensively detail these core mechanics and features of your game individually (separate the Power Pellets, Ghosts and Cherries!), and cross link them to one another. 
Present as a clearly and consistently formatted combination of images, diagrams and text.
Sometimes a diagram or flowchart can more quickly communicate mechanical ideas than words alone. Consider also using Finite State Machines (FSMs) in these cases.
Link these pages to and from relevant Trello cards in your team's board, so that team members working on tasks can refer easily to the documentation.


## The Ghost
The Ghost is the protagonist and player controlled character of Lost Lily. 

### Incorporeal Body
As the ghost, the player will be able to move without being hindered by obstacles. This includes being able to:
* Move without being affected by gravity
* Move through walls, objects and other characters

However, the Ghost cannot pass through [Sealed](#seals) Objects or Walls.

### Possession
The ghost is able to take possession of creatures and objects within the Interstice. While possessing a creature/object, the ghost may potentially have access to a unique ability/action tied to the creature/object. When leaving possession of a creature, the creature will be dazed and remain passive for a brief moment before resuming its usual behaviour. 

## Lily
The escort target of the game is Lily. The player will be unable to directly control her movements and will instead direct her using other methods.

### The Butterfly
-

***

# The Enemy
## Aggressive Creature (WIP Name)
An enemy that patrols the map and attacks Lily if she moves too close to it. 
When possessed, the creature can be used to attack other creatures, removing them as an obstacle.

## Pusher (WIP name)
A creature with immense strength. When possessed, Pushers can be used to push objects in the world. 

## Monkey Creature (WIP name)
An enemy that will function as the main platforming creature used by the player. Whilst not possessed, they will be static and will attack Lily if she moves too close.

Upon being possessed, the player unlocks the ability to:
* Climb up platforms
* Swing from vines
* Pick up items

## Boulder Spewer
A creature which spews forth rolling projectiles. When active, the creature creates rolling projectiles periodically. The generated projectiles can kill Lily if she does not avoid them. Other creatures hit by the projectile may be killed or harmed upon impact. Otherwise the projectile will crumble upon colliding with a wall. When possessed, the player can manually fire the boulders. Boulders fired in this manner are harmless to Lily.

## Bubble Spewer
A creature which spits out a moving block (bubble) in the direction it is facing. This block can be stepped on and will break upon collision with a wall. 

Although the blocks can be used by the player to traverse the level, it may also impede their movement by pushing them off of platforms. 

## Pop Up Enemy
A creature based on Mario's piranha plant. Every few seconds, it will pop up and kill any character standing above it, before returning to the ground. 

## Small Creature
A creature that is smaller than the other creatures which allows it to move through shorter passages. 

## Stalking Enemy
A creature that will be wandering around the level, purposely looking for Lily. If Lily is not hidden, it will slowly move towards her until it is close enough to kill her.

***

# The Level
## Seedlings
Seedlings appear as small buds that can be possessed by the ghost to stimulate its growth. Depending on its direction of growth, it will grow into various plants. These include:
* Upwards - Will grow into walls (Mushrooms?)
* Downwards - Will grow into climbable/swingable vines
* Sideways - Will grow into horizontal platforms (Leaves?)

### Vines
Vines are our game's version of ladders commonly featured in other 2D platformer games. Additionally, it will also function as a swingable object used by the [monkey creature](#monkey-creature-wip-name).

## "Weak" Platforms
These are platforms which will break if a character that is too "heavy" passes over it. 

Lily will be able to traverse these platforms without fear of breaking them. This allows the player to use these platforms as an additional method of keeping Lily safe from the creatures.

## Spikes
A simple ground trap that kills any character (except the ghost) which steps on it. 

## Elevator Platforms
A platform which is able to move up and down. Upon being possessed, the player will be able to raise or lower the platform as they wish. 

## Safe Zones
Areas scattered across levels where Lily is able to stand in without fear of being attacked by the wandering threats. 

## Impassable Walls
Walls that are [sealed](https://github.com/Sole-Horror/wiki-ghost/wiki/The-Machinery#seals), preventing the ghost from passing through them. 

## Raiseable Walls
Possessable walls which can be raised to open up a pathway. Depending on the level design, the wall may block off another path once raised.

## Rotatable Platforms
Possessable platforms which can be rotated in a direction. If combined with the [seedlings](https://github.com/Sole-Horror/wiki-ghost/wiki/The-Machinery#seedlings), it will alter how they will grow.

## Seesaw Platforms
A platform that can be weighed down, creating a diagonal platform.

## Puzzle Mechanics

### Locked Doors
Doors which require keys to be collected and used to open them. 

### Seals
Markings that repeal the Ghost. Sealed objects, creatures and walls cannot be possessed or passed through without removing the seals.

### Flowers
A collectible which will be placed in various levels. The player can collect flowers which will unlock information that expands upon the [narrative](https://github.com/Sole-Horror/wiki-ghost/wiki/Narrative).

It will be an optional task that players can attempt.

### Fog
Fog will obstruct the vision of the [ghost](https://github.com/Sole-Horror/wiki-ghost/wiki/The-Machinery#the-ghost), causing players to be unable to see certain areas of the level.

This may be combined with [seals](https://github.com/Sole-Horror/wiki-ghost/wiki/The-Machinery#seals) as to create a way to remove the fog.

***
