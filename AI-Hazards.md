# AI Hazard Link Flags

When creating a link between two nodes in MAI, you can configure AI Hazard flags and a **hazard name** which corresponds to the name of an entity in the level.

## Bridge

When enabled, the link can be traversed as long as the specified hazard entity is alive in the world.

For example, if the hazard name is `Bridge_01`, the AI can use the link while the entity named `Bridge_01` is alive in the world.

## Destructable Obstacle

When enabled, the link can **NOT** be traversed as long as the specified hazard entity is alive in the world.

For example, if the hazard name is `Blockage_01`, the AI can **NOT** use the link while the entity named `Blockage_01` is alive in the world.