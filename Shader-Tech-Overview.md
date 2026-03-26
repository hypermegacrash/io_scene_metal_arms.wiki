# Shader Tech Overview

This page is intended for graphics engineers working with the engine’s multipass DirectX 8 based shader architecture. It explains how shader indices selected by artists in the DCC tool map to the final shaders compiled into the `.ape` material format.

## Overview

When an artist selects a shader in the DCC tool, it is compiled into multiple shader passes within the material. These passes work together during rendering to produce the final visual result.

A single artist selected shader results in two active shader passes, with a third legacy pass that is disregarded by the renderer.

- Surface Shader
- Light Shader
- Specular Shader ( Cut )

## Surface Shader

The surface shader defines the base visual properties of the material, including:

- Opacity or translucency
- Specular or glossy appearance
- Material blending
- Other surface level effects

When viewed in isolation, the surface shader appears as an unlit representation of the material with all surface effects applied, but without lighting influence.

## Light Shader

The light shader controls how lighting interacts with the surface. This includes:

- Standard lighting response
- Light attenuation and contribution
- Emissive behavior (e.g., self-illumination)

For example, emissive regions such as the morbot surfaces use this pass to produce their characteristic purple glow.

There are six known light shaders, though only five are actively used. The sixth is a fullbright cutout shader that is present in the system but never assigned in practice.

## Specular Shader ( Cut )

The specular shader is a remnant from an earlier stage of development when specular highlights were considered, implemented then dropped and removed.

Although this system was ultimately deprecated, some related variables and structures still exist in the pipeline. These are ultimately never used, simply left over data that was easier to leave in rather than surgically remove from the pipeline.

## Multipass Rendering Model

Metal Arms uses a multipass rendering approach due to hardware limitations of the DirectX 8 era.

The final appearance of a material is determined by combining the results of multiple shader passes. At a high level, this can be approximated as:

`Final Output = Surface Shader * Light Shader`

Each pass contributes a portion of the final image, combining them together achieves the final, desired visual result.

## Shader Compile Flowchart
| Surface Shader Compile | Lighting Shader Compile |
|--------|--------|
| <img src="https://github.com/user-attachments/assets/9cb452e0-a718-43dd-9107-15c1d65289d4" /> | <img src="https://github.com/user-attachments/assets/19328f4a-1dab-4377-82c4-8a648fe7e9ed" /> |






