# How to Add Collisions to your map

**Note:**
- Auto collision generator support is only available from **Studio Eleven version 1.3** and above.
- Auto collision generator is currently designed to work on **Inazuma Eleven Go**, **Inazuma Eleven Go Chrono Stone**, and **Inazuma Eleven Go Galaxy**.
- It is also possible to make it work for **Yo-kai Watch 1** and **Yo-kai Watch 2** by performing manual modifications. See the dedicated section below for more details.

---

## 1. Why You Need Collisions

A map needs two types of collision to work properly in-game:

- **Floor Collision:** Without it, the moment you start moving on the map, you'll fall straight into the void.
- **Wall Collision:** Without it, walking outside the boundaries of your ground meshes will also make you fall into the void, since there's nothing stopping the character from stepping off the edge.

---

## 2. Generate Collisions Automatically

Studio Eleven can generate collision meshes for you directly from your existing geometry, instead of having to build them by hand.

### Create Floor Collision

1. Select the mesh that represents the ground/floor of your map.
2. Right-click to open the **Context Menu**.

    <img width="40%" alt="image" src="https://github.com/user-attachments/assets/2c7b3dff-a7da-4f95-84c5-3c27c6469586" />

3. Click **Create Floor Collision**.
4. A dialog will appear asking for **Thickness** — leave the default value unless you have a specific reason to change it.

    <img width="40%" alt="image" src="https://github.com/user-attachments/assets/c3a524d8-b30f-4faf-97d2-6d161e9eb360" />

> **Important:** This process must be repeated for every ground or floor mesh on your map that you want the player to be able to walk on.

### Create Wall Collision

1. Select the mesh that represents a wall or a vertical boundary of your map.
2. Right-click to open the **Context Menu**.

    <img width="40%" alt="image" src="https://github.com/user-attachments/assets/2018be98-c325-4ee7-b92b-bec60f1d32a2" />

3. Click **Create Wall Collision**.
4. A dialog will appear asking for **Wall Height** — leave the default value unless your map has unusual proportions.

    <img width="40%" alt="image" src="https://github.com/user-attachments/assets/71526fd6-47dd-4ca1-aa88-0d17f53595ea" />

> **Important:** This process must be repeated for every wall or vertical boundary mesh on your map where you want to prevent the player from walking through or falling off the edge.

> **Note:** Both operators duplicate the selected mesh, so your original visual mesh is never modified. The new collision mesh is created as a separate object, named automatically (`_col1`, `_col2`... for floors, `_kabe1`, `_kabe2`... for walls).

---

## 3. Adding Collisions Manually

If you prefer to create custom collision boundaries or build them from scratch instead of using the automatic generation tools, you can configure them manually.

- **Create a Mesh:** Add a mesh in Blender to serve as your collision floor or wall. Ensure that the geometry is properly triangulated before exporting to prevent errors.
- **Follow Naming Conventions:** To stay organized, name your collision objects appropriately (for example, using suffixes like `_col` for floors or `_kabe` for walls).
- **Configure Object Properties:** Select your manual collision mesh, navigate to the **Object Data Properties** tab, find the **Level 5 panel**, and change the **Mesh Type** option to **Collision**. This step is required for the game engine to recognize the mesh as a collision boundary.

<img width="337" height="230" alt="image" src="https://github.com/user-attachments/assets/a60ce509-bca7-4330-a628-4660b9019874" />

---

## 4. Setup Collisions for Yo-kai Watch

For **Yo-kai Watch 1** and **Yo-kai Watch 2**, you can use the automatic generator or manual methods, but you must manually configure specific material names on your collision meshes for them to function in-game:

- **Floor Collision:** The floor collision mesh must have a material assigned and named `mapName.sndXX-sdwXX` (where `XX` is a two-digit number and `mapName` is your map's internal code, such as `t101i01.snd01-sdw01`).

<img width="20%" alt="image" src="https://github.com/user-attachments/assets/6acd4ea8-5e06-4bfd-936f-ae4a72039497" />

- **Wall Collision:** The wall collision mesh must have a material assigned and named `mapName.col-` (for example: `t101i01.col-`).

<img width="20%" alt="image" src="https://github.com/user-attachments/assets/82772781-7b6d-47ba-9008-36ff9c32f7a6" />

---

## 5. Save your .xc and try in game

Once all your collision meshes are done, export your map as usual through the **XPCK Exporter**. When exporting the `.xc` file, set the type to either **object transparent** or **map**. Both options work.

<img width="40%" src="https://github.com/user-attachments/assets/a09dcc20-8d29-4d32-be07-b091957690a5" />

## 6. Ingame test

<img width="320" height="191" alt="20260820-2043-35 8756198-ezgif com-video-to-gif-converter" src="https://github.com/user-attachments/assets/2d8ce0c1-f5ad-4cb3-b5b9-5e668abf123f" />