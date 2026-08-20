# How to Add Collisions to your map

**Note:**
- Auto Collision Generator support is only available from **Studio Eleven version 1.3** and above.
- Automatic collision generation is only supported on games where collisions are handled through **PRM-type meshes**: **Inazuma Eleven Go**, **Inazuma Eleven Go Chrono Stone**, and **Inazuma Eleven Go Galaxy**.

---

## 1. Why You Need Collisions

A map needs two types of collision to work properly in-game:

- **Floor Collision:** Without it, the moment you start moving on the map, you'll fall straight into the void.
- **Wall Collision:** Without it, walking outside the boundaries of your ground meshes will also make you fall into the void, since there's nothing stopping the character from stepping off the edge.

Both are required for a playable map, even if the visual mesh looks complete.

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

### Create Wall Collision

1. Select the mesh that represents a wall or a vertical boundary of your map.
2. Right-click to open the **Context Menu**.

    <img width="40%" alt="image" src="https://github.com/user-attachments/assets/2018be98-c325-4ee7-b92b-bec60f1d32a2" />

3. Click **Create Wall Collision**.
4. A dialog will appear asking for **Wall Height** — leave the default value unless your map has unusual proportions.

    <img width="40%" alt="image" src="https://github.com/user-attachments/assets/71526fd6-47dd-4ca1-aa88-0d17f53595ea" />

> **Note:** Both operators duplicate the selected mesh, so your original visual mesh is never modified. The new collision mesh is created as a separate object, named automatically (`_col1`, `_col2`... for floors, `_kabe1`, `_kabe2`... for walls).

---

## 3. What Happens Automatically

You don't need to configure anything manually after generating a collision mesh — the operator takes care of it:

- The duplicated mesh has its **materials removed**, since collision meshes don't need textures.
- The geometry is **strictly triangulated**, to avoid export errors later.
- The mesh's **Mesh Type** (in the Level 5 panel, under Object Data Properties) is automatically set to **Collision**.

> **Important:** If you ever create a collision mesh manually instead of using the automatic operators, don't forget to set the **Mesh Type** to **Collision** yourself in the Level 5 panel. Otherwise, the game won't recognize it as a collision mesh.

<img width="337" height="230" alt="image" src="https://github.com/user-attachments/assets/a60ce509-bca7-4330-a628-4660b9019874" />

---

## 4. Repeat for Every Ground and Boundary

- Run **Create Floor Collision** on every mesh that a character can walk on.
- Run **Create Wall Collision** on every mesh that should stop the character from walking off the map.

If part of your map is missing a floor or wall collision, players will fall into the void as soon as they reach that area.

---

## 5. Save your .xc and try in game

Once all your collision meshes are done, export your map as usual through the **XPCK Exporter**. When exporting the `.xc` file, set the type to either **object transparent** or **map** — both options work.

<img width="40%" src="https://github.com/user-attachments/assets/a09dcc20-8d29-4d32-be07-b091957690a5" />

## 6. Ingame test

<img width="320" height="191" alt="20260820-2043-35 8756198-ezgif com-video-to-gif-converter" src="https://github.com/user-attachments/assets/2d8ce0c1-f5ad-4cb3-b5b9-5e668abf123f" />
