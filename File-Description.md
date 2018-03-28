1. battleships/src:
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

2. battleships/Resources/animations
* splash.txt: contains the splash and explosion animation.
* startup.txt: contains the SwinGame splash screen.

3. battleships/Resources/images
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

4.battleships/Resources/sounds
* SwinGameStart.ogg
* SwinGameStart.wav
* error.wav
* hit.wav
* horrordrone.mp3
* lose.wav
* sink.wav
* watershot.wav
* winner.wav