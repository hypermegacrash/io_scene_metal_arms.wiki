# Multiplayer Hills

Multiplayer hills are special entities used exclusively in the **“King of the Hill”** and **“Moving Hill”** game modes.

A hill is made up of **two separate entities** that work together:

- **Visual Entity** - Handles the visible appearance of the hill  
- **Collision Entity** - Detects when a player is standing inside the hill  

## Setup Instructions

To create a multiplayer hill in your scene:

1. Place **two entities** at the same location (stacked on top of each other):
   - One for visuals  
   - One for collision  

2. Assign names in the entity gamedata using the following conventions:

### Visual Entity
```
name = HillVisXX
```

### Collision Entity
```
name = HillXX
```

- Replace `XX` with a two-digit number (e.g., `00`, `01`, `02`, etc.)
- The **visual and collision entities must share the same number** to be linked together

## How It Works

- The game links the visual and collision entities automatically when their `XX` suffix matches  
- The **visual entity** is rendered in-game but does not interact with players  
- The **collision entity** is invisible but used to detect player presence inside the hill  

## Important Notes

- The **visual entity must have collision disabled**
- The **collision entity must not be visible in the scene**
- **Do NOT disable collision on the collision entity**

Metal Arms automatically assigns the correct collision behavior based on the entity’s naming convention. Disabling collision manually will break hill functionality.

