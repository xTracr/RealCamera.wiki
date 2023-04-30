# Configuration #

## For users of 1.19.2 ##

**(or those who wish to modify the config file)**  
The config screen in version 1.19.2 may not work properly, and we will not fix it. Therefore, the only way to configure `Real Camera` is by modifying the config file directly.  
To do so, navigate to `YourMCVersionDirectory\config\realcamera.json`. We recommend creating a backup copy of the file if you have previously modified it, as it may be reset when the game fails to load or save it.

#### Save and Load ####

There are no dedicated keys or buttons for loading, but you can press the `Toggle Camera` key to load the current `realcamera.json` file. Any changes you make to the config (such as adjusting the camera offset) will be automatically saved by the game.

## Compatibility Category ##

### Overview ###

<img decoding="async" src="https://user-images.githubusercontent.com/57320980/235302570-71b5d000-39c0-4b22-99e8-9ea4998d809c.png" width="70%">

`Compatibility` category is divided into two parts. The first part consists of `Mod Model Compat`, `Model Mod ID`, and `Mod Model Part`, while the second part includes the remaining options.  
The options in the second part will only appear if the corresponding mod is installed.  
While it is recommended to keep these options enabled, they may occasionally result in unexpected conflicts. Therefore, we have included them in the config to provide users with more control and flexibility.

### Mod Model Compat ###

These three options only apply in `Binding Mode`.
If the Mod Model Compat option is enabled, the game will try to find the corresponding model part of the model mod based on `Mod Model Part` and `Model Mod ID` values. If the game fails to find it, it will automatically use the config in `Binding Mode` category.  
The following are the valid values for `Model Mod ID` and `Mod Model Part`. (**Please note the capitalization**) 
| Model Mod ID | Mod Model Part | Mod Loader | Supported Versions | Notes |
| :----------: | :------------- | :--------: | :------- | :---- |
| `minecraft` | head<br>hat<br>body<br>leftArm<br>rightArm<br>leftLeg<br>rightLeg<br>leftSleeve<br>rightSleeve<br>leftPants<br>rightPants<br>jacket | `fabric`<br>`forge` | `realcamera`: `>=0.4.0-alpha`<br>`minecraft`: `*` | |
| `epicfight` | Root<br>Thigh_R<br>Thigh_L<br>Leg_R<br>Leg_L<br>Knee_R<br>Knee_L<br>Torso<br>Chest<br>Head<br>Shoulder_R<br>Shoulder_L<br>Arm_R<br>Arm_L<br>Hand_R<br>Hand_L<br>Tool_R<br>Tool_L<br>Elbow_R<br>Elbow_L | `forge` | `realcamera`: `>=0.4.1-alpha`<br>`minecraft`: `1.18.2`<br>`epicfight`: `>=18.2.2-beta` | |  

> Note: Sometimes you may need to adjust the camera offset yourself.

> **If you would like to bind the camera to a model part whose mod is not listed above, you can contact the author to [make it compatible with Real Camera](https://github.com/xTracr/RealCamera/wiki/Compatible-With-Real-Camera)!**
