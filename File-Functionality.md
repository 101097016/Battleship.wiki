#What is the functionality of each file?

**AIHardPlayer:**
This is a type of AiPlayer, it acts in a more intelligent way than other AiPlayers. Can track the current state of its attack and identify when it has found multiple ships. 

**AiMediumPlayer:**
This is a type of AiPlayer, it tracks shots fired and if a fired shot hits a target it attempts to choose future shots in line with the hit.

**AiOption:**
The AiOption is an enumeration which records the difficulty of an AiPlayer.

**AiPlayer:**
The AiPlayer is a type of player, it handles initially positioning ships and provides the functionality to create coordinates which is used by is child classes. Provides the functionality to know where the last shot that hit was. Can find if two locations are the same or not. Generates valid target locations.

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
The Player keeps track of the current state of the game, storing and manipulating SeaGrids for both itself and the its enemy. It also tracks the number of shots it has fired, hit and missed. 

**ResultOfAttack:**
The Result of Attack class defines the names of each result after an attack e.g. Hit or Miss

**SeaGrid:**
The SeaGrid encapsulates the locations of deployed ships as well as reading, storing and sharing meta data about the ships. It provides functionality for adding ships to the environment and moving ships about the environment. It also allows for fired shots to be flagged as a hit or a miss.

**SeaGridAdapter:**
The SeaGridAdapter allows for the masking of ships locations in the enemy SeaGrid (see Player). It does this by allowing for ship tiles to be changed to sea tiles. It also allows for communication through itself to an underlying SeaGrid while leaving it hidden.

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
The Tile class encapsulates the idea of being a location on a grid. It retains descriptors of itself such as whether it is occupied by a ship and whether or not it has been shot. The major functionality of this class is in handling access to its descriptors and alerting the application if an action has failed.

**TileView:** 
The Tile View class defines the values of each individual tile on the battlefield

**UtilityFunctions:**
The Utility Functions class checks the position of the mouse during gameplay and decides what cell is clicked.


