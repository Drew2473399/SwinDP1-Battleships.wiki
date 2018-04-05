# 1. battleships/src:
* DeploymentController.vb: The DeploymentController controls the players actions during the deployment phase.
* DiscoveryController.vb: The battle phase is handled by the DiscoveryController. Handles input during the discovery phase of the game.
* EndingGameController.vb: The EndingGameController is responsible for managing the interactions at the end of a game and draws the end of the game screen shows the win/lose state.
* GameController.vb: the GameController is responsible for controlling the game, managing user input, and displaying the current state of the game.
* GameLogic.vb: Opens a new Graphics Window, Load Resources, Game Loop, Free Resources and Close Audio.
* GameResources.vb: The Resources Class stores all of the Games Media Resources, such as Images, Fonts Sounds, Music.
* GameState.vb: the GameStates represent the state of the Battleships game play. This is used to control the actions and view displayed to the player.
* HighScoreController.vb: Controls displaying and collecting high score data.
* MenuController.vb: The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu.
* UtilityFunctions.vb: This includes a number of utility methods for drawing and interacting with the Mouse.

# 2. battleships/src/Model:

* AIHardPlayer.vb: AIHardPlayer is a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destoy all around tiles that have been hit.
* AIMediumPlayer.vb: The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship.
* AIOption.vb: The different AI levels.
* AIPlayer.vb: The AIPlayer is a type of player. It can readomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles.
* AttackResult.vb: AttackResult gives the result after a shot has been made.
* BattleShipsGame.vb: The BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players are destroyed.
* Direction.vb: The direction the ship can be oriented.
* ISeaGrid.vb: The ISeaGrid defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.
* Player.vb: Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are detroyed. A Player can also attach.
* ResultOfAttack.vb: The result of an attack.
* SeaGrid.vb: The SeaGrid is the grid upon which the ships are deployed.
* SeaGridAdapter.vb: The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.
* Ship.vb: A Ship has all the details about itself. For example the shipname, size, number of hits taken and the location. Its able to add tiles, remove, hits taken and if its deployed and destroyed.
* ShipName.vb: The names of all of the ships in the gam.
* Tile.vb: Tile knows its location on the grid, if it is a ship and if it has been shot before
* TileView.vb: The values that are visable for a given tile.


# 3. battleships/Resources/animations
* splash.txt: contains the splash and explosion animation.
* startup.txt: contains the SwinGame splash screen.

# 4. battleships/Resources/images
* FileDialog_Active.png
* FileDialog_Background.png
* FileDialog_Inactive.png
* FileDialog_Scroll.png
* FileDialog_ScrollSmall.png
* SplashBack.png
* SwinGameAni.jpg
* SwinGameAni.png
* Swinburne.jpg
* deploy.jpg
* deploy_button_hl.png
* deploy_dir_button_horiz.png
* deploy_dir_button_vert.png
* deploy_play_button.png
* deploy_randomize_button.png
* discover.jpg
* explosion.png
* fdFile.png
* fdFolder.png
* loader_empty.png
* loader_full.png
* main_page.jpg
* ship_deploy_horiz_1.png
* ship_deploy_horiz_2.png
* ship_deploy_horiz_3.png
* ship_deploy_horiz_4.png
* ship_deploy_horiz_5.png
* ship_deploy_vert_1.png
* ship_deploy_vert_2.png
* ship_deploy_vert_3.png
* ship_deploy_vert_4.png
* ship_deploy_vert_5.png
* splash.png

# 5.battleships/Resources/sounds
* SwinGameStart.ogg
* SwinGameStart.wav
* error.wav
* hit.wav
* horrordrone.mp3
* lose.wav
* sink.wav
* watershot.wav
* winner.wav
