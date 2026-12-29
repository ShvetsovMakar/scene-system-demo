# Godot First Steps

A small 2D project created while learning Godot 4 and GDScript.

The purpose of this project was to explore the fundamental building blocks of Godot and gain practical experience with its editor, scene system, scripting, signals, resources, and UI.

This is a learning project, not a full-fledged game.

## Overview

This is a game where a player can move in all directions and interact with different objects

## Features

- **Player movement** — basic animated player movement and input handling.
- **Interactive objects** — a switch that interacts with the environment.
- **Door mechanics** — opening and closing a door through interaction with the switch.
- **Collectibles** — spawning, collecting, and removing collectible objects.
- **Interaction UI** — an interface element displaying interaction information.
- **Main menu** — a separate main menu with a transition to the gameplay scene.
- **Pause menu** — pausing and resuming the game, returning to the main menu, and exiting the application.
- **Scene transitions** — switching between the main menu and the gameplay scene.

## Controls

| Input | Action |
|---|---|
| WASD | Move the player |
| E | Interact with objects |
| Escape | Open / close pause menu |
| R | Restart the game |

## Project Structure

```text
project/
├── scenes/
│   ├── mainmenu.tscn
│   ├── room.tscn
│   ├── player.tscn
│   └── ...
├── scripts/
│   └── ...
├── resources/
│   └── ...
└── assets/
    └── ...
```

## Technical Implementation

### Scenes and Nodes
- Creating separate scenes for reusable game objects.
- Organizing scenes using parent-child node relationships.
- Working with different node types, including Node2D, Area2D and Control.

### GDScript
- Writing scripts and attaching them to nodes.
- Working with variables, functions, conditions and signals.
- Accessing other nodes and interacting with the SceneTree.

### Signals
- Connecting built-in signals through the Godot editor.
- Creating and emitting custom signals.
- Using signals to communicate between game objects and UI elements.

### Resources
- Creating a custom Resource.
- Storing object data in a separate `.tres` file.
- Using resources to separate data from game logic.

### User Interface
- Building interfaces with Control nodes.
- Working with containers, anchors and offsets.
- Configuring button sizes and layouts.
- Using custom fonts.
- Styling buttons through StyleBoxFlat, including background colors and rounded corners.
- Implementing a pause menu.

### Scene Management
- Switching between the main menu and gameplay scenes.
- Managing the game's paused state.
- Implementing menu navigation and application exit.

### Runtime Object Management
- Instantiating scenes during gameplay.
- Adding and removing objects dynamically.
- Managing spawned collectible objects.

## What I Learned

The concepts of scene tree, signals, input map, resources in Godot.

Some topics explored during this project:

- How Godot scenes and nodes work together.
- How to structure a project using reusable scenes.
- How scripts control node behavior.
- How signals allow different objects to communicate.
- How custom Resources can store reusable data.
- How to manage scene transitions and game states.
- How to build and customize a basic UI.
- How to use the debugger to investigate problems.

## Known Limitations

- The project is primarily an educational prototype.
- Some systems use simplified implementations intended to demonstrate individual Godot concepts.
- The UI and visual assets are not intended to represent a finished commercial game.

## Development Environment

- **Engine:** Godot 4.8
- **Language:** GDScript
- **Version Control:** Git / GitHub

## Project Status

Completed.

This project marks the first step in my journey of learning Godot and game development. Its main goal was to understand the engine's fundamental concepts through practical implementation.
