# Level Forms

## Introduction
This page documents the all level forms and how the player can interact with them.

## Table of Contents

1. [Level Forms Overview](#level-forms-overview)
2. [Key Components](#key-components)
3. [FrmLevelBase](#frmlevelbase)
4. [Saving and Loading](#saving-and-loading)
5. [Keyboard Controls](#keyboard-controls)
6. [Pause Menu](#pause-menu)
7. [Map](#map)
8. [Body Clean Up](#body-clean-up)
9. [FormWinScreen](#formwinscreen)
10. [FormLoseScreen](#formlosescreen)
11. [Losing and Winning Game](#losing-and-winning-game)
12. [Items](#items)
13. [Inventory](#inventory)
14. [Music](#inventory)


## Level Forms Overview

All level forms are Windows Forms applications that contain the the levels in the game. Levels contain the user's character, enemy characters, walls, doors, and items. All level forms are based on the `FrmLevelBase` class while individual levels will create their own doors, enemies, and items. `FrmLevelBase` handles user movements, collisions with walls, and collisions with enemies. The form initiates a battle between the player and the enemy when a collision occurs. 

## Key Components

### Player
- The `player` represents the main character controlled by the user.
- It can move in different directions controlled by the user and initiate battles with enemies.
- The player's `Character`, `Health`, `Location`, `Experience`, and `Level` are tracked.

### Enemies
- The form is initialized with three enemies: 
        `Ghost`, `HellHound`, `HellBeast`, `Rat`, `Slime`, `Crawly`, `miniBoss`, `Boss`
- Each enemy has a unique level and name.
- Their health and defeat status are tracked.

### Walls
- Each wall has a unique texture assigned to it according to its respective level theme.
- The form includes walls across the map that restrict character movements.
- The `walls` array contains the wall positions and colliders.
- Walls are initialized by `FrmLevelBase` instead of on a level-by-level basis as long as the walls are named sequentially of the form "picWall#" where # starts at 0 and increases with the amount of walls you have.

### Doors
- Doors take the user from one level to the next linked level.
- Doors are instantiated on a level-by-level basis instead of in `FrmLevelBase`.
- Some doors, such as the front door, do not allow the player to go through them until certain conditions are met.

### Items
- Each item in the game can be picked up by the user by walking into it.
- Items can be used in battle or in the player's inventory.
- Items are instantiated on a level-by-level basis, allowing the programmer to place any item where they want inside of a level.

## FrmLevelBase

To simplify level creation, the `FrmLevelBase` class was made. As the name suggests, `FrmLevelBase` serves as a base for all of the level forms in the game. As such, all level forms inherit from it instead of `Form`. `FrmLevelBase` contains all shared functions for the different level forms in the game such as movement; player, enemy, and item instantiation; saving and loading; character movement and collision; and body and item cleanup. It was created by taking all the functions in `FrmLevel` that existed from our first sprint and putting them here along with the variables that were needed for these functions to work. All `FrmLevel` instances that inherit from this form will need to pass their `player` object to this class as it is needed for many functions to work such as movement and collision. `FrmLevelBase` also includes the `Extensions` class which specifies variables player, enemy, and item images to be found based on which model is set on the object. This, in turn, allows for the correct images to be rendered in game. 

`FrmLevelBase` allowed for the creation of many different rooms very easily. `FrmLevel` went from being 300+ lines of code to just 76 by moving all of its functions into the base form. This allowed for much higher efficiency whenever I had to make new levels. Having all functions in the base form means that subsequent forms were able to inherit from it and use the functions without needing to have those functions inside of them, saving time and space from copying and pasting. While this base form is very useful, it did come with the downfall of that it took too long to implement, and it ate up a lot of time from this sprint.

Created by Michael Hebert.

## Saving and Loading

The program supports saving and loading game states using the 3 different save files in json format. When the `Save` button is pressed in the pause menu, the save menu appears. The save menu allows players to save to any of the 3 different save slots available. This information is then recalled when a load button is pressed. To load the game, players can press the load button on either the title screen, pause menu, or the lose screen. Here, players can choose which save slot they wish to load from. 

Saving and loading is accomplished by serializing the player character object into a json file with Newtonsoft.Json. The command `JsonConvert.SerializeObject()` is used for the purpose of saving. This file is then deserialized back into the player object for loading. To deserialize, the command `JsonConvert.DeserializeObject<Player>` is used. This is passed the generic type `Player` as that is the type of object that the json file contains. The game is also checks if a save slot file exists and disallows players from choosing a load slot with no save information. This logic is handled in `FormLoadMenu.cs`

This save and load functionality is superior to the first sprint's in several ways. Firstly, each value does not have to be chosen and saved individually. Instead, the whole player object, which stores all relevant info to load the game, is serialized into a json file. This then allows me to quickly get all this information by deserializing the file. This has many advantages over saving info to a txt file, namely, I don't have to pick and choose which data I want to save and mess with arrays. This saved a lot of time on myself as I'm now able to grab the player to save and get them back to where they were upon loading.

Created by Michael Hebert.

## Keyboard Controls

`FrmLevelBase` interacts with keyboard inputs from the user. The `keysPressed` List tracks which keys are being pressed down. This is done through the `BaseKeyDown` and `BaseKeyUp` functions. Whenever a key is pressed, it is added to `keysPressed`, and when it is released, it is removed from the list. It is implemented as shown below:
```        
private void BaseKeyUp(object sender, KeyEventArgs e)
{
    keysPressed.Remove(e.KeyCode);
    player.ResetMoveSpeed();
}
```
```
private void BaseKeyDown(object sender, KeyEventArgs e)
    {
    // keysPressed tracks all keys currently being held down
    if (!keysPressed.Contains(e.KeyCode))
        {
            keysPressed.Add(e.KeyCode);
        }
```



The following key inputs are supported by the `BaseKeyDown` method in `FrmLevelBase.cs`:
- **Movement Keys (Up Arrow, Down Arrow, Left Arrow, Right Arrow, W, A, S, D)**: Move the player's character. Orthogonal and Diagonal movement is supported. To move orthogonally, hold down 1 direction key. To move diagonally, hold down 2 movement keys simultaneously. For example, holding down "W" and "A" will move your character in the up-left diagonal direction. Implemented by Lawson Peters
- **I**: Open the inventory form by creating an instance of `FormInventory`. Contains the items of the player and an X button to close inventory.
- **Escape**: Opens `FormPauseMenu` and pauses the game. The PauseMenu Form contains buttons for `Exit`, `Resume`, `Restart`, `Save`, and `Load`. 
- **M**: Creates an instance of `FormMap`, which opens a map of the game showing what level the player is currently in and the rest of the levels.
```
Inventory Menu and Pause Menu instantiation for key inputs shown below:

            switch (e.KeyCode)
            {
                // Opens pause menu if Esc key is pressed.
                case Keys.Escape:
                    FormPauseMenu = new FormPauseMenu(this);
                    FormPauseMenu.Show();
                    break;
                // Opens inventory if I key is pressed.
                case Keys.I:
                    FormInventory = new FormInventory();
                    FormInventory.Show();
                    break;
                // Opens Map if M key is pressed.
                case Keys.M:
                    Map = new FormMap(player, LevelName);
                    Map.Show();
                    break;
            }
```


## Pause Menu

The Pause Menu can be accessed by pressing `Escape` on your keyboard, which will create an instance of `FormPauseMenu` and pause the game. The PauseMenu Form has the following features:


-  **Exit button**: Closes the program. 
```
Application.Exit();
```
-  **Resume button**: Closes the PauseMenu Form and un-pauses the game. 
```
Close();
```
-  **Restart button**: initializes a new `FrmLevel` object and restarts the game. 
```
Application.Restart();
```
-  **Save button**: Opens the save menu.
-  **Load Button**: Opens the load menu.

![](https://github.com/lawsonpeters12/Fall2023_CSC403_Project/blob/dev/Project/Fall2020_CSC403_Project/Resources/pausemenuexample.PNG)


## Map

The player can open the map by pressing the `M` key, instantiating `FormMap`. The map displays all the levels in the game, shows which room the boss is in, and shows which level the player is currently in.

![](https://github.com/lawsonpeters12/Fall2023_CSC403_Project/blob/dev/Project/Fall2020_CSC403_Project/Resources/mapexample.PNG)


## Body Clean Up 

To remove defeated enemies from the level forms, `FrmLevelBase` includes `CleanupBody` functionality. This function will remove the enemies pictureBox as well as its collider whenever it is defeated in battle. This is accomplished by `FrmLevelBase` subscribing to an EventHandler which is invoked in `FrmBattle`. This greatly simplifies the old implementation of BodyCleanup which required a timer's ticks to check when a battle was done. 

Implemented by Elena Simon and Michael Hebert.

## FormWinScreen

FormWinScreen initializes a `Windows.System` form that has buttons that allows the player to Exit the game or start a new game. The exit button leverages `Application.Exit()` function to close the `frmLevel` window. `FormWinScreen` is called when the player has all 3 keys in their inventory and collides with the bottom door in FrmLevel.

![](https://github.com/lawsonpeters12/Fall2023_CSC403_Project/blob/dev/Project/Fall2020_CSC403_Project/Resources/winscreenexample.PNG)
 
## FormLoseScreen

FormLoseScreen initializes a `Windows.System` form that has buttons that allows the player to Exit the game or start a new game. The exit button leverages `Application.Exit()` function to close the `frmLevel` window. `FormLoseScreen` is called when the player's health reaches 0 in battle.

![](https://github.com/lawsonpeters12/Fall2023_CSC403_Project/blob/dev/Project/Fall2020_CSC403_Project/Resources/losescreenexample.PNG)

## Losing and Winning Game 

To avoid having the player stuck in the game indefinitely, `FormWinScreen` and `FormLoseScreen` are called when their specific conditions are met. When the player health drops below 0 during a battle, `FormLoseScreen` is instantiated which allows the user to select between starting a new game or exiting the program. If the player successfully collects the 3 keys and collides with the bottom door in FrmLevel, `FormWinScreen` is instantiated which allows the user to choose to either exit the game or start a new game.

## Items

Items are initiated to the level through the 'Item' class. The items that are offered in this game are the health potion, the bow with arrows, and 3 keys. Items are added to the player's inventory upon contact with the player. Items in the player's inventory can be used to increase the player's health in and outside of battle, do extra damage to enemies, or open doors to access new parts of the level. 

<img width="218" alt="inventorySprites" src="https://github.com/lawsonpeters12/Fall2023_CSC403_Project/assets/100650062/15f3df30-0ffa-4481-9e7d-ce4e542b52d1">

## Inventory

The player can view their inventory by pressing the `I` key, which instantiates `FormInventory`, which displays the player's items, health, level, experience, and character. When the player collides with an item on the ground, the item is removed from the level and added to the player's inventory.

![](https://github.com/lawsonpeters12/Fall2023_CSC403_Project/blob/dev/Project/Fall2020_CSC403_Project/Resources/inventoryexample.PNG)

## Music

Each level was assigned a certain music soundtrack using the `SoundPlayer` library to play in the background. To align with the castle theme, the music is medieval themed while the sewers are more chaotic. There is also boss music for the final battle. 
Music was also attached to the `WinFormScreen` and the `FormTitleScreen` when the forms are opened. 

# Battle

## Introduction

FrmBattle Windows form and BattleCharacter
## Table of Contents
1. [Battle Overview](#battle-overview)
2. [Battle Usage](#battle-usage)
3. [FrmBattle](#frmbattle)
4. [BattleCharacter](#battlecharacter)

## Battle Overview

Enemy battles are built on the `FrmBattle` Windows form along with the `BattleCharacter` character class. The battle screen is called when the player character collides with an enemy inside of the level. Upon entering the battle screen, the player is presented with their character on the left with their current health, experience, and level along with an "Attack" button. On the right, their opponent is shown with their health and level. Attributes for both the player and enemy are stored using a central character class called `BattleCharacter`. This class governs health, damage, and experience level.

![](https://github.com/lawsonpeters12/Fall2023_CSC403_Project/blob/dev/Project/Fall2020_CSC403_Project/Resources/battleformexample.png)

## Battle Usage

The battle screen is displayed whenever the player collides with an enemy. This screen how the player character is able to attack the enemy characters. The player can then click the "Attack" button which will cause damage to occur to both the user and enemy. The battle is over once either character reaches zero health points. Upon a victory the battle screen will close and allow the user to continue their game. Upon a loss, the player will be prompted to either load a save or exit the game.

## FrmBattle

This Windows form is responsible for all battle mechanics in the game. When `FrmBattle` is called, a window pops up that displays health bars, experience bars, levels, and the "Attack" button. The health and experience bars are updated by `UpdateHealthBars` and `UpdateExperienceBars`, respectively. Upon clicking the attack button, `btnAttack_Click` is called.

### `btnAttack_Click`

Whenever the "Attack" button is clicked, this function is called. This function is responsible for updating health bars and checking for a win or lose condition.

### `buttonShoot_Click`

If the player has a bow and at least 1 arrow in their inventory, they are presented with a button that says "Shoot Arrow". They can press this in combat to call this function, which will do a more powerful attack against the enemy and subtract 1 arrow from the player's inventory.


### `button_heal_Click`

If a player has a health potion in their inventory, they are given a "Heal" button in the battle form. If they click this button, this function is called, which increases the player's health by 15 and subtracts 1 potion from the player's inventory.

#### Win Conditions
A win condition happens whenever the enemy character reaches zero health points. Upon a win, several things occur:
- `experienceGain` is calculated by `5 * enemy.MaxHealth`
- `experienceGain` is added to the player
```
player.AddExperience(experienceGain);
```
- the player's level is updated
- `enemy.isDefeated` is set to `true`
- The player's health is increased to its maximum
- The form is closed

#### Lose Condtions
A lose condtion happens whenever the player character reaches zero health points. Upon a lose, the Windows form `FormLoseScreen is displayed, prompting the user to either load from a pervious save or exit the game.


### `UpdateHealthBars`

This function is responsible for keeping the health bars sized appropriately below the player and enemy pictures in a battle. `UpdateHealthBars` is called whenever the "Attack" button is clicked so that an accurate display of current health is available to the user.

### `UpdateExperienceBars`

This function is responsible for keeping the player's experience bar sized appropriately below the player's picture. It is also responsible for displaying the current level of both the player and enemy, giving the user an idea of how difficult a battle will be. `UpdateExperienceBars` is called whenever `FrmBattle` is being setup as the experience bars and level will not need to be updating during a battle.

## BattleCharacter

This class governs the attributes of characters that will enter a battle. Instances of this class will have the base attributes `Experience`, `Level`, `Health`, `MaxHealth`, `strength`, and `ExperienceNeeded`. A battle character's position, a collider, and their level are taken as instance variables. The `Player` and `Enemy` classes inherit from this class and add attributes of their own.

```
BattleCharacter character = new BattleCharacter(position, collider, level);
```

### `AddExperience` 

Called whenever the player should get experience points. This function takes the argument `experienceGain` and increments the player's experience by that value. Created by Michael Hebert
```
player.AddExperience(experienceGain);
```

### `UpdateLevel` 

Called when an enemy is defeated and after experience is added. Checks if the player is ready for a level up by comparing their current `Experience` value to `ExperienceNeeded` for a level up. Takes no arguments. Created by Michael Hebert
```
player.UpdateLevel();
```

### `Player` Class
Inherit all attributes and functions from `BattleCharacter`. Instances of this class are able to be controlled.
```
Player player = new Player(position, collider, level);
```

### `Enemy` Class

Inherits all values from `BattleCharacter`. Adds an enemy image, `Img` and a background `Color` to battles with this enemy as attributes. Adds Boolean instance variable `isDefeated` as a flag for whether or not to render the enemy on the level screen.
```
Enemy enemy = new Enemy(position, collider, level, isDefeated);
```

# Title Screen and Character Selection

## Introduction

This section documents the Character Select screen for the game.
## Table of contents
1. [Character Overview](#character-overview)
2. [Character Usage](#character-usage)

## Title Screen

The title screen is the first thing the user sees when they start the program. It is an instance of `FormTitleScreen`. It displays two buttons, `New Game` and `Load Game`. If the New Game button is pressed, it closes the title screen and opens the Character Selection screen. If the Load Game button is pressed, the user can restore their progress from one of 3 save files.

![](https://github.com/lawsonpeters12/Fall2023_CSC403_Project/blob/dev/Project/Fall2020_CSC403_Project/Resources/titlescreenexample.PNG)

## Character Overview

The character select screen is built on the `FormCharacterSelect` Windows Form. It is the first form instantiated when the program is run. The form consists of a background image of the 3 playable characters: `Johnny`, `Jimmy`, and `Jenny`. There are buttons associated for each of these characters. When the user presses one of these buttons, the player's `PlayerModel` attribute changes to whoever they picked. An instance of `FrmLevelBase` is then created with the player passed as a parameter. The Character Select Form is then closed, and `FrmLevel` is opened.

![](https://github.com/lawsonpeters12/Fall2023_CSC403_Project/blob/dev/Project/Fall2020_CSC403_Project/Resources/characterselectexample.PNG)
Implemented by Lawson Peters

## Character Usage

The Character Select Form is displayed to the user after the title screen. They are shown the sprites for the 3 playable characters and given clickable buttons to choose who they wish to play as. When the user presses a button, the character associated with that button is stored in the `PlayerModel` attribute of `player` and the player passed into an instance of `FrmLevelBase`. The player's character is one of the attributes that can be `Saved` and `Loaded`.

```        
        private void buttonJohnny_Click(object sender, EventArgs e)
        {
            CreatePlayer(PlayerCharacter.Johnny, "level1");
        }

        // Sets the player's Character as Jimmy
        private void buttonJimmy_Click(object sender, EventArgs e)
        {
            CreatePlayer(PlayerCharacter.Jimmy, "level1");
        }

        // Sets the player's Character as Jenny
        private void buttonJenny_Click(object sender, EventArgs e)
        {
            CreatePlayer(PlayerCharacter.Jenny, "level1");
        }
        
        // loads the new player into level 1
        private void CreatePlayer(PlayerCharacter playerCharacter, string levelName)
        {
            player.PlayerModel = playerCharacter;
            FrmLevelBase level = new FrmLevel(player);
            level.Show();
            Hide();
        }
```

Whenever the player collides with an enemy, an instance of `FrmBattle` is created. The user's character is passed as a parameter into the form. The `picPlayer` PictureBox in the `FrmBattle` form is set to an image of the player's character in the `Setup` function in `FrmBattle.cs`.

