# Overview

io_scene_metal_arms is a Blender Addon for producing new 3D content for the game Metal Arms: Glitch in the System.

## File Export Options

4 new export options are available. These formats are referred to as tool formats to be used by the tool PASM.

- .ape - 3D Model Format
- .wld - 3D Level Format ( Terrain, Entity placement, Lighting )
- .mtx - 3D Animation Format
- .cam - Camera Animation Format

PASM is a file compiler that takes tool format assets and generates platform specific format assets. ( Xbox, GameCube, PS2 )

PASM compiled assets are automatically packaged into the associated Master file / .mst ( Binary Archive Format ) for the given platform.