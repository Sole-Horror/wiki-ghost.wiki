The machinery (this is where the majority of your wiki content should be focused)
What are the mechanics, rules and economies you’re basing your project around? What are the larger meta-structures?
Comprehensively detail these core mechanics and features of your game individually (separate the Power Pellets, Ghosts and Cherries!), and cross link them to one another. 
Present as a clearly and consistently formatted combination of images, diagrams and text.
Sometimes a diagram or flowchart can more quickly communicate mechanical ideas than words alone. Consider also using Finite State Machines (FSMs) in these cases.
Link these pages to and from relevant Trello cards in your team's board, so that team members working on tasks can refer easily to the documentation.


## The Ghost
The Ghost is the protagonist and player controlled character of Lost Lily. The goal of the Ghost is to lead [Lily](#lily) safely through the world, using their abilities as a ghost to accomplish said goal.

### Incorporeal Body
As the Ghost, the player will be able to move without being hindered by obstacles. This includes being able to:
* Move without being affected by gravity
* Move through walls, objects and other characters

However, the Ghost cannot pass through [Sealed](#seals) Objects or Walls.

### Possession
The ghost is able to take possession of creatures and objects within the Interstice. While possessing a creature/object, the ghost will have access to a unique set of abilities/actions tied to the creature/object. When leaving possession of a creature, the creature will be dazed and remain passive for a brief moment before resuming its usual behaviour. 

## Lily
Lily is the deuteragonist of Lost Lily. Lily is a child lost within the Interstice that the Ghost must safely escort out of the world. However, unlike the creatures and objects found within the Interstice, she cannot be possessed and must instead be lead by possessing the [Butterfly](https://github.com/Sole-Horror/wiki-ghost/wiki/The-Machinery#butterfly).

### Behaviour
Whenever she is in a certain radius of the [butterfly](https://github.com/Sole-Horror/wiki-ghost/wiki/The-Machinery#butterfly), she will move towards its direction. She will naturally jump and/or climb depending on if it’s required in her path. However, if there is a dangerous creature or the Ghost approaches her without possessing the Butterfly, Lily will run away until the creature/Ghost is out of her vision.

## The Butterfly
As the ghost is an ethereal being, it was necessary to add a method that allows the player to control Lily’s movements without conceding the experience of an escort game. The butterfly takes this role as the director of Lily’s movements.
### Behaviour
It will slowly move around; however, it will not move too far from its initial resting point. (TBD)
### Possessed
Upon being [possessed](https://github.com/Sole-Horror/wiki-ghost/wiki/The-Machinery#possession), the player will be able to move the butterfly freely through the map. ([Lily will follow along if they are in close proximity of her.](https://github.com/Sole-Horror/wiki-ghost/wiki/The-Machinery#Lily))

***

# The Enemy

![Untitled Diagram drawio](https://user-images.githubusercontent.com/102201978/164975595-cb8071a1-b312-4a13-aae8-60557ecbf2cc.png)
Enemies in Lost Lily will primary follow the above FSM diagram unless specified.

## Aggressive Creature (Name WIP)
An aggressive creature that attacks anyone and anything that is brave enough to come close to it.
### Behaviour
It will be in a constant state of aggression as it wanders around the level. If Lily comes into close proximity, it will be alerted and attempt to attack her.  
### Possessed
Upon being [possessed](https://github.com/Sole-Horror/wiki-ghost/wiki/The-Machinery#possession), the player gains the following ability:
- Able to attack other creatures


## Block Pusher (Name WIP)
A subdued creature that rarely bothers with other beings, and instead prefers using its immense strength to alter the environment. 
### Behaviour
TBD (Maybe charges at Lily, or it can be a passive creature)
### Possessed
Upon being [possessed](https://github.com/Sole-Horror/wiki-ghost/wiki/The-Machinery#possession), the player gains the following ability:
- Able to push around Blocks
### Blocks
These are heavy objects which can only be moved by the Block Pusher. These will function as a regular platform and as such, can be jumped on by characters. 
Blocks are able to be stacked to create higher platforms.


## Monkey Creature (Name WIP)
A small but agile creature that shares many similarities to that of a monkey.  
_It will function as the main platforming creature the player can use to interact with the level._
### Behaviour
It will be hanging from vines or platforms and will usually be stationary. If Lily walks below, it will be enraged and immediately jump down to attack her. 
### Possessed
Upon being [possessed](https://github.com/Sole-Horror/wiki-ghost/wiki/The-Machinery#possession), the player gains the following abilities:
- Able to climb and swing from [Vines](https://github.com/Sole-Horror/wiki-ghost/wiki/The-Machinery#vines)
- Able to pick up [Keys](https://github.com/Sole-Horror/wiki-ghost/wiki/The-Machinery#locked-doors) and [Flowers](https://github.com/Sole-Horror/wiki-ghost/wiki/The-Machinery#flowers)


## Boulder Spewer (Name WIP)
A sedentary creature that churns out boulders inside its body before spewing them out at any threats, or just for fun.
### Behaviour
It will be typically stationary and when active will periodically shoot out rolling projectiles in the direction it is facing. 
### Possessed
Upon being [possessed](https://github.com/Sole-Horror/wiki-ghost/wiki/The-Machinery#possession), the player gains the following abilities:
- Able to manually fire the projectiles at will
- Able to change the direction of the creature
### Projectiles
The generated projectiles will continuously roll in a direction, only stopping upon collision with a character or wall. Upon collision with a character, the latter will be harmed or killed.

Projectiles manually fired by the player will not affect Lily.


## Bubble Spewer (Name WIP)
A sedentary creature that continuously spits out bubbles.
### Behaviour
It will be typically stationary and will periodically shoot out moving blocks in the targeted direction.
### Possessed
This creature cannot be [possessed](https://github.com/Sole-Horror/wiki-ghost/wiki/The-Machinery#possession).
### Bubbles
Bubbles shot out by the Bubble Spewer continuously float in the targeted direction before breaking upon collision with a wall or platform.

Characters will be able to jump on them to traverse the level. Although it can be used in this way, they will also impede their movements by continuously pushing them in its direction upon collision.


## Pop Up Enemy (Name WIP)
A stealthy and cunning creature that lives underground. It will lure its prey above its habitat before popping up and killing them.
### Behaviour
It will periodically rise out of the ground, killing any character that is in its range before returning. 
### Possessed
This creature cannot be [possessed](https://github.com/Sole-Horror/wiki-ghost/wiki/The-Machinery#possession).


## Small Creature (Name WIP)
A small creature that scurries around the forest. It makes use of its small size to travel safely through small passages. 
### Behaviour 
TBD
### Possessed
Upon being [possessed](https://github.com/Sole-Horror/wiki-ghost/wiki/The-Machinery#possession), the player gains the following abilities:
- Able to move through shorter passages
- Able to move across ["weak" platforms](https://github.com/Sole-Horror/wiki-ghost/wiki/The-Machinery#weak-platforms)
- Able to pick up [Keys](https://github.com/Sole-Horror/wiki-ghost/wiki/The-Machinery#locked-doors) and [Flowers](https://github.com/Sole-Horror/wiki-ghost/wiki/The-Machinery#flowers)


## Stalking Enemy (Name WIP)
A stealthy creature that creeps around the forest slowly tracking its prey before rapidly killing them. It seems to be targeting Lily.
### Behaviour
It will patrol around the level and will slowly inch towards Lily’s direction, provided she is not hidden, and upon getting close enough, will lunge towards and kill her.
### Possessed
This creature cannot be [possessed](https://github.com/Sole-Horror/wiki-ghost/wiki/The-Machinery#possession).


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
