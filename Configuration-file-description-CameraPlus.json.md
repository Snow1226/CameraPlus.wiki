## RootConfig
After you run the game once, a `CameraPlus.json` file is created within the folder Beat Saber\UserData. This file controls profile switching between menu scenes and game scenes.
Edit that file to configure Profile change:

| Parameter                   | Description                                                                                  |
|-----------------------------|----------------------------------------------------------------------------------------------|
| **ProfileSceneChange**      | When set to True, profile switching is enabled in the Menu scene and Game scene.             |
| **MenuProfile**             | Enter the [profile name] to be read in the Menu scene.                                       |
| **GameProfile**             | Enter the [profile name] to be read in the Game scene.                                       |
| **RotateProfile**           | Enter the [profile name] to be read in the 90/360 deg Game scene.                            |
| **MultiplayerProfile**      | Enter the [profile name] to be read in the Multiplay scene.<br>If value here, the profile will not be switched between the multiplayer lobby and the game.|
| **ProfileLoadCopyMethod**   | It is a switch of the profile switching method.<br>If set to true, the settings will be overwritten and copied from the Profile folder to the UserData / CameraPlus folder.<br>If false, each profile folder will be read directly.|
| **CameraQuadPosition**      | You can choose where to attach the Preview Quad (the monitor part attached to the white cube) to the cube. Choices are string values "Right", "Left", "Up", "Bottom" |
| **CameraCubeSize**          | Set the white cube magnification of the preview camera with the float value. 1.0 is the old size. |
| **CameraQuadStretch**       | Stretch the Preview Quad to 16: 9. (Old model) By setting it to false, it will be displayed with the screen ratio of Camera Plus. |
| **ScreenFillBlack**         | If set to True, the background of the camera window will be filled with black.|
### What is a [profile name]?
Enter the folder name under UserData/.cameraplus/Profiles/<br>
Be sure to put each cfg file in the folder.