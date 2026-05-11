# Gamedata

Gamedata refers to the parameters assigned to entities within a .wld

Parameters are saved per entity as **Custom Properties** under the **ma** key

## Workflow

To edit gamedata

1. Select the entity you want to set parameters for
2. Right click to open the Object Context Menu
3. Select **MA Gamedata** to open the parameters

<img width="911" height="638" src="https://github.com/user-attachments/assets/e8139dbf-7a6b-4549-8d99-94d9759d2886" />

This will open Notepad for that entity's parameters. You can set them as key value pairs like the following.

<img width="847" height="545" src="https://github.com/user-attachments/assets/007f0e0d-f34f-4e21-a91f-8bf6abca6615" />

When you are done with your changes, save the file then close Notepad to write your updates back to your Blender scene.

---

## Viewing in World Space

To avoid having to open each entity to view gamedata parameters individually there is a helper under the **MA Toolkit** sidetab called **View in World Space**.

<img width="292" height="288" src="https://github.com/user-attachments/assets/2b282faa-984e-4f2d-a197-0424cad4a755" />

Enabling this tab will draw the gamedata of all nearby entities near the their origin for faster visual debugging.

<img width="515" height="528" src="https://github.com/user-attachments/assets/2488289a-132b-4053-be73-31780103d653" />
