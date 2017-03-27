#What is the functionality of each file?

**AIHardPlayer:**

**AiMediumPlayer:**

**AiOption:**

**AiPlayer:**

**AttackResult T:**

**BattleShipsGame T:**

**DeploymentController:**
The deployment controller class handles the player’s actions and user input during the ship deployment phase.

**Direction T:**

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

**ISeaGrid T:**

**MenuController:**
The Menu Controller class handles the drawing and interactions with the main menu, game menu and settings menu.

**Player:**

**ResultOfAttack T:**

**SeaGrid:**

**SeaGridAdapter:**

**Ship T:**

**ShipName T:**

**Tile:**

**TileView T:**

**UtilityFunctions:**
The Utility Functions class checks the position of the mouse during gameplay and decides what cell is clicked.


