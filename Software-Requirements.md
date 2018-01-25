## 1. Project Description
**1.1.** Team members:
* **Jesse Alexander**
* **Kyung Kook Son**
* **Anushervon Faridunovich Rakhmatov**
* **Tha’er Shakhshir.**
* **Shreya Biswas**
***

**1.2.** The four main modules of this project are:

* **Game Engine**: Developing the game engine will be HTML/JavaScript web based, having a Canvas as a standard background for the game as well as all building the game structures within the Canvas. <br />
**Participants:** Anushervon, Tha’er and Shreya.

* **Level Editor**: Since the game will have a variety of levels where each of which is differed by the building structure; therefore, each newly created level or edited existing level will have a unique structure amongst other levels. <br />
**Participants:** Anushervon, Kyung and Jesse.

* **User Interface**: This module consists of all interactions that the user needs in order to perform actions in the game, examples of those interactions are menus such as, User Main Menu, Registeration Menu and options menu. <br />
**Participants:** Jesse and Kyung.

* **DataBase**: This module will be created by MongoDB which is a document database with the scalability and flexibility which is needed for querying and indexing. In this game, Database module will be responsible for storing users’ credentials and users’ achievements. <br />
**Participants:** Shreya and Tha’er  

**1.3.** **Project timeline** is detailed [here](https://github.com/afr741/CS4770/blob/master/Project%20Timeline.pdf)
***

## 2. Product Perspective

**2.1.** <br />
Input devices: Monitor, Keyboard and Mouse <br />
Display type: LCD Monitor(External/Internal) <br />
Screen resolution: 1366x768 (since it is the most common resolution of a computer screen)
***

**2.2.** Network adapter(to connect internet), ROM/RAM Memory, All input devices.
***

**2.3.** Any OS that can run a web browser(Chrome, Safari, Firefox, etc.), MongoDB, Any preferred IDEs or editors.
***

**2.4.** This project supports most web browsers.
***

**2.5.** Half of the available RAM space (at least 1 GB).
***

## 3. Use Cases

#### I. Login(Create account)
**Description:** A player wants to create a new account. <br />
**Actor(s):** Non-registered player, Registration System(Database) <br />
**Triggers:** The player indicates that he/she wants to create/register an account. <br />
**Preconditions:** Player has selected the menu to create an account. <br />
**Post-conditions:** The player is now able to log into the system. Log in screen will be shown to prompt to the player. <br />
**Normal Flow:** This use case starts when a player wishes to log into the game. 

1. The player enters an email address and click the validate button whether to check the email address exists in the database. <br />
2. The player enters a password. <br />
3. The system validates the entered email address and password and logs the player’s into the system. <br />

**Alternative Flow:** Invalid Email address / Password 

The player enters an invalid email and/or password, the system displays an error message. The actor can choose to either return to the beginning of the Normal Flow or cancel the registration, at which point the use case ends.
***
[Back to Top](https://github.com/afr741/CS4770/wiki/Software-Requirements#1-project-description)

#### II. Login(Login)

**Description:** A player wants to login into the system. <br />
**Actor(s):** Registered player, Registration System(Database) <br />
**Triggers:** The player indicates that he/she wants to login. <br />
**Preconditions:** The player has clicked the login button to enter the username. <br />
**Post-conditions:** The player will be able to play a new game and save/load a game. <br />
**Normal Flow:** 

1. The player enters an user name(email address) into the user name field. <br />
2. The player enters a password into the password field. <br />
3. The player clicks the login button. <br />

**Alternative Flow:** Invalid Email address / Password

The player enters an invalid email and/or password, the system displays an error message. The player can choose to either return to the login screen(OK button) or go onto forgot password option.
***
[Back to Top](https://github.com/afr741/CS4770/wiki/Software-Requirements#1-project-description)

#### III. Login(Forgot password)

**Description:** A player wants to login, but cannot remember password and wants to find out. <br />
**Actor(s):** Registered player, Registration System(Database) <br />
**Triggers:** The player indicates that he/she wants to reset password that he/she can’t remember. <br />
**Preconditions:** The player has forgotten password for login and has clicked the forgot password button to find out. <br />
**Postconditions:** The player has now reset the password and is now able to login. <br />
**Normal Flow:**

1. The player enters email that he/she used to register.
2. If the email is verified/correct, the player enters a new password to reset.
3. The player enters the new password again to confirm if they match.
4. The player clicks the OK button.

**Alternative Flow:**

1. The player may forget the email used to register.
2. The player enters wrong password to match.
***
[Back to Top](https://github.com/afr741/CS4770/wiki/Software-Requirements#1-project-description)

#### IV. Login(Offline/Guest mode)

**Description:** A player can play/try a game without login/registration <br />
**Actor(s):** Non-registered player <br />
**Triggers:** The player indicates that he/she wants to play/try the game without registration. <br />
**Preconditions:** The player has selected offline/guest mode to play/try the game. <br />
**Postconditions:** The player would be able to play/try the game just like a registered player does. <br />
**Normal Flow:**

1. The player clicks offline/guest mode on the login screen.
2. The player can either choose to play a new game or level editor.

**Alternative Flow:** 

The player can register and play the game if the player prefers to save/load games from his/her profile.
***
[Back to Top](https://github.com/afr741/CS4770/wiki/Software-Requirements#1-project-description)

#### V. Game menu(Start a new game)
**Description:** A player moves the cursor of the “starts a new game” and clicks it.The system displays the progress loading bar indicating that it is loading the initial Level. <br />
**Actor(s):** Registered Player, Non-registered Player, Game system. <br />
**Triggers:** The player wants to start a new game. <br />
**Preconditions:** The player has either logged in online or offline mode. <br />
**Postconditions:** The progress loading bar appears.Game system loads the initial Level. Player starts playing from the initial Level. <br />
**Normal Flow:**

1. The player will indicate that he wants to start a new game. 
2. The system will load the default Level.   
3. The player starts controlling his character and progress through the level.

**Alternative Flow:** NONE
***
[Back to Top](https://github.com/afr741/CS4770/wiki/Software-Requirements#1-project-description)

#### VI. Playing a Level

**Description:** The player controls a game character using the keyboard keys. The player will have to move character to the left or right to progress through the level. <br />
**Actor(s):** Registered Players, Non-registered Players, Game system <br />
**Triggers:** The user intends to progress through the level. <br />
**Preconditions:** The user knows how to control the game character. <br />
**Post conditions:** none <br />
**Normal Flow:**

1. A player will begin with a standard weapon.
2. The player will progress through the level by moving to the right.
3. The player will encounter some obstacles that he will overcome(jump over), as well as enemies trying to prevent him from progressing.
4. The player will pick up items throughout the level, providing him with extra utility.
5. The player will shoot all the enemy units and the Level Boss, eventually they will be destroyed.
6. After killing the Level Boss the player will be taken to Level selection menu where he can either proceed to another Level or exit the game.

**Alternative Flow:**
1. The player dies.
2. The system reboots the Level.
3. The player starts from the beginning of the Level.
***
[Back to Top](https://github.com/afr741/CS4770/wiki/Software-Requirements#1-project-description)

#### VII. Overcoming slippery tiles.

**Description:** Some of the Level contain slippery tiles. When the player steps on them, he gains some extra movement speed. The player needs to move to opposite direction in order to slow down. <br />
**Actor(s):**  Registered Players, Non-registered Players, Game system. <br />
**Triggers:** The player presses on "move left" button. <br />
**Preconditions:** The player moves to the opposite direction. <br />
**Post conditions:** The player slows down. <br />
**Normal Flow:**

1. The player steps on slippery tiles and moves in a right direction.
2. The game system increases player's movement speed.
3. The player presses on "move left" button.
4. The game system decreases player's movement speed.

**Alternative Flow:** 

1. The player dies.
2. the current Level restarts.
***
[Back to Top](https://github.com/afr741/CS4770/wiki/Software-Requirements#1-project-description)

#### IIX. Picking up the items.

**Description:** The player is able to pick up certain objects(items) in the game. Every object has a unique property(healing, extra weapon). The player needs to collide with these objects in order to use their properties. <br />
**Actor(s):**  Registered Players, Non-registered Players, Game system <br />
**Triggers:** The player collides with a certain item. <br />
**Preconditions:**

1. The player detects an item. 
2. The player collides with an item.

**Post conditions:**

1. The system removes the item.
2. Depending on what item has been picked up, the player's stats will change.

**Normal Flow:**
1. The player detects the item.
2. The player collides with an item.
3. The game system changes player's stats based on what item is picked.
4. The player moves to the next event.

**Alternative Flow:**

1. The player does not collide with an item.
2. The player will jump over the item and move away from it.
***
[Back to Top](https://github.com/afr741/CS4770/wiki/Software-Requirements#1-project-description)

#### IX. Overcoming the holes.

**Description:** In each level, there will be some gaps between the tiles.The player jumps over these holes. If the player falls into them, the game restarts the Level. <br />
**Actor(s):**  Registered Players, Non-registered Players, Game system. <br />
**Triggers:** The player presses "jump" button and either "move left" or " move right" button. <br />
**Preconditions:**

1. The player is at a certain distance from the hole.
2. the player  clicks 'jump" and "move left/right" button in a sequence or at the same time.

**Postconditions:** The player lands on the next tile. <br />
**Normal Flow:**

1. The player moves closer to the hole. 
2. The player presses The player presses "jump" button and either "move left" or " move right" button.
3. The player lands on the other side of the gap.
4. The player moves to the next event.

**Alternative Flow:** 
1. The player is too far from the hole.
2. The player falls into the hole.
3. The player dies.
4. The game over message box appears.
5. The game system restarts the current Level.
***
[Back to Top](https://github.com/afr741/CS4770/wiki/Software-Requirements#1-project-description)

#### X. Switching guns.

**Description:** Using the default button, the player will switch from the Standard Rifle, to another item that was picked up earlier. <br />
**Actors:** Registered Players, Non-registered Players, Game system. <br />
**Triggers:** The player clicks on the assigned keyboard key. <br />
**Preconditions:**

1. The player needs to defeat the level 1 Boss.
2. The player needs to pick up the dropped item.

**Post conditions:** The player's inventory indicates what gun is currently in use. <br />
**Normal Flow:**

1. The player clicks in "switch weapon" button.
2. The currently equipped weapon is replaced by another one.
3. The player's inventory indicates what weapon is currently in use.

**Alternative Flow:**
1. The player has not defeated Level 1 Boss.
***
[Back to Top](https://github.com/afr741/CS4770/wiki/Software-Requirements#1-project-description)

#### XI. Killing the enemy units
**Description:** Using a default "Shoot" a player will shoot using a currently equiped weapon. The weapon will shoot projectiles which will deal a certain amount of damage, which is based on what type of weapon is equiped. After dealing a certain amount of damaged to the enemy unit, the enemy unit will explode/fade away, which means that it has been killed. <br />
**Actor(s):**  Registered Players, Non-registered Players, Game system, Enemy AI <br />
**Triggers:** The Enemy unit shows up. <br />
**Preconditions:** The Enemy unit needs to be in a visible area. The user needs to deal a certain amount of damage by shooting the currently equipped weapon. The player should stay alive. <br />
**Post conditions:** The Enemy unit fades away/explodes. The player moves forward. <br />
**Normal Flow:**

1. The player detects the enemy unit. 
2. The player starts shooting projectiles using the default "shoot" button.
3. The projectiles collide with enemy unit, each projectile deal a certain amount of damage value.
4. The player deals the damage equal to the amount of Enemy unit's Health Points.
5. The Enemy unit fades away/explodes.
6. The player moves forward to the next event.

**Alternative Flow:**

1. The enemy AI deals damage to the player.
2. The player's Health Points reach 0 before the Enemy AI's HP.
3. The system displays the game over message box appears.
4. The system reboots the The Level.
5. The player starts playing from the beginning of the current level. 
***
[Back to Top](https://github.com/afr741/CS4770/wiki/Software-Requirements#1-project-description)

#### XII. Beating a Level 
**Description:** The system saves the game progress when the player beats the Level boss. <br />
**Actor(s):** Registered Players, Non-registered Players, Game system. <br />
**Triggers:** The Player beats the boss. <br />
**Preconditions:** The player managed to beat the boss. <br />
**Post-conditions:** Once the player inflicts enough damage to the Boss, the Boss will explode, this will indicate that The player managed to beat a Level. The player will have an option to exit or continue to the next Level. <br />
**Normal Flow:**

1. The player encounters a final boss of the current level. 
2. The player kills the final boss.
3. The system displays a notification box, which “Level completed” message.
4. The Player plays a different level. 

**Alternative Flow:** none.
***
[Back to Top](https://github.com/afr741/CS4770/wiki/Software-Requirements#1-project-description)

#### XIII. Moving to the next Level

**Description:** Displays a screen that allows the player to choose another level. <br />
**Actor(s):** Registered player, Non-registered player, Game system. <br />
**Triggers:** The Player beats the boss/ Player decides to play a different level <br />
**Preconditions:** The Players managed to beat the boss. <br />
**Post-conditions:** The Game lets the user play the selected level. <br />
**Normal Flow:** The player starts controlling his character and progress through the level. <br />
**Alternative Flow:** User goes to the main Menu.
***
[Back to Top](https://github.com/afr741/CS4770/wiki/Software-Requirements#1-project-description)

#### XIV. Game menu(options)

**Description:** The user decides to change the in-game settings using OPTIONS. The user moves the cursor over the OPTIONS and clicks it. The system will display 4 options: Sound, Difficulty Level, Controls, Go Back. The user then selects one of the four options. <br />
**Actor(s):** Registered Player, Non-Registered Player, Game System. <br />
**Triggers:**

1. The Player wants to Mute the Audio
2. The Player wants to change the controls.
3. The Player wants to increase/decrease the difficulty.
4. The Player wants to return to the MAIN MENU.

**Preconditions:** The user must be in the game menu first. <br />
**Post-conditions:** The system will display 4 items in the OPTIONS menu. <br />
**Normal Flow:**

1. The user will move cursor over the OPTIONS and click it.
2. The system will load OPTIONS menu containing 4 options: Sounds, Difficulty, Controls, Back.
3. The user will select one of four options.
4. System loads additional menu based on what option user selected.

**Alternative Flow:** none
***
[Back to Top](https://github.com/afr741/CS4770/wiki/Software-Requirements#1-project-description)

#### XV. Game menu(options) > Sound

**Description:** User decides to mute or unmute the game. Clicking on SOUND prompts system to open another menu where user can toggle in-game music and sound effects. <br />
**Actor(s):** Registered player, Non-registered player, Game system. <br />
**Triggers:** The user indicates that he/she wants to change the sound settings. <br />
**Preconditions:** none <br />
**Post-conditions:** The user will toggle one of the sound menu options. <br />
**Normal Flow:**

1. The user will indicate that he/she wants to change the sound settings by clicking the SOUNDS. 
2. The system will present the toggle button.
3. The user will toggle the button the way he/she wants.
4. The system will apply the changes.
5. The user will click on BACK button
6. The system will exit the current menu.

**Alternative Flow:** none
***
[Back to Top](https://github.com/afr741/CS4770/wiki/Software-Requirements#1-project-description)

#### XVI. Game menu(options) > Difficulty

**Description:** User decides to change the difficulty level of the game. Clicking on the DIFFICULTY prompts the system to open another menu where user can choose the difficulty level by clicking on one of the items on the menu list. <br />
**Actor(s):** Registered player, Non-registered player, Game system. <br />
Triggers: The user indicates that he/she intends to change the difficulty. <br />
**Preconditions:** none <br />
**Post-conditions:** 

1. The system will highlight chosen level of difficulty. 
2. The system will apply changes to the Levels. 
3. The system will increase health and damage value of Level minions and bosses will be increased.

**Normal Flow:** 

1. The user will click on the DIFFICULTY button.
2. The system will present another menu with options to choose the difficulty level.
3. The user will choose the difficulty level and click on it.
4. The system will apply changes to the Levels.
5. The user will click on BACK button.
6. System will exit the current menu.

**Alternative Flow:** none
***
[Back to Top](https://github.com/afr741/CS4770/wiki/Software-Requirements#1-project-description)

#### XVII. Game menu(options) > Controls

**Description:** User decides to change the Control buttons. Clicking on the CONTROLS prompts system to open another menu where user will adjust the Control Buttons by mouse-clicking on one of the default buttons and clicking on the preferred keyboard key. <br />
**Actor(s):** Registered player, Non-registered player, Game system. <br />
**Triggers:** The user indicates that he/she wants to change/view the Control Buttons. <br />
**Preconditions:** none <br />
**Post-conditions:**

1. The system will apply changes the game.
2. The system will present a keyboard key name assigned to each control button.

**Normal Flow:**  

1. The user will click on Controls. 
2. The system will present the default Control buttons.
3. The user will click on a default Control button.
4. The system will recognize the click and will await an input from the user.
5. The user will choose the preferred keyboard key and click on it.
6. The system will accept the clicked keyboard key as an input.
7. The system will present the input as a new control button.

**Alternative Flow:** 

1. The user selects a wrong keyboard key.
2. The user follows the iterates through the steps in the Normal Flow until the desired keyboard key is selected
***
[Back to Top](https://github.com/afr741/CS4770/wiki/Software-Requirements#1-project-description)

#### XVIII. Game menu(options) > Back

**Description:** The user selects the BACK to return to the previous menu. <br />
**Actor(s):** Registered player, Non-registered player, Game system. <br />
**Triggers:** The user indicates that he/s he intends to return the previous menu. <br />
**Preconditions:** The user is in the OPTIONS. <br />
**Postconditions:** The system will display the MAIN MENU. <br />
**Normal Flow:** 

1. The user will click on BACK.
2. The system will present the MAIN MENU.

**Alternative Flow:** none
***
[Back to Top](https://github.com/afr741/CS4770/wiki/Software-Requirements#1-project-description)

#### XIX. Level Editor Menu
**Description:** Level editor use case is to allow registered player to be able to edit an existing level, create a new level or play a level. In particular, editing or modifying a level can be accomplished by adding obstacles, replacing enemy, adding more enemy, replacing a character. <br />
**Actor(s):** Registered player will be able to make modifications to the level. <br />
**Triggers:** There are options left to the registered player to choose editing an existing level or creating a new level. <br />
**Preconditions: ** The player must have an existing account in order to enter the level editor main menu. <br />
**Post-conditions:** Creating a new level has been accomplished, now the player is ready to play in the new created level or the new edited level. <br />
**Normal Flow:**

Once the player is logged into his/her account, then level editor will be accessible for the user without any issue.

**Alternative Flow:**

The player may not be interested in editing levels, so he may want to play existing game levels.
***
[Back to Top](https://github.com/afr741/CS4770/wiki/Software-Requirements#1-project-description)

#### XX. Level Editor Menu(Create a level)
**Description:** Create a level use case is to permit the registered player to be able to create a new level, and that includes adding obstacles, replacing enemy, adding more enemy , replacing a character. <br />
**Actor(s):** Registered player will be able to edit a level. <br />
**Triggers:** Creating a new game option should be viewed once the user clicks on level editor option from the main menu. <br />
**Preconditions:**
	
1. The player must have an existing account in order to enter the level editor main menu. 
2. The player must be able to identify the level characters in order to be familiar with each of the character's role in the game for creating a new level.
 
**Post-conditions:** Creating a new level has been accomplished, now the player is ready to click on start play button to start playing the new created level. <br />

**Normal Flow:**

Once the registered player clicks on Create a new level ,then the player is able to start the process of creating a new level without any problems. 

**Alternative Flow:**

The player may not be interested in creating levels, so he may want to edit an  existing game level.
***
[Back to Top](https://github.com/afr741/CS4770/wiki/Software-Requirements#1-project-description)

#### XXI. Level Editor Menu(Edit an existing level)

**Description:** Edit an existing level use case is to permit the registered player to be able to edit an existing level, and that includes adding obstacles, replacing enemy, adding more enemy, replacing a character. <br /> 
**Actor(s):** Registered player will be able to edit a level. <br />
**Triggers:** Editing an existing level game option should be viewed once the user clicks on level editor option from the main menu. <br />
**Preconditions:**

1. The player must have an existing account in order to enter the level editor main menu. 
2. The player must be able to identify the level characters in order to be familiar with each of the character's role in the game for editing a level.

**Post-conditions:** Editing an existing level has been accomplished, now the player is ready to click on play level button to start playing the new edited level. <br />
**Normal Flow:**

Once the registered player clicks on edit a level ,then the player is able to start the process of editing an existing level without any problems. 

**Alternative Flow:**

The player may not be interested in editing levels, so he may want to create a new game level from the scratch.
***
[Back to Top](https://github.com/afr741/CS4770/wiki/Software-Requirements#1-project-description)

#### XXII. Level Editor Menu(Play Created/ Edited level)

**Description:** Play Created/ Edited level use case is to permit the registered player to be able to play edited or created level, in other words, After creating a new level or editing an existing level by the registered user, registered user can start the new modified level by clicking Play Created/ Edited level. <br />
**Actor(s):** Registered player will be able to edit and create a new level, so only registered user will be able to play a modified level game. <br />
**Triggers:** playing a new created or edited level  game option should be viewed once the user clicks on level editor option from the main menu. <br />
**Preconditions:**	

1. The player must have an existing account in order to enter the level editor main menu. 
2. The player must edit an existing level or create a new level for the game in order to play the edited level.
3. The player must be able to identify the level characters to be familiar with each of the character's role while playing the game.    

**Postconditions:** Registered user is in the mode of playing the preferred level. <br />
**Normal Flow:**

Once the registered player clicks on play a level ,then the player will be able to start playing the preferred level that has been created.

**Alternative Flow:**

The player may not be interested in playing modified or created new levels, so he may want to play an existing level game.
***
[Back to Top](https://github.com/afr741/CS4770/wiki/Software-Requirements#1-project-description)

#### XXIII. Load Game

**Description:** <br />
After the user has loaded up the game in their browser, they will go through the opening screens and then arrive at the main menu. In the main menu, the user will decides to load his previous progress so that he can continue from his last point played. The user uses the arrow keys to bring the cursor over the LOAD GAME option, then presses enter to select the option. The user will now see a list of previously saved game states. The user will use the arrow and enter keys to select their preferred save. Once the save is selected, the progress will load and the user will be taken to the level-select menu to continue progressing through the story. <br />
Alternatively, the user may choose to load the wrong save. In this case, the user will either realize their mistake and exit to the main menu, or keep playing anyway. Another alternate path is if the user accidentally deletes their saved progress in the LOAD GAME menu. <br />
**Triggers:** The user selects the LOAD GAME option within the main menu. <br />
**Preconditions:** There is previously saved data to be loaded. Otherwise, the LOAD GAME menu will be empty. <br /> 
**Post-conditions:** 

1. The selected save data will be correctly loaded.
2. The user will be taken to the correct level-select screen with the appropriate amount of progress still remaining from the last play through.

**Normal Flow:** 

1. The user will use the arrow and enter keys to select LOAD GAME option within the main menu.
2. The system will present the LOAD GAME menu, containing a list of previous save data with time and percentage of completion.
3. The user will select the preferred data and press enter.
4. The system will take the user to the level-select screen pertaining to the selected data.
5. The user will pick up where they left off and continue the game progression. 

**Alternate Flows:**

1. The user selects the wrong data.
2. The system presents the user with the level-select screen with the incorrect progress.
3. The user exits to the main menu,
4. The user enters LOAD GAME and selects correct data this time.
***
[Back to Top](https://github.com/afr741/CS4770/wiki/Software-Requirements#1-project-description)

#### XXIV. Selecting a Level

**Description:** <br />
After the user has loaded up the game in their browser, they will go through the opening screens and then arrive at the main menu. In the main menu, the user will decides to load his previous progress or begin a new game. The system will then present the user with the level-select screen, where the user must choose a level and progress through it. Once a level is completed, that level becomes unselectable in the level-select menu and the user must choose from the remaining levels. <br />
Alternatively, the user may choose a level and decide they do not want to play it. Or, the user will attempt to select a previously beaten level. <br />
**Triggers:** The user selects the NEW GAME or loads a previous save. <br />
**Preconditions:** Saved data is loaded, or a new game is initiated. <br />
**Post-conditions:** 

1. The selected level will load correctly.
2. The system will take the user to the level and the gameplay will begin. 

**Normal Flow:** 

1. The user will use the arrow and enter keys to select the desired level within the level-select menu.
2. The system will load into the appropriate level.
3. The user will begin playing through the level normally.
4. The user completes the level.
5. The system marks the level as completed in the level-select menu, rendering it unselectable to the user. . 

**Alternate Flows:** 
1. The user selects the wrong level.
2. The system presents the chosen level..
3. The user exits to the level-select menu,
4. The user chooses the correct level and begins gameplay.
***
[Back to Top](https://github.com/afr741/CS4770/wiki/Software-Requirements#1-project-description)

#### XXV. Overcoming spikes.

**Description:** Each Level contains tiles with spikes. The player will have to jump over these tiles. If the player falls on them or collides with them, the damage will be taken, and the player's Health Points will decrease. <br />
**Actor(s):** The Game system, The player  <br />
**Triggers:** The player presses "jump" button and either "move left" or " move right" button. <br />
**Preconditions:** 

1. The player is at a certain distance from the tile with spikes.
2. the player  clicks 'jump" and "move left/right" button in a sequence or at the same time.

**Post conditions:** The player lands on the next tile. <br />
**Normal Flow:**

1. The player moves closer to the tile with spikes. 
2. The player presses The player presses "jump" button and either "move left" or " move right" button.
3. The player lands on the tile next to spikes.
4. The player moves to the next event.

**Alternative Flow:**
1. The player walks over the tile with spikes.
2. The player stands on a tile with spikes.
3. The player takes damage until his Health Points reach zero.
4. The player dies.
5. The game over message box appears.
6. The game system restarts the current Level.
***
[Back to Top](https://github.com/afr741/CS4770/wiki/Software-Requirements#1-project-description)

####  XXVI. Overcoming the moving platforms.
**Description:** Some of the Levels contain moving platforms. These platforms are used for transporting a player over wide holes. The player will jump from one moving platform to another. If the player falls into a gap between these platforms, the level restarts. <br />
**Actor(s):** The Game System, The player. <br />
**Triggers:** The player presses "jump" button and either "move left" or " move right" button. <br />
**Preconditions:** 

1. The player is at a certain distance from the tile with spikes.
2. the player  clicks 'jump" and "move left/right" button in a sequence or at the same time.

**Postconditions:** The player lands on the next moving platform or the edge of the closest tile.

**Normal Flow:**

1. The player moves closer to the edge of the tile closest to the moving platform.
2. The player presses The player presses "jump" button and either "move left" or " move right" button.
3. The player lands on the moving platform.
4. The player presses The player presses "jump" button and either "move left" or " move right" button.
5. The player lands on the other side of the gap.
6. The player moves to the next event.

**Alternative Flow:**
1. The player falls into the gap between the moving platforms.
2. The Game systems shows the Game Over message box.
3. The Game system restarts the current Level.
***

[Back to Top](https://github.com/afr741/CS4770/wiki/Software-Requirements#1-project-description)