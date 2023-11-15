# FrmLevel

## Introduction
This page documents the `FrmLevel.cs` file and what it interacts with.

## Table of Contents

1. [FrmLevel Overview](#frmlevel-overview)
2. [Key Components](#key-components)
3. [FrmLevel Usage](#frmlevel-usage)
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


## FrmLevel Overview

The `FrmLevel` class is a Windows Forms application that contains the starting level in the game. The level contains the user's character, enemy characters, and walls. It handles user movements, collisions with walls, and collisions with enemies. The form initiates a battle between the player and the enemy when a collision occurs. 

![](https://github.com/lawsonpeters12/Fall2023_CSC403_Project/blob/dev/Project/Fall2020_CSC403_Project/Resources/Level%20Form%20example.png)

## Key Components

### Player
- The `player` represents the main character controlled by the user.
- It can move in different directions controlled by the user and initiate battles with enemies.
- The player's `Character`, `Health`, `Location`, `Experience`, and `Level` are tracked.

### Enemies
- The form is initialized with three enemies: `enemyPoisonPacket`, `bossKoolaid`, and `enemyCheeto`.
- Each enemy has a unique level and stats.
- Their health and defeat status are tracked.

### Walls
- The form includes walls across the map that restrict character movements.
- The `walls` array contains the wall positions and colliders.

## FrmLevel Usage

The `FrmLevel` class is instantiated either when the player selects a character or when the user loads the game from a previous save state. The player can move the character using arrow keys or "WASD" and engage in battles with enemies by walking into them. As the player defeats enemies, they gain experience and can level up to become stronger.

## Saving and Loading

The program supports saving and loading game states using the save file `Save.txt`. When the `Save` button is pressed in a menu, `SaveGameState` gathers and saves the player's character, health, position, level, experience, and the defeat status of enemies. This information is then recalled with `GetSaveInfo` when a `Load` button is pressed, and the all save information is restored using `LoadGameSate`. Created by Michael Hebert along with Lawson Peters.
Example code snippet of save function bound to button "K" and load function bound to button "L" inside of FrmLevel:
```
switch (e.KeyCode)
{
    case Keys.K:
        SaveGameState();
        break;
    case Keys.L:
        LoadGameState();
        break;
}
```

## Keyboard Controls

`FrmLevel` interacts with keyboard inputs from the user. The `keysPressed` List tracks which keys are being pressed down. This is done through the `FrmLevel_KeyDown` and `FrmLevel_KeyUp` functions. Whenever a key is pressed, it is added to `keysPressed`, and when it is released, it is removed from the list. It is implemented as shown below:
```        
private void FrmLevel_KeyUp(object sender, KeyEventArgs e)
{
    keysPressed.Remove(e.KeyCode);
    player.ResetMoveSpeed();
}
```
```
private void FrmLevel_KeyDown(object sender, KeyEventArgs e)
    {
    // keysPressed tracks all keys currently being held down
    if (!keysPressed.Contains(e.KeyCode))
        {
            keysPressed.Add(e.KeyCode);
        }
```



The following key inputs are supported by the `FrmLevel_KeyDown` method in `FrmLevel.cs`:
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
-  **Save button**: Saves current player and level attributes to `Save.txt`.
-  **Load Button**: Sets the current player and level attributes to what is in the `Save.txt` file.

![](https://github.com/lawsonpeters12/Fall2023_CSC403_Project/blob/dev/Project/Fall2020_CSC403_Project/Resources/pausemenuexample.PNG)


## Map

The player can open the map by pressing the `M` key, instantiating `FormMap`. The map displays all the levels in the game, shows which room the boss is in, and shows which level the player is currently in.

![](https://github.com/lawsonpeters12/Fall2023_CSC403_Project/blob/dev/Project/Fall2020_CSC403_Project/Resources/mapexample.PNG)


## Body Clean Up 

Due to the enemies being hardcoded, the body cleanup was more difficult than it led on. The function takes an enemy parameter and runs the `this.Invalidate()` function from the `System.Windows.Forms` library after comparing the parameter to each instance of the enemies to find out which enemy needs to be deleted. The images and background images attached to that enemy are set to empty and the collider box is moved off the screen so the player cannot reengage in battle. 

It was decided this was the best place to insert the `FormWinScreen` function as the Body Clean Up will only be called if the enemy's health is equal to or below zero, indicating that the player won the game.

```
 public void BodyCleanUp(Enemy enemy)
 {
     if (enemy == bossKoolaid)
     {
         picBossKoolAid.Image = null;
         picBossKoolAid.BackgroundImage = null;
         bossKoolaid.Collider.MovePosition(0, 0);
         this.Invalidate();

         // If boss is defeated, win screen is pulled up.
         FormWinScreen = new FormWinScreen(this);
         FormWinScreen.Show();
         FormWinScreen.FormBorderStyle = FormBorderStyle.None;
     }
     else if (enemy == enemyCheeto)
     {
         picEnemyCheeto.Image = null;
         picEnemyCheeto.BackgroundImage = null;
         enemyCheeto.Collider.MovePosition(0, 0);
         this.Invalidate();
     }
     else
     {
         picEnemyPoisonPacket.Image = null;
         picEnemyPoisonPacket.BackgroundImage = null; 
         enemyPoisonPacket.Collider.MovePosition(0, 0);
         this.Invalidate();
     }
 }
```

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

![](https://github.com/lawsonpeters12/Fall2023_CSC403_Project/blob/dev/Project/Fall2020_CSC403_Project/Resources/battlescreenexample.PNG)

## Battle Usage

The battle screen is displayed whenever the player collides with an enemy. This screen how the player character is able to attack the enemy characters. The player can then click the "Attack" button which will cause damage to occur to both the user and enemy. The battle is over once either character reaches zero health points. Upon a victory the battle screen will close and allow the user to continue their game. Upon a loss, the player will be prompted to either load a save or exit the game.

## FrmBattle

This Windows form is responsible for all battle mechanics in the game. When `FrmBattle` is called, a window pops up that displays health bars, experience bars, levels, and the "Attack" button. The health and experience bars are updated by `UpdateHealthBars` and `UpdateExperienceBars`, respectively. Upon clicking the attack button, `btnAttack_Click` is called.

### `btnAttack_Click`

Whenever the "Attack" button is clicked, this function is called. This function is responsible for updating health bars and checking for a win or lose condition.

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
