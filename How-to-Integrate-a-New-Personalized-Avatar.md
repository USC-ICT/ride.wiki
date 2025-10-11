# Purpose

Leverage the TAC-Twin framework for rapid personalized avatars to set up a custom exported character from Character Creator for use as an addressable asset in the example TAC-Twin AvatarTestbed standalone release.

# Requirements

* Refer to [How to Create a New Personalized Avatar](https://github.com/USC-ICT/ride/wiki/How-to-Create-a-New-Personalized-Avatar/)  
* Clone *ride* GitHub project or download Source code from latest [TAC-Twin Release](https://github.com/USC-ICT/ride/releases/)

# Steps

1. Launch runUnity.bat from ...\USC-ICT\ride\TAC-Twin\AvatarSetup
2. Per [How to Create a New Personalized Avatar](https://github.com/USC-ICT/ride/wiki/How-to-Create-a-New-Personalized-Avatar#how-to-import-to-unity),  copy CharacterCreator exported avatar folder to AvatarSetup\Assets
3. Reallusion menu -> CC/iC Importer
   * Recommend *HQ Materials* instead of *Basic Materials*
   * Ensure *Bake Separate Prefab* selected
4. Click *Build Materials* button
5. Once complete, select the custom avatar prefab
   * Add Portrait Texture component from inside the Inspector
   * Drag photo used to create CC avatar to Portrait field  
<img width="596" height="94" alt="image" src="https://github.com/user-attachments/assets/a9d32f10-271d-4675-8beb-19d1042239b6" />

6. In the Inspector for the custom avatar prefab, check Addressable
7. Click Select button next to checkbox
8. In the Addressables Groups listing, right click the custom avatar prefab entry -> Simplify Addressable Names
   * Create a custom label for the avatar
   * Assign CC_Character and custom avatar labels to the prefab.
9. Ride menu -> Addressables -> Configure Prefabs
10. Ride menu -> Addressables -> Generate Portrait Prefabs
11. Ride -> Addressables -> Build and Sync -> Build Addressables
12. Download and unzip latest [TAC-Twin Release](https://github.com/USC-ICT/ride/releases/)
13. Copy the following custom Addressables config files from this location: C:\Users\<user>\AppData\LocalLow\USC-ICT\PersonalizedAvatars\Addressables\6000.0.27f1\HDRP\StandaloneWindows64
   * catalog_0.2.hash
   * catalog_0.2.json
14. Add them to this location:
<unzipped_folder>\PersonalizedAvatars_Data\StreamingAssets\aa\Addressables\6000.0.27f1\HDRP\StandaloneWindows64
15. Run PersonalizedAvatars.exe
16. Main menu, confirm custom avatar portrait present in the lineup
17. Select the custom avatar as Passenger and choose from a Generic alternative
18. Select Single Session 
19. Click Load Characters
20. Click Start
21. Wait for cross fixation screen to transition to avatar likeness input screen
22. Sequence transitions to inside of Humvee, with avatar in front passenger seat
  * WARNING: Humvee sequence involves graphic IED event with sustained, major injury to the front passenger
23. Once complete, sequence fades to black and returns to the main menu 