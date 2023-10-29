# C# Program Documentation

## Introduction

This is the documentation for the C# program `FrmLevel` of the `Fall2020_CSC403_Project` project. This program is part of a larger project and serves as a level or game environment within the application.

## Table of Contents

1. [Overview](#overview)
2. [Key Components](#key-components)
3. [Usage](#usage)
4. [Save and Load](#save-and-load)
5. [Keyboard Controls](#keyboard-controls)
6. [Contributors](#contributors)

## Overview

The `FrmLevel` class is a Windows Forms application that represents a level within the game. It handles player movements, collisions with walls and enemies, and initiates battles with enemies when collisions occur. The level contains player and enemy characters, walls, and a timer to track the in-game time.

## Key Components

### Player
- The `player` represents the main character controlled by the player.
- It can move in different directions and initiate battles with enemies.
- The player's health, level, and experience are tracked.

### Enemies
- Three enemy characters are present: `enemyPoisonPacket`, `bossKoolaid`, and `enemyCheeto`.
- Each enemy has specific characteristics and can engage in battles with the player.
- Their health and defeat status are tracked.

### Walls
- The level includes walls that restrict character movements.
- The `walls` array contains the wall positions and colliders.

## Usage

The `FrmLevel` class is a part of the game and is instantiated when the player chooses a character. The player can move the character using keyboard controls and engage in battles with enemies. The player's progress is saved automatically, and the game can be paused or the inventory accessed.

## Save and Load

The program supports saving and loading game states using a save file. When the game is loaded, it retrieves the player's character, health, position, level, experience, and the defeat status of enemies.

## Keyboard Controls

- **Arrow Keys (Up, Down, Left, Right)**: Move the player character.
- **W, A, S, D**: Alternative keys for movement.
- **I**: Open the inventory.
- **Escape**: Pause the game and open the pause menu.

## Contributors