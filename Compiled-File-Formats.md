# File Formats
___
Quick reference guide of every format in the game and what they do.

Compiled Files can share the same extension as the pre compiled file despite being structured differently. ( EX. A compiled .csv cannot be opened in a text editor without decompiling it first )

| Extension | Category            | Name / Meaning         | Quick Description |
|----------|--------------------|-----------------------|------------------|
| .mst     | Archive            | Master                | Main archive holding most game files ( all platforms ) |
| .blt     | Archive (PS2)      | Bolt                  | PS2 only archive format by Mass Media |
| .ape     | 3D Model           | Ape                   | 3D model format |
| .wld     | 3D Model           | World                 | 3D Level Format, contains terrain, entities and dynamic lights |
| .tga     | Texture            | TARGA                 | Texture format, compiled file is different from raw .tga file |
| .mtx     | Animation          | Matrix                | Animation data for .ape files |
| .sfb     | Audio              | Sound Effect Bank     | Audio format |
| .wvb     | Audio              | Wav Binary            | Audio format |
| .wvs     | Audio              | Wav Stream            | Audio format, used for music, radio dialogue and barter droids. |
| .pss     | Audio (PS2)        | —                     | PS2 audio / video stream format |
| .csv     | Parameters         | Comma Separated Values| Binary configs controlling gameplay parameters, compiled file is different from raw .csv file |
| .sma     | Script             | Small                 | Bytecode for the Small Scripting Language ( Later renamed to Pawn ) |
| .rdx     | Misc (Xbox)        | Raw Data Xbox         | Xbox only data format |
| .rdg     | Misc (GameCube)    | Raw Data GameCube     | GameCube only, mostly audio / sound related |
| .gt      | AI Pathfinding     | Graph Tool            | AI navigation nodes ( similar to A* ) Technically a .gb, ( Graph Binary ) file extensions don't change when compiled with PASM |
| .fpr     | Particle Effect    | Fang Particle         | Stores particle effects ( camera facing quads ) |
| .bik     | Video              | Bink                  | Pre rendered cutscene video format |
