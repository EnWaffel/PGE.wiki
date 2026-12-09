## Introduction

PGE is a simple *code-only* game engine for the Processing platform.

## Core Components

> See the [example]() for the usage of these classes.

### `Game` class

The `Game` class is the core of PGE. It's basically where the game-loop runs.  

### `Scene` class

The `Scene` class is another core component of PGE. It's the class that your scene classes should extend. It manages cameras, physics and more.

### `Assets` class

The `Assets` class is the asset manager and cache. It has methods for loading and getting assets.

### `SoundSystem` class

The `SoundSystem` class manages everything related to sound in PGE.

### `Keybinds` class

The `Keybinds` class is used for assigning names to keys. It also has several methods for easily checking input in the game's loop.


