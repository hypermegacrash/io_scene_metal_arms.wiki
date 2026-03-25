# Shaders ApeTool

## Shader Naming Convention
| Abbreviation | Name / Meaning                          | Notes                              |
|--------------|----------------------------------------|------------------------------------|
| oBASE        | Opaque Base                            |                                    |
| cBASE        | Cutout Base                            |                                    |
| tBASE        | Translucent Base                       |                                    |
| pBASE        | Vertex Alpha Base                      |                                    |
| etBASE       | Emissive Translucent Base              |                                    |
| epBASE       | Emissive Vertex Alpha Base             |                                    |
| ADD_SPEC     | Additive Specular                      | Deprecated                         |
| tLAYER       | Translucent Layer                      |                                    |
| pLAYER       | Vertex Alpha Layer                     |                                    |
| vLAYER       | Vertex Layer                           |                                    |
| rbENV        | Reflection Blend Environment           |                                    |
| LIQUID       | Procedural Layer                       | Water, Lava, etc.                  |
| EMBM         | Environment Mapped Bump Mapping        |                                    |
| TC*          | Texture Channel                        | `*` denotes variable channel index |
| rbSREFLECT   | Dynamic Spherical Reflection           |                                    |

## Shader Table
Assigned with the *shader(nIndex) material star command

### Active Shaders

| Index | Name | Description | Notes |
|------|------|-------------|------|
| 0 | oBASE | Opaque default material.<br> Uses texture TGA alpha channel as a self-illumination mask.<br> Use the same TGA for diffuse and illumination, or another texture as the illumination mask.<br> Does not require the illumination slider. | |
| 1 | cBASE | Texture transparency using alpha clip.<br> White pixels in alpha are opaque, black are fully transparent.<br> No blending between. | Cutout |
| 2 | tBASE | Texture transparency using alpha blending.<br> Supports partial transparency but is not affected by light. | Translucent |
| 6 | oBASE_LERP_tLAYER | Composite transparent layering.<br> Layer1 is alpha-clip transparent and layered over Base. | Used on `GOM_JPad00`, `goshcrate01`, `gosr_corcon`. |
| 7 | cBASE_LERP_tLAYER | Composite + transparent decal overlay on transparent texture.<br> Layer1 uses Base alpha mask as decal overlay. | |
| 9 | oBASE_LERP_vLAYER | Composite vertex blending between two textures using vertex color. | In Blender create Color Attribute named **Alpha**. Black = Base, White = Layer1. |
| 10 | cBASE_LERP_vLAYER | Composite + texture transparency.<br> Same as shader 9 but Layer1 uses Base alpha mask. | |
| 11 | oBASE_LERP_pLAYER | Default composite material.<br> Layer1 overlays Base and uses its own alpha channel for transparency.<br> Supports vertex alpha fade. | On GameCube Layer1 incorrectly renders the detail map in the Base layer. |
| 12 | cBASE_LERP_pLAYER | Composite cutout + alpha layer. | |
| 15 | oBASE_ADD_rbENV | Reflective texture using environment map.<br> Reflection amount controlled by diffuse alpha channel. | `demorefl.tga` commonly used. |
| 16 | etBASE_ADD_rbENV | Reflective + transparency.<br> Similar to shader 15 but alpha channel controls transparency like shader 2. | |
| 18 | ADD_BASE | Emissive transparency. | |
| 19 | oBASE_ADD_rbSREFLECT | Real-time environment reflection shader. | |
| 21 | LIQUID_ENV | Water shader (environment only).<br> Diffuse behaves as environment map and uses liquid shader.<br> Supports vertex alpha transparency. | |
| 22 | LIQUID_LAYER_ENV | Water shader with environment reflection + UV mapped diffuse. | |
| 23 | LIQUID_TEXTURE | Water shader using UV-mapped diffuse only (no environment map). | |
| 24 | LIQUID_MOLTEN_1LAYER | Molten liquid shader. | Broken on GameCube. |
| 25 | LIQUID_MOLTEN_2LAYER | Molten liquid shader with two layers. | |
| 26 | oBASE_LERP_tLAYER_ADD_rbENV | Composite layer + environment reflection. | |
| 27 | oBASE_LERP_vLAYER_ADD_rbENV | Vertex blend composite + environment reflection. | |
| 28 | oBASE_LERP_pLAYER_ADD_rbENV | Alpha layer composite + environment reflection. | |
| 29 | pBASE | Texture blending with vertex alpha transparency. | Used by `gowj_smoke`.<br> Essentially shader 2 with vertex alpha. |
| 31 | ADD_vBASE | Transparent fullbright shader with vertex alpha transparency. | Commonly used for special effects. |

### Deprecated Shaders

| Index | Name | Description | Notes |
|------|------|-------------|------|
| 3 | obsBASE | Early Opaque Blend Specular shader. | Remaps to oBASE ( Shader 0 ) |
| 4 | beoBASE | Early Blend Emissive Opaque with Specular Highlights shader. | Remaps to oBASE ( Shader 0 ) |
| 5 | etbsBASE | Early Emissive Translucent Blended Specular shader. | Not remapped properly, closest to tBASE ( Shader 2 ) |
| 8 | tBASE_LERP_tLAYER | Early specular shader. | In composites may cause Layer1 to disappear. |
| 13 | oBASE_MOD_SHADOWMAP | Deprecated. | |
| 14 | cBASE_MOD_SHADOWMAP | Deprecated. | |
| 17 | oBASE_ADD_rbENV_MOD_SHADOWMAP | Deprecated. | |
| 20 | tBASE_vALPHA | Likely programming error; never assigned in PASM. | |
| 30 | epbsBASE | Deprecated early specular shader. | Used on agent shhhh `GCDShhhhh00`. |