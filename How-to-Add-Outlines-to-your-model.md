# How to Add Outlines to your model

**Note:** Outline support is only available from **Studio Eleven version 1.3** and above.

---

## 1. Prepare Your Model

Before adding outlines, you need to **duplicate the faces** of the meshes you want to outline.

### Duplicate Selected
1. Select the mesh you want to outline.
2. In the Studio Eleven panel, click **Duplicate Selected**.  
   - This duplicates all faces and calculates normals correctly.
   - A notification will appear when the operation is finished.
3. **Important:** If the mesh already has duplicated faces, the operation will be canceled to avoid multiple duplications.

<div style="display: flex; gap: 10px;">
  <img src="https://github.com/user-attachments/assets/83bd220f-ab9b-45ca-8a47-7d88da9b06fd" width="40%" />
  <img src="https://github.com/user-attachments/assets/b20153bf-2fa2-4ce2-a33e-e4d6f0b2eb1e" width="40%" />
</div>

### Check for Duplicated Faces
You can verify if your mesh has duplicated faces in two ways:
- Delete a face; if another face appears, your mesh has duplicates. Undo the deletion afterward.
- Switch to **Vertex Paint** in viewport shading. If the mesh appears red, it has duplicate faces.

<img src="https://github.com/user-attachments/assets/3c3b4dfe-fe94-47c9-82f4-e26e3d7faeb8" width="50%" />

---

## 2. Configure Outline during Xpck Exporter

1. Go to the **Export Menu** → **Outline**.
2. Click **Add New Outline**.

> **Note:** Even if the faces have been duplicated, if the **Outline** parameters are not set during the XPCK export, no outline will be visible in game.

### Outline Parameters
- **Name:** Can be anything; it’s just for identification.
- **Thickness:** Controls how many times the mesh is multiplied to create the outline. Recommended: leave default values.
- **Visibility:**  
  - Lower values → more visible outline (0 = black outlines)  
  - Higher values → less visible
- **Meshes:** Select the meshes you want this outline applied to.  
  - A mesh can only have **one outline parameter**.  
  - You can create multiple outline parameters for different meshes.

|   |   |   |
|---|---|---|
| <img src="https://github.com/user-attachments/assets/bd17e300-e3b0-4051-a401-9d38fd2b83c9" width="150" /> | <img src="https://github.com/user-attachments/assets/29776b9e-3ed9-4360-9d69-eb2a0725f3ce" width="150" /> | <img src="https://github.com/user-attachments/assets/3e55c4cd-a32b-420a-a2fd-bc968ea11093" width="150" /> |

---

## 3 Save your .xpck and try in game

<img src="https://github.com/user-attachments/assets/2a502023-cdc8-49b7-85b4-f7d744ccb475" width="50%" />

## 4. Fix Lighting/Appearance Issues

Sometimes outlines may look bad due to lighting. To fix this:

1. Select the faces that look strange.
2. Delete the faces (duplicates will remain).
3. Reverse the normals of these faces.

> Example: If the mouth looks wrong, remove duplicate faces from the mouth and reverse their normals.  
> If this does not solve the issue, move the faces to another mesh.

<div style="display: flex; gap: 10px;">
  <img src="https://github.com/user-attachments/assets/898a26eb-f252-42a8-8fbe-634a2383b43e" width="350" />
  <img src="https://github.com/user-attachments/assets/b6e69ef1-acde-424e-8834-6bf80f1e13cb" width="350" />
</div>

---

Special Thanks to syko for providing the YKW models used for testing.
