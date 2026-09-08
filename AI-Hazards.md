# AI Hazard Link Flags

When creating a link between two nodes in MAI, you can configure AI Hazard flags and a **hazard name** which corresponds to the name of an entity in the level.

## Bridge

When enabled, the link can be traversed as long as the specified hazard entity is alive in the world.

Example

In the following example, the bridge is a mesh entity named `hwalkway1`. There are links with a hazard name of `hwalkway1` and the `Bridge` flag set.

[](https://github.com/user-attachments/assets/342018b2-b574-425a-9b2f-131378bd63d4)


<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/800efe80-cf38-47e5-962b-ab3bb60b726b" width="600">
      <br>
      <b>Node Setup within MAI ( Yellow lines are links with custom properties applied )</b>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/740c8f13-51eb-4b25-9796-da75aeacfa0c" width="600">
      <br>
      <b>Link Properties ( The hazard name is set to `hwalkway1` )</b>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/96ff038f-70ea-4bfe-b9a3-6a56f5236b3a" width="600">
      <br>
      <b>The Bridge is a standalone object in Blender exported as an .ape</b>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/cc23ba1d-8be9-49c0-85d1-ebf2a9aec16b" width="600">
      <br>
      <b>Bridge Object in Blender Scene ( The bridge entity name is `hwalkway1` )</b>
    </td>
  </tr>
</table>

## Destructable Obstacle

When enabled, the link can **NOT** be traversed as long as the specified hazard entity is alive in the world.

For example, if the hazard name is `Blockage_01`, the AI can **NOT** use the link while the entity named `Blockage_01` is alive in the world.

[ai_hazard_destructable_obstacle.webm](https://github.com/user-attachments/assets/4ddfb4f2-dc78-4382-8b45-1bca0f57cfcc)

## Advanced setup

It is possible to create advanced behavior by combining both `Bridge` and `Destructable Obstacle` links to create alternative travel nodes a bot can take.

In the following example, when the bridge is destroyed a new node path from jumping from one end to the other is now allowed for the bot to take.

[ai_hazard_advanced.webm](https://github.com/user-attachments/assets/b51c83bd-45df-42a1-9847-71e8c787d5f7)

<table>
  <tr>
    <td align="center">
      <img width="1200" alt="image" src="https://github.com/user-attachments/assets/a962b95e-75de-45ac-af58-18ca0fc30987" />
      <br>
      <b>Two sets of links are specified, one for crossing the bridge and another connecting directly from one side to the other</b>
    </td>
  </tr>
</table>

<table>
 <tr>
    <td align="center">
      <img width="600" src="https://github.com/user-attachments/assets/6cbb1451-e9f9-4350-9a05-a42fc5081c94" />
      <br>
      <b>Link Properties Across the bridge</b>
    </td>
    <td align="center">
      <img width="600" src="https://github.com/user-attachments/assets/d754a47c-3953-498f-9daa-675002842876" />
      <br>
      <b>Link Properties connecting both end point nodes directly</b>
    </td>
  </tr>
</table>

