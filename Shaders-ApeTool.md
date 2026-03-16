# Shaders ApeTool

Assigned with the *shader(nIndex) material star command

| Index | Name | Description | Notes |
|------|------|-------------|------|
| 0 | oBASE | Opaque default material. Uses texture TGA alpha channel as a self-illumination mask. Use the same TGA for diffuse and illumination, or another texture as the illumination mask. Does not require the illumination slider. | Variants: oBase (Opaque), cBase (Cutout), tBase (Translucent), pBase (Vertex Alpha), etBase (Emissive Translucent), epBase (Emissive Vertex Alpha), ADD_SPEC (Deprecated), tLAYER (Translucent layer), pLAYER (Vertex Alpha layer), vLAYER (Vertex layer), rbENV (Reflection blend environment), liquid (Procedural layer like water/lava), EMBM (Environment mapped bump mapping), TC* (Texture channel), rbSREFLECT (Dynamic spherical reflection). |
| 1 | cBASE | Texture transparency using alpha clip. White pixels in alpha are opaque, black are fully transparent. No blending between. | Cutout |
| 2 | tBASE | Texture transparency using alpha blending. Supports partial transparency but is not affected by light. | Translucent |
| 3 | obsBASE | Deprecated early specular shader. Remaps to oBASE | Opaque Blend Specular |
| 4 | beoBASE | Deprecated early specular shader. Remaps to oBASE | Blend Emissive Opaque with Specular Highlights |
| 5 | etbsBASE | Deprecated early specular shader. | Emissive Translucent Blended Specular |
| 6 | oBASE_LERP_tLAYER | Composite transparent layering. Layer1 is alpha-clip transparent and layered over Base. | Used on `GOM_JPad00`, `goshcrate01`, `gosr_corcon`. |
| 7 | cBASE_LERP_tLAYER | Composite + transparent decal overlay on transparent texture. Layer1 uses Base alpha mask as decal overlay. | |
| 8 | tBASE_LERP_tLAYER | Deprecated early specular shader. | In composites may cause Layer1 to disappear. |
| 9 | oBASE_LERP_vLAYER | Composite vertex blending between two textures using vertex color. | In Blender create Color Attribute named **Alpha**. Black = Base, White = Layer1. |
| 10 | cBASE_LERP_vLAYER | Composite + texture transparency. Same as shader 9 but Layer1 uses Base alpha mask. | |
| 11 | oBASE_LERP_pLAYER | Default composite material. Layer1 overlays Base and uses its own alpha channel for transparency. Supports vertex alpha fade. | On GameCube Layer1 incorrectly renders the detail map in the Base layer. |
| 12 | cBASE_LERP_pLAYER | Composite cutout + alpha layer. | |
| 13 | oBASE_MOD_SHADOWMAP | Deprecated. | |
| 14 | cBASE_MOD_SHADOWMAP | Deprecated. | |
| 15 | oBASE_ADD_rbENV | Reflective texture using environment map. Reflection amount controlled by diffuse alpha channel. | `demorefl.tga` commonly used. |
| 16 | etBASE_ADD_rbENV | Reflective + transparency. Similar to shader 15 but alpha channel controls transparency like shader 2. | |
| 17 | oBASE_ADD_rbENV_MOD_SHADOWMAP | Deprecated. | |
| 18 | ADD_BASE | Emissive transparency. | |
| 19 | oBASE_ADD_rbSREFLECT | Real-time environment reflection shader. | |
| 20 | tBASE_vALPHA | Likely programming error; never assigned in PASM. | |
| 21 | LIQUID_ENV | Water shader (environment only). Diffuse behaves as environment map and uses liquid shader. Supports vertex alpha transparency. | |
| 22 | LIQUID_LAYER_ENV | Water shader with environment reflection + UV mapped diffuse. | |
| 23 | LIQUID_TEXTURE | Water shader using UV-mapped diffuse only (no environment map). | |
| 24 | LIQUID_MOLTEN_1LAYER | Molten liquid shader. | Broken on GameCube. |
| 25 | LIQUID_MOLTEN_2LAYER | Molten liquid shader with two layers. | |
| 26 | oBASE_LERP_tLAYER_ADD_rbENV | Composite layer + environment reflection. | |
| 27 | oBASE_LERP_vLAYER_ADD_rbENV | Vertex blend composite + environment reflection. | |
| 28 | oBASE_LERP_pLAYER_ADD_rbENV | Alpha layer composite + environment reflection. | |
| 29 | pBASE | Texture blending with vertex alpha transparency. | Used by `gowj_smoke`. Essentially shader 2 with vertex alpha. |
| 30 | epbsBASE | Deprecated early specular shader. | Used on agent shhhh `GCDShhhhh00`. |
| 31 | ADD_vBASE | Transparent fullbright shader with vertex alpha transparency. | Commonly used for special effects. |