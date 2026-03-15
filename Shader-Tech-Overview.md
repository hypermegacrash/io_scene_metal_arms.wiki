# Shader Tech Overview

This page is targeted at engineers working with the engine's underlying multipass, DX8 shader architecture and how shaders indices chosen by the artist in the DCC tool map to the final shader used in the compiled .ape format.

The shader an artist selects in the DCC tool becomes 2 different shaders ( 3 counting the cut specular shader pass ) compiled into the material.

Surface Shader - Visual appearance of the material, whether it is opaque, shiny, translucent, blending between different mats, etc. When isolated appears as an unlit representation of the surface with all the fancy graphical effects applied.

Light Shader - Lighting influence pass, can be self illuminating if the texture has some emissive properties itself such as the morbot region where some surfaces has a purple glow.

Specular Shader - Holdover from earlier point in development where specular shaders were considered, implemented then dropped but some variables still remain.

There are 6 known light shaders, only 5 are used with the last one being a fullbright cutout shader that never gets assigned.

This multi pass rendering system exists because of hardware limitations, the rough formula as follows is 

`lighting shader * surface shader = final look`

| Surface Shader Compile | Lighting Shader Compile |
|--------|--------|
| <img src="https://github.com/user-attachments/assets/9cb452e0-a718-43dd-9107-15c1d65289d4" /> | <img src="https://github.com/user-attachments/assets/19328f4a-1dab-4377-82c4-8a648fe7e9ed" /> |






