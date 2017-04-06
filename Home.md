# **1) Functional issues**
* Two functional issues I had found in the game are HighScore function. I can see that player name in highscore's interface but I didn't type any player name in the game. I also can't place my ship accurately on grid.

***

# **2) Coding standards**
* Coding standards should be used for the projects is Visual Basic(VB).

***

# **3) Ideas and new features**
### Jude Wong
* Add a rotate function when placing ship on grid
* Add different function for each ship. For example, some ships can be attack with area attack.

### Hii Puong Hock
* Add more sound effects when ship is being destroyed, inform the player that his/her ship was destroyed.
* Insert more music theme and allow user to select their favorite music theme.

### Lau Yi Cheng
* Add a function that allows player to speedup the game.
* Add a function that allows player to save their game while the game isn't over yet, so that they can continue that saved game.
* Add a function that allows player to share their game result to the social media such as Facebook.

***

# **4) List of unused files**
* BattleShipGame.vb is unused because this file is implemented for two human players.

***

# **5) Check TODO, BUG or FIXME comments in the code base**
* There are not obvious TODO, BUF or FIXME comments in the code base. All the comments are describing the details of that particular statements.

***

# **6) List of all files**
1. DeploymentController.vb - The DeploymentController controls the players actions during the deployment phase.
2. DiscoveryController.vb - The battle phase is handled by the DiscoveryController.
3. EndingGameController.vb - The EndingGameController is responsible for managing the interactions at the end of a game.
4. GameController.vb - The GameController is responsible for controlling the game, managing user input and displaying the current state of the game.
5. GameLogic.vb - The GameLogic is responsible for playing music.
6. GameResources.vb - The GameResources is responsible to get all the src into the program.
7. GameState.vb - The GameStates represent the state of the Battleships game play. This is used to control the actions and view displayed to the player.
8. HighScoreController.vb - Controls displaying and collecting high score data.
9. MenuController.vb - The menu controller handles the drawing and the user interactions from the menus in the game. These include the main menu, game menu and the settings menu.
10. UntilityFunctions.vb - This includes a number of utility methods for drawing and interacting with The Mouse.
11. AIHardPlayer.vb - AIHardPlayer is a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destroy all around tiles that have been hit.
12. AIMediumPlayer.vb - The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship.
13. AIOption.vb - The different AI levels.
14. AIPlayer.vb - The AIPlayer is a type of player. It can randomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles.
15. AttackResult.vb - AttackResult.vb gives the result after a shot has been made.
16. BattleShipsGame.vb - The BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players are destroyed.
17. Direction.vb - The direction the ship can be oriented.
18. ISeaGrid.vb - The ISeaGrid defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.
19. Player.vb - Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships destroyed. A Player can also attach.
20. ResultOfAttack.vb - The result of an attack.
21. SeaGrid.vb - The Seagrid is the grid upon which the ships are deployed.
22. SeaGridAdapter.vb - The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea title instead of a ship title.
23. Ship.vb - A ship has all the details about itself. For example the shipname, size, number of hits taken and the location. Its able to ass tiles, remove, hits taken and if its deployed and destroyed.
24. ShipName.vb - The names of all of the ships in the game.
25. Tile.vb - Tile knows its location on the grid, if it is a ship and if it has been shot before.
26. TileView.vb - The values that are visible for a given tile.

***

# **7) Available tools to convert codes from VB to C#**
* Telerik Code Converter
* CodeTranslator: Code Translation From VB.NET < - > C# < - > TypeScript < - > Java

***