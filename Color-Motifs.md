Color Motifs
---

Motifs are shared color animations used by both materials and lights. Rather than storing separate color animations on individual objects, motifs reference entries within a global color animation table.

The color table is generated once during startup. During this process, every color value for every frame of every motif is precomputed and stored. At runtime, motifs do not perform any color calculations. Instead, they simply reference the appropriate entry in the precomputed table and advance through the animation frames.

This allows a single animated color sequence to be shared across any number of lights and materials while minimizing runtime cost.

**NOTE: color motifs appear inconsistently across all platforms.**

Motif Assignment
---

Motifs are assigned within the DCC tool as the `*motif` star command.

The value supplied to the command is not a frame number. Instead, it acts as an index into a global motif table. Each motif occupies a contiguous range of indices, and those indices represent offset positions within the motif.

For example, the Flame motif occupies indices 2–8. Assigning different values within that range causes an object to sample the same motif at different positions, allowing multiple lights or materials to share the animation while appearing phase shifted relative to one another.

In practice motifs are used to create gradients, waves, or color progression effects across groups of lights and materials.

Motif Table
---

Motif | Index Range
-- | --
Flame | 2 - 8
Flicker On | 10 - 16
Flicker Off | 18 - 24
Lightning | 26 - 32
Pulsate Low | 34 - 40
Pulsate Medium | 42 - 48
Pulsate High | 50 - 56
Rocket | 58 - 64

Each motif occupies a predefined range within the global motif table.

### Example

For the Flame motif...

Index | Offset
-- | --
2 | Beginning of the motif
3 | Offset +1
4 | Offset +2
... | ...
8 | Final offset position

This allows neighboring lights or materials to share a motif while displaying different colors at the same moment in time.

Runtime Behavior
---

At startup, the engine generates a global table containing every color value for every frame of every motif.

During gameplay, motif updates consist of the following...

- Looking up the current color from the precomputed table.
- Advancing to the next frame in the motif animation.
- Wrapping back to the beginning when the end of the motif is reached.

No color interpolation or animation evaluation occurs at runtime. The system simply indexes into precomputed color data.

Because all consumers reference the same table, a single motif animation can drive any number of lights and materials with minimal overhead.

Background
---

Motifs were originally introduced as a more artist driven alternative to hardcoded color effects. Rather than requiring programmers to implement new animation behaviors, artists could select and offset predefined motifs to create a variety of visual effects.

Over time, artists also adopted a gradient based workflow that achieved similar results by scrolling a secondary UV set across a gradient texture. This approach provided additional artistic flexibility and reduced reliance on motif based effects in some content.

Known Usage
---

One confirmed usage of motifs can be found during the General Corrosive encounter on the space station, where the lights surrounding his charging area use motif driven color animation.

**NOTE: The effect as it appears in this video will appear differently depending on the platform.**

https://github.com/user-attachments/assets/a6db9b69-6ac0-4568-a57f-cf0a366f168c

https://github.com/user-attachments/assets/d3019885-2836-4f27-b72a-07b9958d0372

Example blend file for motifs
---

**NOTE: The effect as it appears in this video will appear differently depending on the platform.**

https://github.com/user-attachments/assets/95cf4b21-175a-4a60-a0e8-d0b9111948bf

[EmissiveMotifs2.zip](https://github.com/user-attachments/files/26009079/EmissiveMotifs2.zip)


