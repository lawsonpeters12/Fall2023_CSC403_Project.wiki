# FrmLevel

## Introduction
This page documents the `FrmLevel.cs` file and what it interacts with.

## Table of Contents

1. [Overview](#overview)
2. [Key Components](#key-components)
3. [Usage](#usage)
4. [Saving and Loading](#saving-and-loading)
5. [Keyboard Controls](#keyboard-controls)
6. [Pause Menu](#pause-menu)
7. [Body Clean Up](#body-clean-up)
8. [FormWinScreen](#formwinscreen)
9. [FormLoseScreen](#formlosescreen)
10. [Losing and Winning Game](#losing-and-winning-game)


## Overview

The `FrmLevel` class is a Windows Forms application that contains the starting level in the game. The level contains the user's character, enemy characters, and walls. It handles user movements, collisions with walls, and collisions with enemies. The form initiates a battle between the player and the enemy when a collision occurs. 

## Key Components

### Player
- The `player` represents the main character controlled by the user.
- It can move in different directions controlled by the user and initiate battles with enemies.
- The player's `Character`, `Health`, `Location`, `Experience`, and 'Level' are tracked.

### Enemies
- The form is initialized with three enemies: `enemyPoisonPacket`, `bossKoolaid`, and `enemyCheeto`.
- Each enemy has a unique level and stats.
- Their health and defeat status are tracked.

### Walls
- The form includes walls across the map that restrict character movements.
- The `walls` array contains the wall positions and colliders.

## Usage

The `FrmLevel` class is instantiated either when the player selects a character or when the user loads the game from a previous save state. The player can move the character using arrow keys or "WASD" and engage in battles with enemies by walking into them. As the player defeats enemies, they gain experience and can level up to become stronger.

## Saving and Loading

The program supports saving and loading game states using the save file `Save.txt`. When the `Save` button is pressed in a menu, `SaveGameState` gathers and saves the player's character, health, position, level, experience, and the defeat status of enemies. This information is then recalled with `GetSaveInfo` when a `Load` button is pressed, and the all save information is restored using `LoadGameSate`. Implemented by Michael Hebert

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



`FrmLevel` supports the following key inputs:
- **Movement Keys (Up Arrow, Down Arrow, Left Arrow, Right Arrow, W, A, S, D)**: Move the player's character. Orthogonal and Diagonal movement is supported. To move orthogonally, hold down 1 direction key. To move diagonally, hold down 2 movement keys simultaneously. For example, holding down "W" and "A" will move your character in the up-left diagonal direction.
- **I**: Open the inventory form by creating an instance of `FormInventory`. Contains the items of the player and an X button to close inventory.
- **Escape**: Opens `FormPauseMenu` and pauses the game. The PauseMenu Form contains buttons for `Exit`, `Resume`, `Restart`, `Save`, and `Load`. 

## Pause Menu

The Pause Menu can be accessed by pressing `Escape` on your keyboard, which will create an instance of `FormPauseMenu` and pause the game. The PauseMenu Form has the following features:

-  **Exit button**: Closes the program. 
-  **Resume button**: Closes the PauseMenu Form and un-pauses the game. 
-  **Restart button**: initializes a new `FrmLevel` object and restarts the game. 
-  **Save button**: Saves current player and level attributes to `Save.txt`.
-  **Load Button**: Sets the current player and level attributes to what is in the `Save.txt` file.

## Body Clean Up 

Due to the enemies being hardcoded, the body cleanup was more difficult than it led on. The function takes an enemy parameter and runs the `this.Invalidate()` function from the `System.Windows.Forms` library after comparing the parameter to each instance of the enemies to find out which enemy needs to be deleted. The images and background images attached to that enemy are set to empty and the collider box is moved off the screen so the player cannot reengage in battle. 

It was decided this was the best place to insert the `FormWinScreen` function as the Body Clean Up will only be called if the enemy's health is equal to or below zero, indicating that the player won the game.

## FormWinScreen

FormWinScreen initializes a `Windows.System` form that has buttons that allows the player to Exit the game. The exit button leverages `Application.Exit()` function to close the `frmLevel` window. `FormWinScreen` is called when the `BodyCleanup` method is called with the final boss as the parameter.
 
## FormLoseScreen

FormLoseScreen initializes a `Windows.System` form that has buttons that allows the player to Exit the game or load a game from the user's last save. The exit button leverages `Application.Exit()` function to close the `frmLevel` window. `FormWinScreen` is called when the `BodyCleanup` method is called with the final boss as the parameter.

## Losing and Winning Game 

To avoid having the player stuck in the `FrmLevel` window indefinitely, `FormWinScreen` and `FormLoseScreen` are called when their specific conditions are met. When the player health drops below 0 during a battle, the `FormLoseScreen` method is called which allows the user to select between loading the last save they made or exiting the program. If the player successfully lowers the 'FinalBoss' health below 0 during the 'FinalBoss' battle, the `FormWinScreen` method is called which allows the user to choose to either exit the game or load their last saved game.



# FrmBattle

## Introduction

This section documents the FrmBattle form and the battle mechanics.
## Table of Contents
1. [Overview](#overview)
2. [Usage](#usage)
3. [The Battle Screen](#the-battle-screen)
4. [Health](#health)
5. [Experience](#experience)
6. [Experience Level](#experience-level)

## Overview

The enemy battle screen is built on the `FrmBattle` Windows form along with the `BattleCharacter` character class. The battle screen is called when the player character collides with an enemy. Upon entering the battle screen, the player is presented with their character's health, current experience, and level along with an attack button on the left. On the right, their opponent's health and level are shown. This information is stored for each character with either the `Player` or `Enemy` class.

## Usage

The sole usage of `FrmBattle` is to allow the user to fight enemies. The user is able to press an "Attack" button to allow a turn to happen. Once a turn happens, both the player and enemy's `Health` is depleted based upon their `strength` attribute.

## The Battle Screen

The battle screen is what the player sees when `FrmBattle` is called. It is how the player is able to fight with enemies present in the level. The battle screen shows the player their:
1. Health
2. Experience
3. Experience Level

The player is also presented with a picture of their character and the enemy they are fighting. The enemy's health and level is also shown.
## Health



## Experience



## Experience Level



# Character Selection

## Introduction

This section documents the Character Select screen for the game.
## Table of contents
1. [Overview](#overview)
2. [Usage](#usage)

## Overview

The character select screen is built on the `FormCharacterSelect` Windows Form. It is the first form instantiated when the program is run. The form consists of a background image of the 3 playable characters: `Peter`, `The Sponge`, and `Wormy`. There are buttons associated for each of these characters. When the user presses one of these buttons, an instance of `FrmLevel` is created with the chosen Character passed as a parameter. The Character Select Form is then closed.

![](https://github.com/lawsonpeters12/Fall2023_CSC403_Project/blob/dev/Project/Fall2020_CSC403_Project/Resources/charselectfinished.png)

## Usage

The Character Select Form is the first thing the user sees when they run the program. They are shown the sprites for the 3 playable characters and given clickable buttons to choose who they wish to play as. When the user presses a button, the character associated with that button is stored as a string and passed into an instance of `FrmLevel`. The chosen character is one of the attributes that can be `Saved` and `Loaded`