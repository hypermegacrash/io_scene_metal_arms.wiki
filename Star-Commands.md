# Star Commands

Star Commands are parameters assigned via the names of Objects, Materials, Portals, etc in the DCC Tool. Each one has a specific set of commands as listed below.

## Star Command Materials
Assigned as a suffix to Material Names
| Name        | Parameters                                                                 | Example Value | Description |
|-------------|-----------------------------------------------------------------------------|---------------|-------------|
| *id         | (nID)                                                                       |               | Material IDs are used for certain special effects like *anim, *scroll, etc. |
| *collid     | (nID)                                                                       |               | Clamped between 1–63 |
| *order      | (nOrderNum)                                                                 |               | Texture drawing order |
| *shader     | (nShaderIndex)                                                              |               | View Shader Page |
| *motif      | (nMotifID)                                                                  |               | 2–8 = Red flame effect (broken on GC)<br> 10–16 = Flickering lights 1 (broken on GC)<br> 18–24 = Flickering lights 2<br> 26–32 = Subtle pulsing lights (broken on GC)<br> 34–40 = Slow pulsating lights<br> 42–48 = Medium pulsating lights<br> 50–56 = Fast pulsating lights<br> 58–64 = Extremely fast pulsating lights<br> If editing in 3ds Max there are 6 parameters but only nDiffuseMotifID and bUseDiffuseColor should be used. |
| *anim       | (nNumTexFrames, fFramesPerSec)                                              |               |             |
| *rotate     | (fDeltaUVRotationPerSec, vRotateAroundU, vRotateAroundV)                    |               |             |
| *scroll     | (nXDirection, fXSpeed, nYDirection, fYSpeed)                                 |               | Scrolls texture along X and/or Y axis<br> 1 = forward, -1 = reverse, 0 = none<br> Larger speed values scroll slower. |
| *z          | (nZTugValue)                                                                |               | Prevents z-fighting by drawing texture over everything behind it |
| *coll       | (bPlayer, bNPC, bObstructLineOfSight, bThinProjectiles, bThickProjectiles, bCamera, bObjects, bWalkable, bObstructSplashDamage, bCDebris, bVehicles, bHover) | | Set each variable to 0 (false) or 1 (true) |
| *noascroll  | NONE                                                                        |               |             |
| *tint       |                                                                             |               | Tints the material based on the diffuse color |
| *writez     | NONE                                                                        |               |             |
| *nomeshtint | NONE                                                                        |               | Material will not be tinted according to diffuse color |
| *bumptile   | (fBumpMapTileFactor)                                                        |               |             |
| *detailtile | (fDetailMapTileFactor)                                                      |               | Tiling amount of detail map |
| *light      | (R, G, B, I)                                                                |               |             |
| *nodraw     | NONE                                                                        |               | Material is not rendered and does not block lighting |
| *notinlm    | NONE                                                                        |               | Not part of lightmaps |
| *nolmblock  | NONE                                                                        |               | Will not be used during lightmapping |
| *nolmuse    | NONE                                                                        |               | Will not be used during lightmapping |
| *vertrad    | NONE                                                                        |               |             |
| *noshadows  | NONE                                                                        |               | Prevents material from receiving dynamic entity shadows |
| *eangle     | (nAffectAngle)                                                              |               | Visible only from certain angles to simulate bloom. Angle defines FOV of visibility cone. |
| *tangle     | (nAffectAngle)                                                              |               | Same as *eangle but based on triangle normals of assigned polygons |
| *surf       | (nSurfaceType)                                                              |               | Surface material type<br> 0=Default<br> 1=Concrete<br> 2=Metal<br> 3=Metal grate<br> 4=Dirt<br> 5=Rock<br> 6=Glass<br> 7=Composite<br> 8=Electronics<br> 9=Junk<br> 10=Water<br> 11=Goop<br> 12=Acid<br> 13=Force field<br> Types 11–13 cause grenades to explode on impact. |
| *react      | (nReactType)                                                                |               | Surface reaction type<br> 0=Default<br> 1=Slippery |

## Star Command Objects
Assigned as a suffix to obj_* names
| Name           | Parameters | Example Value | Description |
|----------------|-----------|---------------|-------------|
| *postery       | NONE      |               | Always face the camera on object's local Y axis |
| *posterx       | NONE      |               | Always face the camera on object's local X axis |
| *posterz       | NONE      |               | Always face the camera on object's local Z axis |
| *nocoll        | NONE      |               | No collisions |
| *nofog         | NONE      |               | DEPRECATED |
| *nolight       | NONE      |               |             |
| *culldist      | (fCullDist) |             | Max distance the object can be viewed from |
| *tint          | (R, G, B) |               |             |
| *sort          | NONE      |               | DEPRECATED |
| *nodraw        | NONE      |               | Makes object invisible and does not block lightmaps |
| *acceptlm      | NONE      |               | Include in lightmaps (APE props only) |
| *vertrad       | NONE      |               | Use vertex radiosity |
| *acceptshadows | NONE      |               | Receives dynamic entity shadows |
| *castshadows   | NONE      |               | Cast dynamic shadow onto terrain |
| *dynamic       | NONE      |               | Dynamic object, does not cast shadows on lightmaps |
| *nolmuse       | NONE      |               |             |
| *lightperpixel | NONE      |               | Object lighting calculated per pixel |

## Star Command Lights
Assigned as a suffix to the names of lights
| Name          | Parameters | Example Value | Description |
|---------------|-----------|---------------|-------------|
| *self         | NONE      |               | Allows light to illuminate the mesh it's parented to |
| *castshadows  | NONE      |               | Causes affected entities to cast shadows (often used with sun light) |
| *scalecorona  | (fCoronaScale) |         |             |
| *fadingcorona | (szCoronaTexture) |      |             |
| *corona       | (szCoronaTexture) |      |             |
| *perpixel     | (NONE) or (szCoronaTexture) |         |             |
| *onlyppmesh   | NONE      |               |             |
| *onlydynamic  | NONE      |               |             |
| *lm           | NONE      |               | Used for lightmapping and lighting dynamic entities |
| *uniquelm     | NONE      |               |             |
| *onlylm       | NONE      |               | Only affects level geometry and is discarded after PASM lightmapping |
| *noterrain    | NONE      |               |             |
| *id           | (nLightID) |              |             |
| *motif        | (nMotifID) |              |             |

## Star Command Portals
Assigned as a suffix to port_* portal names

| Name    | Parameters | Description |
|---------|-----------|-------------|
| *mirror | NONE      | Broken, non functional and likely chance to crash game |
| *sound  | NONE      | Breaks portal rendering and does not block sound |
| *oneway | NONE      | Broken, crash the game on level load |
| *anti   | NONE      | Act as an occluder, will not render the contents of the cell on the other side of the portal |
