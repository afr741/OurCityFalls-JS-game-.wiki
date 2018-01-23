## 1. Project Description
**1.1.** Team members:
* **Jesse Alexander**
* **Kyung Kook Son**
* **Anushervon Faridunovich Rakhmatov**
* **Tha’er Shakhshir.**
* **Shreya Biswa**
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
***

## 2. Product Perspective

**2.1.** User Interface between the user and the system contains: New Game, Load Game, Level Editor, Options (with Audio, Controls, Difficulty), Quit Game. Within Audio there will be options to turn off music and sound effects. Within Controls there will be the option to change input controls (for example, the player wants to use WASD for movement instead). In the Difficulty menu there will be the option to choose from 3 different difficulties: Easy, Medium, Hard. <br />
Screen resolution: 1366x768 (since it is the most common resolution of a computer screen)
***

**2.2.** Keyboard and mouse
***

**2.3.** Any OS that can run a web browser(Chrome, Safari, Firefox, etc.).
***

**2.4.** This project supports most web browsers.
***

**2.5.** Half of the available RAM space (at least 1 GB).
***

## 3. Use Cases
#### I. User Login(Create account)

Description : A player wants to create a new account.
Actor(s): Non-registered player, Registration System(Database)
Triggers: The player indicates that he/she wants to create/register an account.
Preconditions: Player has selected the menu to create an account.
Postconditions: The player is now able to log into the system. Log in screen will be shown to prompt to the player.
Normal Flow: This use case starts when a player wishes to log into the game.
The player enters an email address and click the validate button whether to check the email address can be used.
The player enters a password.
The system validates the entered email address and password and logs the player’s into the system.
Alternative Flow: Invalid Email address / Password 
The player enters an invalid email and/or password, the system displays an error message. The actor can choose to either return to the beginning of the Normal Flow or cancel the login, at which point the use case ends.
	
#### II. User Login(Login)
Description: A player wants to login into the system.
Actor(s): Registered player, Registration System(Database)
Triggers: The player indicates that he/she wants to login.
Preconditions: Player
Postconditions: 
Normal Flow: 
Assd
Asd

Alternative Flow: 
Title: User Login(Forgot password)
Description: A player wants to login, but cannot remember password and wants to find out.
Actor(s): Registered player, Registration System(Database)
Triggers:
Preconditions:
Postconditions:
Normal Flow:
Alternative Flow:

### Title: User Login(Offline/Guest mode)
Description:
Actor(s): Non-registered player, Registration System(Database)
Triggers:
Preconditions:
Postconditions:
Normal Flow:
Alternative Flow:
Title: User game menu(Start a new game)
Description: A player moves the cursor of the “starts a new game” and clicks it.The system displays the progress loading bar indicating that it is loading the initial Level.
Actor(s): Registered Player, Non-registered Player, Game system
Triggers: The player wants to start a new game.
Preconditions: The player has either logged in online or offline mode.
Postconditions: The progress loading bar appears.Game system loads the initial Level. Player starts playing from the initial Level. 
Normal Flow: 
The player will indicate that he wants to start a new game. 
The system will load the default Level.   
The player starts controlling his character and progress through the level.
Alternative Flow: NONE
 ### Title: User game menu(options)
Description: The user decides to change the in-game settings using OPTIONS. The user moves the cursor over the OPTIONS and clicks it. The system will display 4 options: Sound, Difficulty Level, Controls, Go Back. The user then selects one of the four options. 
Actor(s): Registered Player, Non-Registered Player, Game System.
Triggers: 
The Player wants to Mute the Audio
The Player wants to change the controls.
The Player wants to increase/decrease the difficulty.
The Player wants to return to the MAIN MENU.
Preconditions: The user must be in the game menu first.
Postconditions: The system will display 4 items in the OPTIONS menu. 
Normal Flow: 
The user will move cursor over the OPTIONS and click it.
The system will load OPTIONS menu containing 4 options: Sounds, Difficulty, Controls, Back.
The user will select one of four options.
System loads additional menu based on what option user selected.a
Alternative Flow:none????.
Title: User game menu(options) > Sound
Description: User decides to mute or unmute the game. Clicking on SOUND prompts system to open another menu where user can toggle in-game music and sound effects.
Actor(s): Registered player, Non-registered player, Game system.
Triggers: The user indicates that he/she wants to change the sound settings.
Preconditions: none.
 Postconditions: The user will toggle one of the sound menu options.
Normal Flow:
 The user will indicate that he/she wants to change the sound settings by clicking the SOUNDS. 
The system will present the toggle button.
The user will toggle the button the way he/she wants.
The system will apply the changes.
The user will click on BACK button
The system will exit the current menu.
Alternative Flow: none
Title: User game menu(options) > Difficulty
Description: User decides to change the difficulty level of the game. Clicking on the DIFFICULTY prompts system to open another menu where user can choose the difficulty level by clicking on one of the items on the menu list.
Actor(s):Registered player, Non-registered player, Game system.
Triggers: The user indicates that he/she intends to change the difficulty.
Preconditions: none
 Postconditions: 
 The system will highlight chosen level of difficulty. 
The system will apply changes to the Levels. 
The system will increase health and damage value of Level minions and bosses will be increased.
Normal Flow: 
The user will click on the DIFFICULTY button.
The system will present another menu with options to choose the difficulty level.
The user will choose the difficulty level and click on it.
The system will apply changes to the Levels.
The user will click on BACK button.
System will exit the current menu.
Alternative Flow: none
Title: User game menu(options) > Controls
Description: User decides to change the Control buttons. Clicking on the CONTROLS prompts system to open another menu where user will adjust the Control Buttons by mouse-clicking on one of the default buttons and clicking on the prefered keyboard key.
Actor(s): Registered player, Non-registered player, Game system.
Triggers: The user indicates that he/she wants to change/view the Control Buttons.
Preconditions: none
 Postconditions:
The system will apply changes the game.
The system will present a keyboard key name assigned to each control button.
Normal Flow:  
The user will click on Controls. 
The system will present the default Control buttons.
The user will click on a default Control button.
The system will recognize the click and will await an input from the user.
The user will choose the prefered keyboard key and click on it.
The system will accept the clicked keyboard key as an input.
The system will present the input as a new control button.
Alternative Flow: 
The user selects a wrong keyboard key.
The user follows the iterates through the steps in the Normal Flow until the desired keyboard key is selected
Title: User game menu(options) > Back
Description: The user selects the BACK to return to the previous menu.
Actor(s): Registered player, Non-registered player, Game system.
Triggers: The user indicates that he/s he intends to return the previous menu.
Preconditions: 
The user is in the OPTIONS.
 Postconditions: 
The system will display the MAIN MENU.
Normal Flow: 
The user will click on BACK.
The system will present the MAIN MENU.
Alternative Flow: none
Level Editor Menu
Title: Launch Level Editor Menu
Use case Description: 
Level editor use case is to permit the player to modify the level by adding obstacles, replacing enemy, adding more enemy , replacing a player, and it is all done in the customized mode.
Actor(s): 
		Registered player will be able to make modifications to the level by clicking on 
		Level Editor.
Triggers: Based on the player decision whether if he wants to edit the level or not. If so, then the player should start by deciding what the should look so that the player’s level satisfactions are met.
Preconditions:	
The player should know how to play the game as well as play the existing game levels in order to identify each character's role in the game.
Postconditions:
Creating a new level has been accomplished, now the player is ready to play in the new created level.
Normal Flow (when nothing goes wrong):
The player will be able to edit the requested level by adding and replacing a new and existing characters.
Alternative Flow:
The player may not be interested in editing levels, so he may play existing game levels.
		
User Playing a Level
Description: User 
(English description of the events in the use case)
Actor(s)
Triggers
(action which causes system change in this case)
Preconditions & Postconditions
(system state before and after use case)
Normal Flow (when nothing goes wrong)
Alternative Flow
Use Case Name: Load Game
Actors:
User (with a previously saved game state to be loaded).
Use Case Description: After the user has loaded up the game in their browser, they will go through the opening screens and then arrive at the main menu. In the main menu, the user will decides to load his previous progress so that he can continue from his last point played. The user uses the arrow keys to bring the cursor over the LOAD GAME option, then presses enter to select the option. The user will now see a list of previously saved game states. The user will use the arrow and enter keys to select their preferred save. Once the save is selected, the progress will load and the user will be taken to the level-select menu to continue progressing through the story. 
Alternatively, the user may choose to load the wrong save. In this case, the user will either realize their mistake and exit to the main menu, or keep playing anyway. Another alternate path is if the user accidentally deletes their saved progress in the LOAD GAME menu. 
Triggers: 
The user selects the LOAD GAME option within the main menu.
Preconditions:
There is previously saved data to be loaded. Otherwise, the LOAD GAME menu will be empty. 
Post-conditions: 
The selected save data will be correctly loaded.
The user will be taken to the correct level-select screen with the appropriate amount of progress still remaining from the last playthrough.
Normal Flow: 
The user will use the arrow and enter keys to select LOAD GAME option within the main menu.
The system will present the LOAD GAME menu, containing a list of previous save data with time and percentage of completion.
The user will select the preferred data and press enter.
The system will take the user to the level-select screen pertaining to the selected data.
The user will pick up where they left off and continue the game progression. 
Alternate Flows: 
3A1. The user selects the wrong data.
3A2. The system presents the user with the level-select screen with the incorrect progress.
3A3. The user exits to the main menu,
3A4. The user enters LOAD GAME and selects correct data this time.
Use Case Name: Select Level
Actors:
User.
Use Case Description: After the user has loaded up the game in their browser, they will go through the opening screens and then arrive at the main menu. In the main menu, the user will decides to load his previous progress or begin a new game. The system will then present the user with the level-select screen, where the user must choose a level and progress through it. Once a level is completed, that level becomes unselectable in the level-select menu and the user must choose from the remaining levels. 
Alternatively, the user may choose a level and decide they do not want to play it. Or, the user will attempt to select a previously beaten level. 
Triggers: 
The user selects the NEW GAME or loads a previous save.
Preconditions:
Saved data is loaded, or a new game is initiated. 
Post-conditions: 
The selected level will load correctly.
The system will take the user to the level and the gameplay will begin. 
Normal Flow: 
The user will use the arrow and enter keys to select the desired level within the level-select menu.
The system will load into the appropriate level.
The user will begin playing through the level normally.
The user completes the level.
The system marks the level as completed in the level-select menu, rendering it unselectable to the user. . 
Alternate Flows: 
1A1. The user selects the wrong level.
1A2. The system presents the chosen level..
1A3. The user exits to the level-select menu,
1A4. The user chooses the correct level and begins gameplay.
   	
