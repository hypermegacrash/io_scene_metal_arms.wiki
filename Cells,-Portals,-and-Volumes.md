## Cells, Portals, and Volumes

### Cells

A **cell** is a convex 3D shape, ( usually a cube ) that defines an enclosed area of space in the level.
When the camera is inside a cell, the engine renders the contents within that cell such as level terrain, bots, etc.

Cells are the foundation of FANG’s visibility and rendering system.

#### Workflow

A cell is most common created by adding a cube and scaling it's faces to the dimensions of a section of your level.

In general you will want to balance the number of cells in your level accordingly as such to render as little level terrain required from any camera position. The less level terrain you need to render the more performant your level will be.

The cell name must be prefixed with


```
cell_
```

### Portals

Cells can be connected together using **portals**.

A portal acts like a visibility window between two cells

* If the camera can see through a portal, the connected cell becomes visible and is rendered.
* The engine then continues checking portals inside that newly visible cell.
* This process happens recursively until there are no additional visible portals.

This allows the engine to efficiently render only the areas potentially visible to the player.

#### Workflow

A portal is created by creating a spline with 4 points representing each vertex of the portal to create a plane that lies on the face of two adjacent cells.

The portal name must be prefixed with


```
port_
```

#### Example

If Cell A connects to Cell B, and Cell B connects to Cell C

* Standing in Cell A renders Cell A.
* Looking through the portal into Cell B renders Cell B.
* If Cell C is visible through a portal in Cell B, Cell C is also rendered.

### Volumes

A **volume** is a collection of up to **16 cells**.

In practice, most volumes contain only a single cell.

#### Default Behavior

If a cell is created in the DCC tool and is **not assigned to a volume**, it will automatically be grouped into its own unique volume.

Two adjacent cells whose faces touch on the same plane will automatically create a portal between them called an `auto portal`. If a portal has been manually placed by a level designer, the manual portal will be used instead.

#### Volume Visibility Behavior

When the camera is inside a cell

* The engine renders **every cell within the same volume**, even if those cells are not connected through portals.

This can be used to force visibility between disconnected areas.

#### Example Use Case

A designer could place

* An outdoor vista cell
* A distant skyline cell

inside the same volume so both render simultaneously, even without portal connections.

#### Slop Bucket

There is an always rendered volume called the slop bucket. This volume contains all the level terrain that was not grouped within a cell. It is NOT recommended to have level terrain outside of a volume. As standing outside of any cell within a level will start a countdown timer than when finished will force the player to respawn.

#### Workflow

By default each cell will be grouped into it's own unique volume.

To group multiple cells into the same volume

1. Place all desired cell objects into a collection.
2. Prefix the collection name with

```
cell_
```

The exporter will then index all cell objects in that collection into the same volume.

## Debug Visualization

`Jaws` includes a cell visualization mode where each cell is displayed using a distinct debug color. Cells that are contained within the same volume will use the same color. However because the visualization palette is limited to 8 colors, colors are reused across different volumes. Two cells sharing the same color may not be connected or related while others might be. In practice these same colored cells that belong to different volumes are spaced far enough apart.

Jaws will also render portals as flashing quads, portal colors come in 2 flavors.

* Red - Manually placed portal created by a level designer in the DCC Tool
* Yellow - Auto Portal created automatically by the PASM compiler

### Example

The three dark blue cells belong to the same volume.

<img width="605" height="489" alt="image" src="https://github.com/user-attachments/assets/06722718-e31e-473c-81ae-b5fd07bf0b5b" />

