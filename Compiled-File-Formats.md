# File Formats
___
Quick reference guide of every format in the game and what they do.

Compiled Files can share the same extension as the pre compiled file despite being structured differently. ( EX. A compiled .csv cannot be opened in a text editor without decompiling it first )

| Extension | Category            | Name / Meaning         | Quick Description |
|----------|--------------------|-----------------------|------------------|
| .mst     | Archive            | Master File           | Main archive holding most game files ( all platforms ) |
| .blt     | Archive (PS2)      | Bolt                  | PS2 only archive format by Mass Media |
| .ape     | 3D Model           | Ape                   | 3D model format |
| .wld     | 3D Model           | World                 | 3D Level Format, contains the terrain and entity placement |
| .tga     | Texture            | —                     | Texture format, compiled file is different from raw .tga file |
| .mtx     | Animation          | —                     | Animation data for .ape files |
| .sfb     | Audio              | —                     | Audio format |
| .wvb     | Audio              | —                     | Audio format |
| .wvs     | Audio              | —                     | Audio format |
| .pss     | Audio (PS2)        | —                     | PS2-exclusive audio/video format |
| .csv     | Parameters         | Comma Separated Values| Binary configs controlling gameplay parameters, compiled file is different from raw .csv file |
| .sma     | Script             | Small                 | Scripts for the internal Script Engine Small ( Renamed to Pawn in future revisions ) |
| .rdx     | Misc (Xbox)        | Regular Data Xbox     | Xbox only data format |
| .rdg     | Misc (GameCube)    | Regular Data GameCube | GameCube-only, mostly audio/sound-related |
| .gt      | Pathfinding        | —                     | AI navigation nodes ( similar to A* ) |
| .fpr     | Particle Effect    | Fang Particle         | Stores particle effects ( camera facing quads ) |
| .bik     | Video              | Bink                  | Pre-rendered cutscene video format |
