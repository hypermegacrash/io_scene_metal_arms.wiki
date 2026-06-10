Color Motifs
---

Motifs are shared color animations used by both lights and materials. Rather than evaluating a color animation independently for every object, the engine maintains a set of global motif animations that can be referenced by many consumers.

The color table is generated once during startup. During this process, every color value for every frame of every motif is precomputed and stored. At runtime, motifs do not perform any color calculations. Instead, they simply reference the appropriate entry in the precomputed table and advance through the animation frames.

This allows large numbers of lights and materials to share the same animation data while avoiding redundant color calculations.

**NOTE: color motifs appear inconsistently across all platforms.**

Motif Assignment
---

Motifs are assigned within the DCC tool as the `*motif` star command.

The assigned value selects a predefined motif variant from a global motif table. Many variants reference the same underlying animation but use different starting offsets within that animation cycle.

In practice motifs are used to create gradients, waves, or color progression effects across groups of lights and materials.

Motif Table
---

Each motif contains 7 variants, all 7 variants use the same animation data. The only difference is the position within the animation cycle.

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

### Example

For the Flame motif...

| Variant | Offset    |
| ------- | --------- |
| 2  | 1/8 cycle |
| 3  | 2/8 cycle |
| 4  | 3/8 cycle |
| 5  | 4/8 cycle |
| 6  | 5/8 cycle |
| 7  | 6/8 cycle |
| 8  | 7/8 cycle |

This allows groups of lights or materials, such as a collection of torches to appear unique while still sharing a single animation source.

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

**NOTE: The effect as it appears in this video will appear differently depending on the platform.**

https://github.com/user-attachments/assets/a6db9b69-6ac0-4568-a57f-cf0a366f168c

https://github.com/user-attachments/assets/d3019885-2836-4f27-b72a-07b9958d0372

Example blend file for motifs
---

**NOTE: The effect as it appears in this video will appear differently depending on the platform.**

https://github.com/user-attachments/assets/95cf4b21-175a-4a60-a0e8-d0b9111948bf

[EmissiveMotifs2.zip](https://github.com/user-attachments/files/26009079/EmissiveMotifs2.zip)


