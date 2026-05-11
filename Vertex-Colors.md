# Vertex Colors

Metal Arms supports the use of vertex colors (Color Attributes in Blender) for various purposes, such as blending between two textures or creating transparency on vertices of a mesh.

<img width="390" height="301" src="https://github.com/user-attachments/assets/e37617c0-27ee-4946-8328-ced3eb53bca8" />

In Blender, a Color Attribute must be created with:

- **Domain:** Vertex  
- **Data Type:** Color  

The name of the Attribute must be `Alpha` for it to work for texture blending. A period can be used to separate this prefix from an identifying name, like:

```text
Alpha.rockblend
````

The colors must be shades between black and white.

---

To easily view Color Attributes while the regular viewport shading is enabled:

1. Click the down arrow next to the row of shading buttons on the viewport header.
2. Choose **Flat** lighting.
3. Change the **Color** setting from **Material** to **Attribute**.

<img width="425" height="576" src="https://github.com/user-attachments/assets/ecacc885-1ae2-4134-b3e3-9a2213767a60" />

---

Below is a piece of terrain using a Color Attribute combined with a composite node setup and `*shader(9)` written in the name of the material. The same terrain is viewed in the game engine on the right.

Blender View | Game Engine View
-- | --
<img width="750" height="500" src="https://github.com/user-attachments/assets/9cf8f7af-d601-4e53-b562-313d8a29ed58" /> | <img width="750" height="500" src="https://github.com/user-attachments/assets/aeefd7a5-b412-4cf0-b78a-204bd095954c" />

A composite material such as `*shader(9)` is used to blend between two textures using a Color Attribute.

* **Black** = Base layer
* **White** = Layer 1
* **Grey shades** = Blends between the two textures

---

This usage of Color Attributes to blend textures is not limited to terrain, or even limited to just blending between textures. Some shaders, like `*shader(31)`, use an Alpha Color Attribute to create transparency per-vertex.

Using the same method, a waterfall can be created that fades away as it goes down.

* Vertices painted **white** = opaque
* Vertices painted **black** = fully transparent

<img width="281" height="406" src="https://github.com/user-attachments/assets/e8fad9a2-64f6-4ff6-8ce7-44f4c4bc8173" />

---

Regular vertex coloring does not rely on material shader commands. However, instead of tinting the colors of the mesh, it behaves as an illumination effect.

If you were to paint a mesh entirely white, it would appear as if it were fully lit.

This kind of Color Attribute must be named:

```
Color
```

instead of:

```
Alpha
```

<img width="634" height="525" src="https://github.com/user-attachments/assets/cb7c4de6-d2b9-42b1-9494-fef0079b479b" />

An example usage of this is the Titan, which uses vertex colors on its torso to simulate light from its spotlight and reactor illuminating itself.

---

<img width="787" height="588" src="https://github.com/user-attachments/assets/e251e816-6358-4f8d-b1ad-7423cb4e1f4b" />

Vertex color can also be used on level geometry to simulate lighting, as shown above in an example room. Regular lightmapping can still be used at the same time as vertex color.
