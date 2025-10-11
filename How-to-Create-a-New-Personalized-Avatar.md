# Purpose

Set up a new character from [Character Creator](https://www.reallusion.com/character-creator/), prepare it for export, and then import into Unity.

# Requirements

* Unity Editor  
* [Character Creator 4 license](https://www.reallusion.com/character-creator/)  
  * Package with appropriate assets  
  * Headshot Pro license  
  * Photo of a participant

# Steps

1. Load portrait image to Character Creator: Headshot Pro  
   * Photo requirements: [CC Headshot Manual](https://manual.reallusion.com/Headshot_for_CC/ENU/1.0/ID_PG_Pro.html)
<img width="575" height="686" alt="image" src="https://github.com/user-attachments/assets/d78d244e-ed9f-4c59-bb24-cdb3f0279d7a" />

2. Utilize Shape Adjustment to match generated character with the portrait  
<img width="975" height="423" alt="image" src="https://github.com/user-attachments/assets/72294972-81ed-4803-8210-97293a026d58" />

3. Configure Texture Adjustment set up character’s skin  
   * Face and Eyelid mask may require specific settings to avoid visual artifacts  
     1. Use *Delight* Face Mask to remove highlight on the character’s face  
     2. There may be visual artifacts if the participant is wearing eye makeup. Test different Eyelid Mask to remove artifacts and apply makeup assets to restore the makeup.  
4. Apply clothing and skin assets as needed  
   * NOTE: Ensure any custom assets are placed in the following local folder on your Windows machine: C:\Users\Public\Documents\Reallusion\Reallusion Custom\Cloth\Others
   * This includes Clothing, Accessory and Hair assets.
5. As appropriate, select the clothing assets in the *Scene* tab, and then enable *Smooth Mesh* in the *Modify* tab to improve appearance.  
6. Set FacialProfileEditor/Viseme setting to *1:1 Direct*  
<img width="416" height="648" alt="image" src="https://github.com/user-attachments/assets/1ad64563-6400-4aee-911b-8d6659191f49" />

7. Export with following settings  
   * File/Export/FBX/ClothedCharacter  
<img width="975" height="710" alt="image" src="https://github.com/user-attachments/assets/ab4ae8e5-ef51-47de-9c83-7b6a3fceb8cf" />

   * Target Tool Preset: Select Unity 3D and FBX Options, Mesh
   * Other Settings: Ensure options checked as in the image; *Use Subdivided Mesh* checked to apply smoothing to the exported assets
   * *Convert Skinned Expressions to Morphs* must be enabled to export viseme blendshapes  
     1. *Mouth Open as Morph* must be disabled. Exporting with both options enabled will create duplicate sets of blendshapes.  
   * Make sure the export path is set to an empty folder.

# How to Import to Unity

1. Install [Character Creator Plugin](https://www.reallusion.com/auto-setup/unity/download.html) in the Unity Editor  
2. Import the exported CC character asset folder into the Unity project \Assets by drag-and-drop.  
3. Open CC plugin window: *Reallusion/ImportCharacters*  
4. Select the imported character from the list on the left side of the window, select quality options, and then click *Build Materials* to process the shaders and materials.

Note: Hair assets may appear white and shiny depending on Unity’s lighting settings. To fix this, select the material of the affected asset and enable *Receive SSR Transparent*.
