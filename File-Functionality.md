#What is the functionality of each file?

**AIHardPlayer:**

**AiMediumPlayer:**

**AiOption:**

**AiPlayer:**

**AttackResult:**
The Attack Result class gives the result after a shot has been made. It defines where a shot was made (location) and the result of the attack (hit, miss, destroyed) 

**BattleShipsGame:**
The Battleships Game Class defines how many players there are and adds them, if all ships have been placed in the deployment phase, who’s  turn it is (who is shooting and swapping between players turn) and if checking if the player has been destroyed 

**DeploymentController:**
The deployment controller class handles the player’s actions and user input during the ship deployment phase.

**Direction:**
The direction class defines what direction each ship can be oriented. 

**DiscoveryController:**
The discovery controller class handles the player’s actions and drawing during the discovery (attacking) phase.

**EndingGameController:**
The ending game controller class handles the interactions of the end of the game.

**GameController:**
The game controller class controls the game as a whole.
The following occurs within the class:
* Game startup
* Management of user input
* Displays current state of game
* Resets game
* Listens for game changes and redraws.

**GameLogic:**
The game logic class is the main loop of the program and handles resource loading and discarding.

**GameResources:**
The game resources class manages the loading of data. I.e. images, fonts, sounds.

**GameState:**
The game state class holds and enumerator of the various game states. It is called by the main loop to decide what needs to be drawn.

**HighScoreController:**
The High Score Controller class controls the high score table of the game. It handles loading previous scores as well as updating the table with new scores.

**ISeaGrid:**
The I Sea Grid class defines the read only interface of a grid which is what each player can see on the grid showing also where they can attack on their opponent’s grid.

**MenuController:**
The Menu Controller class handles the drawing and interactions with the main menu, game menu and settings menu.

**Player:**

**ResultOfAttack:**
The Result of Attack class defines the names of each result after an attack e.g. Hit or Miss

**SeaGrid:**

**SeaGridAdapter:**

**Ship:**
The Ship Class define and stores all properties about each ship. Within the class it defines and stores:
* Ship Name
* Size of the ship
* Hits Taken (alive or destroyed)
* Location (row and column)
* Direction the ship is facing


**ShipName:**
The Ship Name class defines each of the ships names assigning them to an integer value relating to the size of each battleship

**Tile:**

**TileView:** 
The Tile View class defines the values of each individual tile on the battlefield

**UtilityFunctions:**
The Utility Functions class checks the position of the mouse during gameplay and decides what cell is clicked.


