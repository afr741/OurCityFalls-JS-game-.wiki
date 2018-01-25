## **1.** Game Concept / Genre

**1.1.** 2D platforming shooter set in an apocalyptic world overrun by the undead.

**1.2.** The game progresses through the player completing each level within the game. At the end of each level there is a specific boss enemy to be defeated. Upon defeating the boss, the player is gifted a new weapon and is sent back to the level-select menu, where they can decide which level to tackle next.

**1.3.** The style of the game is 8-bit pixel horror-survival.

[Back to Top](https://github.com/afr741/CS4770/wiki/Game-Requirements#1-game-concept--genre)

## 2. Gameplay and Mechanics
***Mechanics are detailed [here](https://github.com/afr741/CS4770/blob/master/4770%20Game%20Mechanics%20(1).pdf).**
### 2.1. Gameplay

**2.1.1.** 	Similar to Mega Maker, must login to server to access the game.(Or click Offline mode button to play offline(without accessing the database)).

Different Mechanics:

Different type of Weapons(each Level will have different starting weapon) <br />
Different type of platforms(spikes, holes, moving platforms, slippery tiles )) <br />
More features (time limit, getting a higher score by killing more enemy) <br />
In-game objects: Health pack, projectile-modifying pack, pushing box <br />

**2.1.2.** Game progression is the player working through each level in the level select screen, defeating each boss and collecting new weapons until they have completed all of the levels. Once each of the main levels are completed, the player gains access to a final level where the final boss resides. After defeating the final boss, the player will have completed the game’s story.

**2.1.3.** Each level has unique style and different mechanics. The cave level for instance, 
has falling stalagmites, and stalactites protruding from the floor which acts as spikes which kill the player. The basic challenge of the game is making it to the end of the level, progressing from left to right, avoiding death from enemies and the environment, then defeating the level boss.

**2.1.4.** There may be blocks the player has to push off of ledges in order to make a bridge, or a floor button the player must step on to open a door in the level.

**2.1.5.** Objective of the game is to make it through each level, defeating each boss. Once each level is completed, the player will find the antidote to save humanity.

**2.1.6.** The player will pick a level from the main screen – player will progress through the level, shooting and dodging enemies, collecting pickups. At the end of the level there will be a final boss which the player must defeat. After the boss is defeated, the player will be rewarded with a new weapon and will be taken back to the level select menu. 

**2.1.7.** The game will not have checkpoints. The game data will be saved each time a player completes a level. The reason for this is because we want the player to restart levels if they die, pushing them to learn patterns and layouts. The levels will not be lengthy enough to warrant checkpoints.
***

### 2.2. Mechanics

**2.2.1.** The physical universe works similar to the real world. Gravity behaves as normal, or close to it. Collisions also work like the real world.

**2.2.2.** Players can move left, right, crouch, jump. They can also use a melee attack and throw grenades. Controls are able to be customized, but by default will be: move left = left arrow, move right = right arrow, crouch = down arrow, jump = up arrow, shoot = c, throw grenade = x, melee attack = right ctrl. Limits on the player's movement would be gravity (can only jump so high off the ground) and the player can only move so fast. 

**2.2.3.** The player will pick up objects by walking over them and pressing crouch (down arrow). Some objects (crates/blocks) can be moved by the player by simply walking into them and pushing them. 
	
**2.2.4.** Different Mechanics for every object:

Health packs - player needs to walk over/jump it.
Projectile modifying pack: walk over it.
Pushing box: Push to the left/right
	
**2.2.5.** The player combats the enemy by shooting with their equipped weapon, throwing grenades, or using melee attacks. The combat is in real-time and takes place within the same scene as the rest of the game (player is not taken to another scene to fight enemies). 

**2.2.6.** There is no economy in the game.

**2.2.7.** The game screen moves from left to right with the player. Certain areas will have a full-screen transition (when the player arrives at a boss).

**2.3.** In the options menu, player can change the keyboard controls, difficulty, turn music and sound effects off and on. In the Difficulty menu, there will be an option to choose from 3 different difficulties: Easy, Normal, Hard. These options modify the health of the enemies (easy = less health, normal = regular health, hard = increased health).
***

**2.4.** As for cheats, there will be an invincibility option available to players who complete the game. This option will be available in the Options menu. This cheat prevents the player from taking any damage (but falling out of the level will still result in death).

***
[Back to Top](https://github.com/afr741/CS4770/wiki/Game-Requirements#1-game-concept--genre)


## 3. Story, Setting and Character

### 3.1. Story

**3.1.** The world has been turned upside-down by a zombie outbreak. Our player has heard of a possible antidote located in a mysterious lab on the other side of the city. Now he must make his way through the ravaged lands to find the antidote and rescue humanity before it is too late. Behind this outbreak is none other than Dr. Pandemic, a raving lunatic of a scientist. Does Dr. Pandemic have a true motive behind his actions, or is he simply mad? 
***

### 3.2. Setting and Character(Game World)

**3.2.1.** The world is in disarray. Cities are burning and broken, and the streets are empty except for the corpses of those who have fallen and remain fallen, as well as those who got back up. Individual levels vary in style, such as the forest which is filled with trees and rocks, as opposed to Purity City which is littered with wrecked cars, broken windows, and buildings. 

**3.2.2.** The game will begin with the player arriving at Purity City. The city is filled with the dead, littered with wreckage, and full of fire. The player must make their way through the city to reach Ravenbeak Forest which hides a cave rumored to contain Dr. Pandemic's secret lab. Ravenbeak Forest is filled with trees and rocks, and zombie wildlife. The player must reach the end and enter the next level (The Cave). The Cave has many environmental hazards like falling stalagmites and sharp stalactites, not to mention the zombies and bottomless pits. The player must make it through and uncover the hidden lab of Dr. Pandemic. The lab is the final level and where the player will face off against Dr. Pandemic, hopefully uncovering the antidote to save humanity in the process.

**3.2.3.** Characters will include: the player character, unique bosses for each level, Dr. Pandemic(the final boss). The player character and Dr. Pandemic are the main characters that the game is based around.
***
[Back to Top](https://github.com/afr741/CS4770/wiki/Game-Requirements#1-game-concept--genre)

## 4. Levels

**4.1.** Levels are accessed through level menu. They are completed by the player reaching the end of the level and defeating the boss. The idea is to have a menu where the user can select which level to play in whatever order they wish, barring the final level. This may change in order to sculpt a more streamlined story.

**4.2.** As an example of a level, The Cave level will have the player jumping over seemingly bottomless pits, jumping over spikes, and dodging falling stalactites. This level will be challenging mostly because of the sheer number of objects to look out for. It will incorporate more platforming than the other levels, and will be a ramp up in difficulty as it will lead to the final level where Dr. Pandemic is residing. The boss at the end of The Cave will involve platforming mechanics in the fight (platforms, pits, etc.). The Cave will also 

[Back to Top](https://github.com/afr741/CS4770/wiki/Game-Requirements#1-game-concept--genre)

## 5. Interfaces

**5.1.** The HUD will contain a health bar, the currently-equipped weapon, and a grenade visual for how many grenades the player still has available. There will also be a score and time interface keeping track of the current score and time in the level. The camera will move along with the player until the player reaches a certain point of the level (at this point there may be a transition).

**5.2.** Player controls the game with the keyboard. The arrows will be used for menu movement and in-game movement (up arrow = jump, left arrow = left, right arrow = right, down arrow = crouch, c = shoot, x = throw grenade, right ctrl = melee strike, enter = select, esc = previous menu).

**5.3.** Music plays when the game starts up in the title screen, in the main menu, in the level select menu, in the options, basically always unless the player turns music off. Sound effects will play for nearly every action, such as shooting, attacking with melee, grenades bouncing and exploding, selecting something in the menu, taking damage, jumping, etc. Individual enemies will also have their own sound effects such as zombies moaning, bosses attacking or grunting. 

[Back to Top](https://github.com/afr741/CS4770/wiki/Game-Requirements#1-game-concept--genre)

## 6. Artificial Intelligence

**6.1.** Enemies move toward and away from the player, shoot at the player, shoot in one direction.(Each boss will have a unique pattern and movements(jump, move toward and away from player, unique attacks and patterns). Some basic zombies move in a structured pattern (left to right). More advanced enemies will chase the player, or shoot at the player. Some enemies (parasites) will attempt to leap onto the player and take control of his actions. One example of a boss is the zombie bear. This enemy will charge back and forth across the screen as one action, and attempt to grab the player with another attack. It will charge toward the player to the other side of the screen, and then back again, and then it will charge and try to grab the player, but the number of charges before grabbing will not be the same each time so that there is some level of unpredictability. 

[Back to Top](https://github.com/afr741/CS4770/wiki/Game-Requirements#1-game-concept--genre)

## 7. Game Art

**7.1.** Character will be in 2D 8-bit style, developed with a pixel art program (Aseprite). Free assets will also be implemented. The style will be abandoned and destroyed objects and landscape, looted areas, corpses, etc. Overall, the style will be dark and gloomy, in color, but washed out and faded looking.

[Back to Top](https://github.com/afr741/CS4770/wiki/Game-Requirements#1-game-concept--genre)

## 8. Level Editor

**8.1.** The level editor will allow users to choose from a selection of all available objects, enemies, weapons, and pickups in an inventory interface. The user will click, drag, and drop these assets onto the canvas background and begin building a level, filling it with objects and enemies. There will not be any restraints, as we want the user to be able to be as creative as they wish and really test the engine.

**8.2.** User can choose objects with mouse clicks, drag and drop.

**8.3.** Blank canvas with a default background. The top bar menu contains 6 menu options: backgrounds, structure, characters, minions, game object and bosses. A bottom bar menu with play(test), save, and exit buttons.

**8.4.** The level editor will contain a TEST option. While a user is creating or editing a level, they may choose to test the current state of the level by clicking the TEST button. This will begin the level (and save its progress) in its current state with the most recent changes.

[Back to Top](https://github.com/afr741/CS4770/wiki/Game-Requirements#1-game-concept--genre)

## 9. Player Account

**9.1.** The player profile will show achievements, number of levels completed, weapons unlocked, high scores, and fastest times.

**9.2.** Save Points will be used. The game will be saved upon the completion of a level.

**9.3.** High scores and fastest times will be saved for each level. 

**9.4.** 
Level achievement(Highest level) 
Achievements will include: finishing the game without a single death, finishing the game only using the starting weapon, killing 100 enemies, finishing the game entirely, and also some score-based achievements such as reaching 1000 points in the first level.

[Back to Top](https://github.com/afr741/CS4770/wiki/Game-Requirements#1-game-concept--genre)