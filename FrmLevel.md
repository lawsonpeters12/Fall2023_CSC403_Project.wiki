## Introduction
This documents the `FrmLevel.cs` file, the primary form the game is played on.

## Table of Contents

1. [Overview](#overview)
2. [Key Components](#key-components)
3. [Usage](#usage)
4. [Save and Load](#save-and-load)
5. [Keyboard Controls](#keyboard-controls)

## Overview

The `FrmLevel` class is a Windows Forms application that contains the starting level in the game. The level contains the user's character, enemy characters, and walls. It handles user movements, collisions with walls, and collisions with enemies. The form initiates a battle between the player and the enemy when a collision occurs. 

## Key Components

### Player
- The `player` represents the main character controlled by the user.
- It can move in different directions controlled by the user and initiate battles with enemies.
- The player's Character, Health, Location, and Experience are tracked.

### Enemies
- The form is initialized with three enemies: `enemyPoisonPacket`, `bossKoolaid`, and `enemyCheeto`.
- Each enemy has a unique level and stats.
- Their health and defeat status are tracked.

### Walls
- The form includes walls across the map that restrict character movements.
- The `walls` array contains the wall positions and colliders.

## Usage

The `FrmLevel` class can be instantiated either when the player selects a character or when the user loads the game from a previous save state. The player can move the character using arrow keys or "WASD" and engage in battles with enemies by walking into them. As the player defeats enemies, they gain experience and can level up to become stronger.

## Save and Load

The program supports saving and loading game states using the save file 'Save.txt'. When the **Save** button is pressed, it gathers and saves the player's character, health, position, level, experience, and the defeat status of enemies. When the **Load** button is pressed, the level and player attributes are set what's in the save file.

## Keyboard Controls

- **Movement Keys (Up Arrow, Down Arrow, Left Arrow, Right Arrow, W, A, S, D)**: Move the player's character. Orthogonal and Diagonal movement is supported.
- **I**: Open the inventory form. Contains the items of the player and an X button to close inventory.
- **Escape**: Opens the Pause Form and pauses the game. The Pause Form contains buttons for `Exit`, `Resume`, `Restart`, `Save`, and `Load`. 
    -The `Exit` button closes the program. 
    -The `Resume` button closes the Pause Form and un-pauses the game. 
    -The `Restart` button initializes a new FrmLevel object and restarts the game. 
    -The `Save` button saves player and level attributes to 'Save.txt'.
    -The `Load` button sets the player and level attributes to what is in the 'Save.txt' file.
