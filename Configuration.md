# Configuration #

## Experimental Feature (0.6+) ##

### Model View Screen ###

To open the screen, you'd first set the key bind of `Open Model View GUI`. 

<img decoding="async" src="https://github.com/xTracr/RealCamera/assets/57320980/85a993db-5596-48dd-8774-c8bee983b6ca" width="70%">

In this screen, you can drag the mouse with its left button held to rotate, right button drag to translate, and scroll the mouse to zoom in or out. Meanwhile, you can scroll with left Alt held to toggle the layers of the plane selected. 

You can run `/realcamera config listAll` command to view all saved lists of indexes and run `/realcamera config delete <name>` to delete a specific list.  

## Compatibility Category (Will be deprecated in future 0.6+ versions) ##

<img decoding="async" src="https://github.com/xTracr/RealCamera/assets/57320980/66bf4a3a-16ff-44b8-a987-b0ac5fe1697f" width="70%">

### Mod Model Compat ###

These three options only apply in `Binding Mode`.  
If `Mod Model Compat` is enabled, the game will try to find the corresponding model part of the model mod based on `Mod Model Part` and `Model Mod ID` values. If the game fails to find it, it will automatically use the config in `Binding Mode` category.  
The following are the valid values for `Model Mod ID` and `Mod Model Part`. (**Please note the capitalization**)  
| Model Mod ID | Mod Model Part | Mod Loader | Supported Versions | Notes |
| :----------: | :------------- | :--------: | :------- | :---- |
| `minecraft` | head<br>hat<br>body<br>leftArm<br>rightArm<br>leftLeg<br>rightLeg<br>leftSleeve<br>rightSleeve<br>leftPants<br>rightPants<br>jacket | `fabric`<br>`forge` | `realcamera`: `>=0.4.0-alpha`<br>`minecraft`: `*` | |
| `epicfight` | Root<br>Thigh_R<br>Thigh_L<br>Leg_R<br>Leg_L<br>Knee_R<br>Knee_L<br>Torso<br>Chest<br>Head<br>Shoulder_R<br>Shoulder_L<br>Arm_R<br>Arm_L<br>Hand_R<br>Hand_L<br>Tool_R<br>Tool_L<br>Elbow_R<br>Elbow_L | `forge` | `realcamera`: `>=0.4.1-alpha`<br>`minecraft`: `1.18.2`<br>`epicfight`: `>=18.2.2-beta` | |  

> Note: Sometimes you may need to adjust the camera offset yourself.

> **If you would like to bind the camera to a model part whose mod is not listed above, you can contact the author to [make it compatible with Real Camera](https://github.com/xTracr/RealCamera/wiki/Compatible-With-Real-Camera)!**

## Disable Settings Category ##

WIP